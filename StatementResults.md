We can use the retry error type, contention key, timestamp and txn ID prefix from the exception log details can be used to query the CRDB internal observability tables for information.

ERROR: restart transaction: TransactionRetryWithProtoRefreshError: **WriteTooOldError**: write for key **/Table/183/1/1/0** at timestamp **1747919718.551449000**,0 too old; must write at or above 1747919735.380790000,3: "sql txn" meta={id=**6d30567a** key=/Table/183/1/1/0 iso=Serializable pri=0.03865338 epo=0 ts=1747919735.380790000,3 min=1747919718.551449000,0 seq=0} lock=true stat=PENDING rts=1747919718.551449000,0 wto=false gul=1747919719.051449000,0 obs={n1@1747919718.551449000,0}

```
Retry Error Type:   WriteTooOldError
Contention Key:     /Table/183/1/1/0
Timestamp:          1747919718.551449000
Txn ID Prefix:      6d30567a
```

In addition to above we can provide the application name, the same that was included with the database connection string, where the exception occurred and the schema name so we can narrow the scope of the exception.  Or we can leave these options blank and look for contention across any application and/or schema.

Another option when looking for conflicts across transactions is where the application team expects contention to manifest in the database.  Options include:
1. only from connections within the same application name
1. only connections with different application names
1. any connection from any application name


## Contention Record
We'll use the first common table expression (CTE) to pull the contention record, if it exists.  We look for records with a collection timestamp up to 60 seconds after the transaction attempted it's write (and got bumped), giving enough time for cockroach to record the event within the configured sql.contention.event_store.resolution_interval.  Notice we assume the app_name for the exception, which is not available in the contention record.  We also only want the first contention record matching our criteria if it exists.
```
WITH contention AS (
	SELECT collection_ts, blocking_txn_fingerprint_id, waiting_txn_fingerprint_id,
	       database_name, <app_name> AS app_name, schema_name, table_name, index_name,
	       contention_type, waiting_stmt_fingerprint_id AS stmt_fingerprint_id
	FROM crdb_internal.transaction_contention_events
	WHERE waiting_txn_id::STRING LIKE '<Txn ID Prefix>%'
	  AND contending_pretty_key = '<Contention Key>'
	  AND collection_ts BETWEEN
	      to_timestamp(<Timestamp>)::timestamptz
	  AND to_timestamp(<Timestamp>)::timestamptz + INTERVAL '60 seconds'
	  AND (<schema_name> IS NULL OR schema_name = <schema_name>)
	ORDER BY collection_ts
	LIMIT 1
),
```


## Execution Insights
Next we'll pull information from cluster insights, which should contain a record for any failed executions.  Not every transaction ending with a retry exception will have a contention record.  But we can still find the statement records for those cases through execution insights.  Notice we assume the schema_name for the exception, which is not available in the insight record.  We also only want the first contention record matching our criteria.
```
insights AS (
	SELECT start_time::TIMESTAMPTZ AS collection_ts, NULL AS blocking_txn_fingerprint_id,
	       txn_fingerprint_id AS waiting_txn_fingerprint_id, database_name,
	       app_name, <schema_name> AS schema_name, NULL AS table_name,
	       NULL AS index_name, NULL AS contention_type, stmt_fingerprint_id
	FROM crdb_internal.cluster_execution_insights
	WHERE txn_id::STRING LIKE '<Txn ID Prefix>%'
	  AND status = 'Failed'
	  AND last_error_redactable like '%<Retry Error Type>%'
	  AND start_time >= to_timestamp(<Timestamp>)::timestamptz
	  AND (<app_name> IS NULL OR app_name = <app_name>)
	ORDER BY start_time
	LIMIT 1
),
```


## Combined Record
Now we'll combine the results from the previous CTEs into a single record.  If a contention record doesn't exist we use the data from insights.  Otherwise we ignore the insights record but we coalesce the app_name from insights so that we can match against transaction records using the source of the exception.
```
failed AS (
	SELECT
	    c.collection_ts,
	    c.blocking_txn_fingerprint_id,
	    c.waiting_txn_fingerprint_id,
	    c.database_name,
	    COALESCE(i.app_name, c.app_name) AS app_name,
	    c.schema_name,
	    c.table_name,
	    c.index_name,
	    c.contention_type,
	    c.stmt_fingerprint_id
	FROM contention AS c
	LEFT JOIN insights AS i
	       ON i.waiting_txn_fingerprint_id = c.waiting_txn_fingerprint_id
	      AND i.stmt_fingerprint_id = c.stmt_fingerprint_id
	UNION ALL
	SELECT * FROM insights
	 WHERE NOT EXISTS (SELECT 1 FROM contention)
),
```


## Transaction Records
Now we can pull transaction information related to the failed record above and belonging to the single time block when the exception occurred.  Note that if the transaction is on the 'waiting' side then the application name should match with the app_name in the failed record.  Otherwise, if the transaction is on the 'blocking' side then it depends on the application architecture where we expect conflicts to occur.  It could be limited to connections with the same app_name, or connections from different applications, or any connection from any app.
```
transactions AS (
	SELECT tx.*,
	  CASE
	    WHEN tx.fingerprint_id = f.blocking_txn_fingerprint_id
	    THEN 'blocking'
	    ELSE 'waiting'
	  END AS role,
	  f.collection_ts,
	  tx.aggregated_ts,
	  tx.fingerprint_id,
	  tx.app_name,
	  f.database_name,
	  f.schema_name,
	  f.table_name,
	  f.index_name,
	  tx.metadata,
	  tx.statistics,
	  tx.aggregation_interval,
	  f.contention_type,
	  f.stmt_fingerprint_id
	FROM crdb_internal.transaction_statistics tx
	JOIN failed AS f
	  ON tx.fingerprint_id in (f.blocking_txn_fingerprint_id, f.waiting_txn_fingerprint_id)
	 AND tx.aggregated_ts = date_trunc('hour', f.collection_ts)
	 AND (
	       (
	         tx.fingerprint_id = f.blocking_txn_fingerprint_id
	         AND
	         (
	           (<option> = 'same_app' AND tx.app_name = f.app_name)
	           OR
	           (<option> = 'diff_app' AND tx.app_name <> f.app_name)
	           OR
	           <option> = 'any_app'
	         )
	       )
	       OR
	       (
	         (tx.fingerprint_id <> f.blocking_txn_fingerprint_id OR f.blocking_txn_fingerprint_id IS NULL)
	         AND
	         tx.app_name = f.app_name
	       )
	     )
),
```


## Statement Fingerprints
The next two common table expressions just extract the statement IDs from the transactions and organizes them by the order of execution.  This should make it easier for application developers to verify the process behind the transaction and further investigate the issue.
```
stmt AS (
  SELECT tx.fingerprint_id, tx.metadata->'stmtFingerprintIDs' AS stmt_ids
  FROM transactions tx
) select * from stmt;
exploded AS (
  SELECT
    fingerprint_id AS txn_id,
    decode(jsonb_array_elements_text(stmt_ids), 'hex') AS stmt_id,
    row_number() OVER() AS ord
  FROM stmt
)
```


## Statement Results
Now we can pull information from our statement statistics and join it with the transaction information above.  This will produce a flat structure with all of the information on each line.  Note that some of the columns are related to the failed statement from our original contention / insight data and we hide those fields on the other records to avoid confusion.
```
SELECT
  ex.ord,
  tx.role,
  CASE
    WHEN tx.role = 'waiting'
     AND tx.stmt_fingerprint_id = st.fingerprint_id
    THEN 'failed'
    ELSE NULL
  END AS status,
  CASE
    WHEN tx.role = 'waiting'
     AND tx.stmt_fingerprint_id = st.fingerprint_id
    THEN tx.collection_ts
    ELSE NULL
  END AS collection_ts,
  tx.aggregated_ts,
  tx.app_name,
  CASE
    WHEN tx.role = 'waiting'
     AND tx.stmt_fingerprint_id = st.fingerprint_id
    THEN tx.database_name
    ELSE NULL
  END AS database_name,
  CASE
    WHEN tx.role = 'waiting'
     AND tx.stmt_fingerprint_id = st.fingerprint_id
    THEN tx.schema_name
    ELSE NULL
  END AS schema_name,
  CASE
    WHEN tx.role = 'waiting'
     AND tx.stmt_fingerprint_id = st.fingerprint_id
    THEN tx.table_name
    ELSE NULL
  END AS table_name,
  CASE
    WHEN tx.role = 'waiting'
     AND tx.stmt_fingerprint_id = st.fingerprint_id
    THEN tx.index_name
    ELSE NULL
  END AS index_name,
  tx.metadata AS txn_metadata,
  tx.statistics AS txn_statistics,
  CASE
    WHEN tx.role = 'waiting'
     AND tx.stmt_fingerprint_id = st.fingerprint_id
    THEN tx.contention_type
    ELSE NULL
  END AS contention_type,
  CASE
    WHEN tx.table_name IS NOT NULL
     AND st.metadata ? 'querySummary'
     AND st.metadata ->> 'querySummary' LIKE '%' || tx.table_name || '%'
    THEN true
    ELSE false
  END AS contention,
  st.fingerprint_id,
  st.transaction_fingerprint_id,
  st.plan_hash,
  st.metadata AS stmt_metadata,
  st.statistics AS stmt_statistics,
  st.sampled_plan,
  st.aggregation_interval,
  st.index_recommendations
FROM crdb_internal.statement_statistics st
JOIN transactions tx
  ON tx.fingerprint_id = st.transaction_fingerprint_id
 AND tx.aggregated_ts = st.aggregated_ts
 AND tx.app_name = st.app_name
JOIN exploded ex
  ON ex.txn_id = st.transaction_fingerprint_id
 AND ex.stmt_id = st.fingerprint_id
ORDER BY tx.role, ex.ord;
```


## Final Output
Following is sample output from the sample WriteTooOldError with contention.
```
[
	{
		"ord": 1,
		"role": "blocking",
		"status": null,
		"collection_ts": null,
		"aggregated_ts": "2025-05-22 13:00:00+00",
		"app_name": "sessionA",
		"database_name": null,
		"schema_name": null,
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"1d44cb961ddc484c",
				"d688b78db1e6e4cb"
			]
		},
		"txn_statistics": {
			"execution_statistics": {
				"cnt": 0,
				"contentionTime": {
					"mean": 0,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 0,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"statistics": {
				"bytesRead": {
					"mean": 13,
					"sqDiff": 0
				},
				"cnt": 1,
				"commitLat": {
					"mean": 0.008797083,
					"sqDiff": 0
				},
				"idleLat": {
					"mean": 0.000911834,
					"sqDiff": 0
				},
				"maxRetries": 0,
				"numRows": {
					"mean": 3,
					"sqDiff": 0
				},
				"retryLat": {
					"mean": 0,
					"sqDiff": 0
				},
				"rowsRead": {
					"mean": 1,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 1,
					"sqDiff": 0
				},
				"svcLat": {
					"mean": 60.000895708,
					"sqDiff": 0
				}
			}
		},
		"contention_type": null,
		"contention": false,
		"fingerprint_id": "D688B78DB1E6E4CB",
		"transaction_fingerprint_id": "1818D125A65755DB",
		"plan_hash": "FE9E942BFC45D6A6",
		"stmt_metadata": {
			"db": "defaultdb",
			"distsql": false,
			"fullScan": false,
			"implicitTxn": false,
			"query": "SHOW database",
			"querySummary": "SHOW database",
			"stmtType": "TypeDML",
			"vec": true
		},
		"stmt_statistics": {
			"execution_statistics": {
				"cnt": 1,
				"contentionTime": {
					"mean": 0,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 338045,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 2.048E+4,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 0,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"index_recommendations": [
			],
			"statistics": {
				"bytesRead": {
					"mean": 0,
					"sqDiff": 0
				},
				"cnt": 2,
				"failureCount": 0,
				"firstAttemptCnt": 2,
				"genericCount": 0,
				"idleLat": {
					"mean": 0.0001295,
					"sqDiff": 2.4092905279999994E-9
				},
				"indexes": [
					"433791696832@0"
				],
				"kvNodeIds": [
				],
				"lastErrorCode": "",
				"lastExecAt": "2025-05-22T13:16:11.200283Z",
				"latencyInfo": {
					"max": 0.001311584,
					"min": 0.001239375
				},
				"maxRetries": 0,
				"nodes": [
					1
				],
				"numRows": {
					"mean": 1,
					"sqDiff": 0
				},
				"ovhLat": {
					"mean": 0.000005624999999999988,
					"sqDiff": 8.897779999999609E-13
				},
				"parseLat": {
					"mean": 0.0000045625,
					"sqDiff": 9.453124999999994E-13
				},
				"planGists": [
					"AgGA////nxkAAAYAAAADBQIGAg=="
				],
				"planLat": {
					"mean": 0.000349771,
					"sqDiff": 8.80236881999998E-10
				},
				"regions": [
				],
				"rowsRead": {
					"mean": 0,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 0,
					"sqDiff": 0
				},
				"runLat": {
					"mean": 0.000915521,
					"sqDiff": 3.792808819999993E-10
				},
				"sqlType": "TypeDML",
				"svcLat": {
					"mean": 0.0012754795,
					"sqDiff": 2.6070698404999884E-9
				},
				"usedFollowerRead": false
			}
		},
		"sampled_plan": {
			"Children": [
			],
			"Name": ""
		},
		"aggregation_interval": "01:00:00",
		"index_recommendations": "{}"
	},
	{
		"ord": 2,
		"role": "blocking",
		"status": null,
		"collection_ts": null,
		"aggregated_ts": "2025-05-22 13:00:00+00",
		"app_name": "sessionA",
		"database_name": null,
		"schema_name": null,
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"1d44cb961ddc484c",
				"d688b78db1e6e4cb"
			]
		},
		"txn_statistics": {
			"execution_statistics": {
				"cnt": 0,
				"contentionTime": {
					"mean": 0,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 0,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"statistics": {
				"bytesRead": {
					"mean": 13,
					"sqDiff": 0
				},
				"cnt": 1,
				"commitLat": {
					"mean": 0.008797083,
					"sqDiff": 0
				},
				"idleLat": {
					"mean": 0.000911834,
					"sqDiff": 0
				},
				"maxRetries": 0,
				"numRows": {
					"mean": 3,
					"sqDiff": 0
				},
				"retryLat": {
					"mean": 0,
					"sqDiff": 0
				},
				"rowsRead": {
					"mean": 1,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 1,
					"sqDiff": 0
				},
				"svcLat": {
					"mean": 60.000895708,
					"sqDiff": 0
				}
			}
		},
		"contention_type": null,
		"contention": true,
		"fingerprint_id": "1D44CB961DDC484C",
		"transaction_fingerprint_id": "1818D125A65755DB",
		"plan_hash": "D9A452A89A5115A5",
		"stmt_metadata": {
			"db": "defaultdb",
			"distsql": false,
			"fullScan": false,
			"implicitTxn": false,
			"query": "UPDATE kv SET value = value + _ WHERE id = _",
			"querySummary": "UPDATE kv SET value = value +... WHERE id = _",
			"stmtType": "TypeDML",
			"vec": true
		},
		"stmt_statistics": {
			"execution_statistics": {
				"cnt": 1,
				"contentionTime": {
					"mean": 0,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 1596794,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 4.096E+4,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 308309,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 1,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 2,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 2,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 8,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"index_recommendations": [
			],
			"statistics": {
				"bytesRead": {
					"mean": 13,
					"sqDiff": 0
				},
				"cnt": 1,
				"failureCount": 0,
				"firstAttemptCnt": 1,
				"genericCount": 1,
				"idleLat": {
					"mean": 0.000246084,
					"sqDiff": 0
				},
				"indexes": [
					"183@1"
				],
				"kvNodeIds": [
					1
				],
				"lastErrorCode": "",
				"lastExecAt": "2025-05-22T13:16:11.200276Z",
				"latencyInfo": {
					"max": 0.012222833,
					"min": 0.012222833
				},
				"maxRetries": 0,
				"nodes": [
					1
				],
				"numRows": {
					"mean": 1,
					"sqDiff": 0
				},
				"ovhLat": {
					"mean": 0.000004623999999999948,
					"sqDiff": 0
				},
				"parseLat": {
					"mean": 0.000048542,
					"sqDiff": 0
				},
				"planGists": [
					"AgHuAgIAAwIAAAcGBQYh7gIAAA=="
				],
				"planLat": {
					"mean": 0.00041625,
					"sqDiff": 0
				},
				"regions": [
				],
				"rowsRead": {
					"mean": 1,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 1,
					"sqDiff": 0
				},
				"runLat": {
					"mean": 0.011753417,
					"sqDiff": 0
				},
				"sqlType": "TypeDML",
				"svcLat": {
					"mean": 0.012222833,
					"sqDiff": 0
				},
				"usedFollowerRead": false
			}
		},
		"sampled_plan": {
			"Children": [
			],
			"Name": ""
		},
		"aggregation_interval": "01:00:00",
		"index_recommendations": "{}"
	},
	{
		"ord": 3,
		"role": "blocking",
		"status": null,
		"collection_ts": null,
		"aggregated_ts": "2025-05-22 13:00:00+00",
		"app_name": "sessionA",
		"database_name": null,
		"schema_name": null,
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"1d44cb961ddc484c",
				"d688b78db1e6e4cb"
			]
		},
		"txn_statistics": {
			"execution_statistics": {
				"cnt": 0,
				"contentionTime": {
					"mean": 0,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 0,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"statistics": {
				"bytesRead": {
					"mean": 13,
					"sqDiff": 0
				},
				"cnt": 1,
				"commitLat": {
					"mean": 0.008797083,
					"sqDiff": 0
				},
				"idleLat": {
					"mean": 0.000911834,
					"sqDiff": 0
				},
				"maxRetries": 0,
				"numRows": {
					"mean": 3,
					"sqDiff": 0
				},
				"retryLat": {
					"mean": 0,
					"sqDiff": 0
				},
				"rowsRead": {
					"mean": 1,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 1,
					"sqDiff": 0
				},
				"svcLat": {
					"mean": 60.000895708,
					"sqDiff": 0
				}
			}
		},
		"contention_type": null,
		"contention": false,
		"fingerprint_id": "D688B78DB1E6E4CB",
		"transaction_fingerprint_id": "1818D125A65755DB",
		"plan_hash": "FE9E942BFC45D6A6",
		"stmt_metadata": {
			"db": "defaultdb",
			"distsql": false,
			"fullScan": false,
			"implicitTxn": false,
			"query": "SHOW database",
			"querySummary": "SHOW database",
			"stmtType": "TypeDML",
			"vec": true
		},
		"stmt_statistics": {
			"execution_statistics": {
				"cnt": 1,
				"contentionTime": {
					"mean": 0,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 338045,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 2.048E+4,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 0,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"index_recommendations": [
			],
			"statistics": {
				"bytesRead": {
					"mean": 0,
					"sqDiff": 0
				},
				"cnt": 2,
				"failureCount": 0,
				"firstAttemptCnt": 2,
				"genericCount": 0,
				"idleLat": {
					"mean": 0.0001295,
					"sqDiff": 2.4092905279999994E-9
				},
				"indexes": [
					"433791696832@0"
				],
				"kvNodeIds": [
				],
				"lastErrorCode": "",
				"lastExecAt": "2025-05-22T13:16:11.200283Z",
				"latencyInfo": {
					"max": 0.001311584,
					"min": 0.001239375
				},
				"maxRetries": 0,
				"nodes": [
					1
				],
				"numRows": {
					"mean": 1,
					"sqDiff": 0
				},
				"ovhLat": {
					"mean": 0.000005624999999999988,
					"sqDiff": 8.897779999999609E-13
				},
				"parseLat": {
					"mean": 0.0000045625,
					"sqDiff": 9.453124999999994E-13
				},
				"planGists": [
					"AgGA////nxkAAAYAAAADBQIGAg=="
				],
				"planLat": {
					"mean": 0.000349771,
					"sqDiff": 8.80236881999998E-10
				},
				"regions": [
				],
				"rowsRead": {
					"mean": 0,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 0,
					"sqDiff": 0
				},
				"runLat": {
					"mean": 0.000915521,
					"sqDiff": 3.792808819999993E-10
				},
				"sqlType": "TypeDML",
				"svcLat": {
					"mean": 0.0012754795,
					"sqDiff": 2.6070698404999884E-9
				},
				"usedFollowerRead": false
			}
		},
		"sampled_plan": {
			"Children": [
			],
			"Name": ""
		},
		"aggregation_interval": "01:00:00",
		"index_recommendations": "{}"
	},
	{
		"ord": 4,
		"role": "waiting",
		"status": null,
		"collection_ts": null,
		"aggregated_ts": "2025-05-22 13:00:00+00",
		"app_name": "sessionB",
		"database_name": null,
		"schema_name": null,
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"32d04ab02f1a5beb",
				"d688b78db1e6e4cb",
				"1d44cb961ddc484c"
			]
		},
		"txn_statistics": {
			"execution_statistics": {
				"cnt": 1,
				"contentionTime": {
					"mean": 12.148663834,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 708708,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 3.072E+4,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 638804,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 6,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 5,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 5,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 2,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 188,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"statistics": {
				"bytesRead": {
					"mean": 13,
					"sqDiff": 0
				},
				"cnt": 1,
				"commitLat": {
					"mean": 0.000006584,
					"sqDiff": 0
				},
				"idleLat": {
					"mean": 13.112721417,
					"sqDiff": 0
				},
				"maxRetries": 0,
				"numRows": {
					"mean": 3,
					"sqDiff": 0
				},
				"retryLat": {
					"mean": 0,
					"sqDiff": 0
				},
				"rowsRead": {
					"mean": 1,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 0,
					"sqDiff": 0
				},
				"svcLat": {
					"mean": 65.782352,
					"sqDiff": 0
				}
			}
		},
		"contention_type": null,
		"contention": false,
		"fingerprint_id": "D688B78DB1E6E4CB",
		"transaction_fingerprint_id": "A6208D8DD9E5CB76",
		"plan_hash": "FE9E942BFC45D6A6",
		"stmt_metadata": {
			"db": "defaultdb",
			"distsql": false,
			"fullScan": false,
			"implicitTxn": false,
			"query": "SHOW database",
			"querySummary": "SHOW database",
			"stmtType": "TypeDML",
			"vec": true
		},
		"stmt_statistics": {
			"execution_statistics": {
				"cnt": 1,
				"contentionTime": {
					"mean": 0,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 529624,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 2.048E+4,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 0,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"index_recommendations": [
			],
			"statistics": {
				"bytesRead": {
					"mean": 0,
					"sqDiff": 0
				},
				"cnt": 2,
				"failureCount": 0,
				"firstAttemptCnt": 2,
				"genericCount": 0,
				"idleLat": {
					"mean": 0.000217875,
					"sqDiff": 1.3781249999999959E-11
				},
				"indexes": [
					"433791696832@0"
				],
				"kvNodeIds": [
				],
				"lastErrorCode": "",
				"lastExecAt": "2025-05-22T13:16:24.334017Z",
				"latencyInfo": {
					"max": 0.002194458,
					"min": 0.001885666
				},
				"maxRetries": 0,
				"nodes": [
					1
				],
				"numRows": {
					"mean": 1,
					"sqDiff": 0
				},
				"ovhLat": {
					"mean": 0.000009686999999999868,
					"sqDiff": 5.97888199999932E-12
				},
				"parseLat": {
					"mean": 0.000005708,
					"sqDiff": 7.031249999999999E-12
				},
				"planGists": [
					"AgGA////nxkAAAYAAAADBQIGAg=="
				],
				"planLat": {
					"mean": 0.0005233335,
					"sqDiff": 1.0976729944500007E-8
				},
				"regions": [
				],
				"rowsRead": {
					"mean": 0,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 0,
					"sqDiff": 0
				},
				"runLat": {
					"mean": 0.0015013335,
					"sqDiff": 1.2947140444500001E-8
				},
				"sqlType": "TypeDML",
				"svcLat": {
					"mean": 0.002040062,
					"sqDiff": 4.767624963199997E-8
				},
				"usedFollowerRead": false
			}
		},
		"sampled_plan": {
			"Children": [
			],
			"Name": ""
		},
		"aggregation_interval": "01:00:00",
		"index_recommendations": "{}"
	},
	{
		"ord": 5,
		"role": "waiting",
		"status": null,
		"collection_ts": null,
		"aggregated_ts": "2025-05-22 13:00:00+00",
		"app_name": "sessionB",
		"database_name": null,
		"schema_name": null,
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"32d04ab02f1a5beb",
				"d688b78db1e6e4cb",
				"1d44cb961ddc484c"
			]
		},
		"txn_statistics": {
			"execution_statistics": {
				"cnt": 1,
				"contentionTime": {
					"mean": 12.148663834,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 708708,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 3.072E+4,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 638804,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 6,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 5,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 5,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 2,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 188,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"statistics": {
				"bytesRead": {
					"mean": 13,
					"sqDiff": 0
				},
				"cnt": 1,
				"commitLat": {
					"mean": 0.000006584,
					"sqDiff": 0
				},
				"idleLat": {
					"mean": 13.112721417,
					"sqDiff": 0
				},
				"maxRetries": 0,
				"numRows": {
					"mean": 3,
					"sqDiff": 0
				},
				"retryLat": {
					"mean": 0,
					"sqDiff": 0
				},
				"rowsRead": {
					"mean": 1,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 0,
					"sqDiff": 0
				},
				"svcLat": {
					"mean": 65.782352,
					"sqDiff": 0
				}
			}
		},
		"contention_type": null,
		"contention": true,
		"fingerprint_id": "32D04AB02F1A5BEB",
		"transaction_fingerprint_id": "A6208D8DD9E5CB76",
		"plan_hash": "61AC510512C20B76",
		"stmt_metadata": {
			"db": "defaultdb",
			"distsql": false,
			"fullScan": false,
			"implicitTxn": false,
			"query": "SELECT value FROM kv WHERE id = _",
			"querySummary": "SELECT value FROM kv",
			"stmtType": "TypeDML",
			"vec": true
		},
		"stmt_statistics": {
			"execution_statistics": {
				"cnt": 1,
				"contentionTime": {
					"mean": 0,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 44042,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 2.048E+4,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 22186,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 1,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 1,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 1,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 8,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"index_recommendations": [
			],
			"statistics": {
				"bytesRead": {
					"mean": 13,
					"sqDiff": 0
				},
				"cnt": 1,
				"failureCount": 0,
				"firstAttemptCnt": 1,
				"genericCount": 1,
				"idleLat": {
					"mean": 0.000297709,
					"sqDiff": 0
				},
				"indexes": [
					"183@1"
				],
				"kvNodeIds": [
					1
				],
				"lastErrorCode": "",
				"lastExecAt": "2025-05-22T13:16:24.334011Z",
				"latencyInfo": {
					"max": 0.004482167,
					"min": 0.004482167
				},
				"maxRetries": 0,
				"nodes": [
					1
				],
				"numRows": {
					"mean": 1,
					"sqDiff": 0
				},
				"ovhLat": {
					"mean": 0.000008707999999999633,
					"sqDiff": 0
				},
				"parseLat": {
					"mean": 0.000057042,
					"sqDiff": 0
				},
				"planGists": [
					"AgHuAgIAAwIAAAUCBgI="
				],
				"planLat": {
					"mean": 0.001107292,
					"sqDiff": 0
				},
				"regions": [
				],
				"rowsRead": {
					"mean": 1,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 0,
					"sqDiff": 0
				},
				"runLat": {
					"mean": 0.003309125,
					"sqDiff": 0
				},
				"sqlType": "TypeDML",
				"svcLat": {
					"mean": 0.004482167,
					"sqDiff": 0
				},
				"usedFollowerRead": false
			}
		},
		"sampled_plan": {
			"Children": [
			],
			"Name": ""
		},
		"aggregation_interval": "01:00:00",
		"index_recommendations": "{}"
	},
	{
		"ord": 6,
		"role": "waiting",
		"status": null,
		"collection_ts": null,
		"aggregated_ts": "2025-05-22 13:00:00+00",
		"app_name": "sessionB",
		"database_name": null,
		"schema_name": null,
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"32d04ab02f1a5beb",
				"d688b78db1e6e4cb",
				"1d44cb961ddc484c"
			]
		},
		"txn_statistics": {
			"execution_statistics": {
				"cnt": 1,
				"contentionTime": {
					"mean": 12.148663834,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 708708,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 3.072E+4,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 638804,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 6,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 5,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 5,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 2,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 188,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"statistics": {
				"bytesRead": {
					"mean": 13,
					"sqDiff": 0
				},
				"cnt": 1,
				"commitLat": {
					"mean": 0.000006584,
					"sqDiff": 0
				},
				"idleLat": {
					"mean": 13.112721417,
					"sqDiff": 0
				},
				"maxRetries": 0,
				"numRows": {
					"mean": 3,
					"sqDiff": 0
				},
				"retryLat": {
					"mean": 0,
					"sqDiff": 0
				},
				"rowsRead": {
					"mean": 1,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 0,
					"sqDiff": 0
				},
				"svcLat": {
					"mean": 65.782352,
					"sqDiff": 0
				}
			}
		},
		"contention_type": null,
		"contention": false,
		"fingerprint_id": "D688B78DB1E6E4CB",
		"transaction_fingerprint_id": "A6208D8DD9E5CB76",
		"plan_hash": "FE9E942BFC45D6A6",
		"stmt_metadata": {
			"db": "defaultdb",
			"distsql": false,
			"fullScan": false,
			"implicitTxn": false,
			"query": "SHOW database",
			"querySummary": "SHOW database",
			"stmtType": "TypeDML",
			"vec": true
		},
		"stmt_statistics": {
			"execution_statistics": {
				"cnt": 1,
				"contentionTime": {
					"mean": 0,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 529624,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 2.048E+4,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 0,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 0,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"index_recommendations": [
			],
			"statistics": {
				"bytesRead": {
					"mean": 0,
					"sqDiff": 0
				},
				"cnt": 2,
				"failureCount": 0,
				"firstAttemptCnt": 2,
				"genericCount": 0,
				"idleLat": {
					"mean": 0.000217875,
					"sqDiff": 1.3781249999999959E-11
				},
				"indexes": [
					"433791696832@0"
				],
				"kvNodeIds": [
				],
				"lastErrorCode": "",
				"lastExecAt": "2025-05-22T13:16:24.334017Z",
				"latencyInfo": {
					"max": 0.002194458,
					"min": 0.001885666
				},
				"maxRetries": 0,
				"nodes": [
					1
				],
				"numRows": {
					"mean": 1,
					"sqDiff": 0
				},
				"ovhLat": {
					"mean": 0.000009686999999999868,
					"sqDiff": 5.97888199999932E-12
				},
				"parseLat": {
					"mean": 0.000005708,
					"sqDiff": 7.031249999999999E-12
				},
				"planGists": [
					"AgGA////nxkAAAYAAAADBQIGAg=="
				],
				"planLat": {
					"mean": 0.0005233335,
					"sqDiff": 1.0976729944500007E-8
				},
				"regions": [
				],
				"rowsRead": {
					"mean": 0,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 0,
					"sqDiff": 0
				},
				"runLat": {
					"mean": 0.0015013335,
					"sqDiff": 1.2947140444500001E-8
				},
				"sqlType": "TypeDML",
				"svcLat": {
					"mean": 0.002040062,
					"sqDiff": 4.767624963199997E-8
				},
				"usedFollowerRead": false
			}
		},
		"sampled_plan": {
			"Children": [
			],
			"Name": ""
		},
		"aggregation_interval": "01:00:00",
		"index_recommendations": "{}"
	},
	{
		"ord": 7,
		"role": "waiting",
		"status": "failed",
		"collection_ts": "2025-05-22 13:16:11.215155+00",
		"aggregated_ts": "2025-05-22 13:00:00+00",
		"app_name": "sessionB",
		"database_name": "defaultdb",
		"schema_name": "public",
		"table_name": "kv",
		"index_name": "kv_pkey",
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"32d04ab02f1a5beb",
				"d688b78db1e6e4cb",
				"1d44cb961ddc484c"
			]
		},
		"txn_statistics": {
			"execution_statistics": {
				"cnt": 1,
				"contentionTime": {
					"mean": 12.148663834,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 708708,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 3.072E+4,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 638804,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 6,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 5,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 5,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 2,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 188,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"statistics": {
				"bytesRead": {
					"mean": 13,
					"sqDiff": 0
				},
				"cnt": 1,
				"commitLat": {
					"mean": 0.000006584,
					"sqDiff": 0
				},
				"idleLat": {
					"mean": 13.112721417,
					"sqDiff": 0
				},
				"maxRetries": 0,
				"numRows": {
					"mean": 3,
					"sqDiff": 0
				},
				"retryLat": {
					"mean": 0,
					"sqDiff": 0
				},
				"rowsRead": {
					"mean": 1,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 0,
					"sqDiff": 0
				},
				"svcLat": {
					"mean": 65.782352,
					"sqDiff": 0
				}
			}
		},
		"contention_type": "LOCK_WAIT",
		"contention": true,
		"fingerprint_id": "1D44CB961DDC484C",
		"transaction_fingerprint_id": "A6208D8DD9E5CB76",
		"plan_hash": "D9A452A89A5115A5",
		"stmt_metadata": {
			"db": "defaultdb",
			"distsql": false,
			"fullScan": false,
			"implicitTxn": false,
			"query": "UPDATE kv SET value = value + _ WHERE id = _",
			"querySummary": "UPDATE kv SET value = value +... WHERE id = _",
			"stmtType": "TypeDML",
			"vec": true
		},
		"stmt_statistics": {
			"execution_statistics": {
				"cnt": 1,
				"contentionTime": {
					"mean": 12.148663834,
					"sqDiff": 0
				},
				"cpuSQLNanos": {
					"mean": 135042,
					"sqDiff": 0
				},
				"maxDiskUsage": {
					"mean": 0,
					"sqDiff": 0
				},
				"maxMemUsage": {
					"mean": 3.072E+4,
					"sqDiff": 0
				},
				"mvccIteratorStats": {
					"blockBytes": {
						"mean": 616618,
						"sqDiff": 0
					},
					"blockBytesInCache": {
						"mean": 0,
						"sqDiff": 0
					},
					"keyBytes": {
						"mean": 0,
						"sqDiff": 0
					},
					"pointCount": {
						"mean": 5,
						"sqDiff": 0
					},
					"pointsCoveredByRangeTombstones": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyContainedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeyCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"rangeKeySkippedPoints": {
						"mean": 0,
						"sqDiff": 0
					},
					"seekCount": {
						"mean": 4,
						"sqDiff": 0
					},
					"seekCountInternal": {
						"mean": 4,
						"sqDiff": 0
					},
					"stepCount": {
						"mean": 0,
						"sqDiff": 0
					},
					"stepCountInternal": {
						"mean": 2,
						"sqDiff": 0
					},
					"valueBytes": {
						"mean": 1.8E+2,
						"sqDiff": 0
					}
				},
				"networkBytes": {
					"mean": 0,
					"sqDiff": 0
				},
				"networkMsgs": {
					"mean": 0,
					"sqDiff": 0
				}
			},
			"index_recommendations": [
			],
			"statistics": {
				"bytesRead": {
					"mean": 0,
					"sqDiff": 0
				},
				"cnt": 1,
				"failureCount": 1,
				"firstAttemptCnt": 1,
				"genericCount": 1,
				"idleLat": {
					"mean": 0.000262583,
					"sqDiff": 0
				},
				"indexes": [
					"183@1"
				],
				"kvNodeIds": [
					1
				],
				"lastErrorCode": "40001",
				"lastExecAt": "2025-05-22T13:16:24.334087Z",
				"latencyInfo": {
					"max": 12.165321583,
					"min": 12.165321583
				},
				"maxRetries": 0,
				"nodes": [
					1
				],
				"numRows": {
					"mean": 0,
					"sqDiff": 0
				},
				"ovhLat": {
					"mean": 0.000004541000000912732,
					"sqDiff": 0
				},
				"parseLat": {
					"mean": 0.000071334,
					"sqDiff": 0
				},
				"planGists": [
					"AgHuAgIAAwIAAAcGBQYh7gIAAA=="
				],
				"planLat": {
					"mean": 0.000331625,
					"sqDiff": 0
				},
				"regions": [
				],
				"rowsRead": {
					"mean": 0,
					"sqDiff": 0
				},
				"rowsWritten": {
					"mean": 0,
					"sqDiff": 0
				},
				"runLat": {
					"mean": 12.164914083,
					"sqDiff": 0
				},
				"sqlType": "TypeDML",
				"svcLat": {
					"mean": 12.165321583,
					"sqDiff": 0
				},
				"usedFollowerRead": false
			}
		},
		"sampled_plan": {
			"Children": [
			],
			"Name": ""
		},
		"aggregation_interval": "01:00:00",
		"index_recommendations": "{}"
	}
]
```