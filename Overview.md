Below is an example exception message for a retry transaction error.  Our goal is to use the CRDB internal observability tables to retrieve the transaction statements related to the exception.  Following are some sample queries to get us started, but please note that the table structure and details are subject to change between versions.  This is just for ad hoc analysis and not meant to be an official or supportable process.

2025-03-11T22:49:51.563518715Z ERROR ERROR: restart transaction: TransactionRetryWithProtoRefreshError: WriteTooOldError: write for key /Table/278560/1/1123448/"ON_TRACK_LIST"/0 at timestamp 1741733390.891523811,0 too old; must write at or above 1741733391.501112050,1: "sql txn" meta={id=a5f339ac key=/Table/278560/1/1123722/"ON_TRACK_LIST"/0 iso=Serializable pri=0.05242717 epo=0 ts=1741733391.501112050,1 min=1741733390.891523811,0 seq=1} lock=true stat=PENDING rts=1741733390.891523811,0 wto=false gul=1741733391.391523811,0

From this we can get the:
<ul>
<li>transaction_id_prefix = 'a5f339ac'
<li>contention_key = /Table/278560/1/1123722/"ON_TRACK_LIST"/0
<ul>
<li>object_type = Table
<li>descriptor_id = 278560
<li>index_id = 1
<li>encoded_primary_key = 1123722
<li>column_family = "ON_TRACK_LIST"
<li>column_family_id = 0
</ul>
<li>priority = 0.05242717
<li>timestamp = 1741733391.501112050 (March 11, 2025 10:49:51.501 PM GMT)
<li>minimum_ts = 1741733390.891523811 (March 11, 2025 10:49:50.891 PM GMT)
</ul>


## Contention Record

Since the above log message is no longer in the database we can search for a more recent serialization error.
```sql
SELECT waiting_txn_id, contending_pretty_key
FROM crdb_internal.transaction_contention_events                                                                                               
WHERE blocking_txn_fingerprint_id <> '\x0000000000000000'
  AND waiting_txn_fingerprint_id <> '\x0000000000000000'
  AND contention_type = 'SERIALIZATION_CONFLICT'
  AND collection_ts = (
    SELECT max(collection_ts)
    FROM crdb_internal.transaction_contention_events                                                                                               
    WHERE blocking_txn_fingerprint_id <> '\x0000000000000000'
      AND waiting_txn_fingerprint_id <> '\x0000000000000000'
      AND blocking_txn_fingerprint_id <> waiting_txn_fingerprint_id
      AND blocking_txn_fingerprint_id in (
        SELECT fingerprint_id FROM crdb_internal.transaction_statistics
      )
      AND contention_type = 'SERIALIZATION_CONFLICT'
  )
LIMIT 1;
```

```
             waiting_txn_id            |                                        contending_pretty_key
---------------------------------------+-------------------------------------------------------------------------------------------------------
  f1414e28-efec-4120-8f28-3da6182f827d | /Table/297993/1/"QuarkusQuartzScheduler"/"deployment-train-tracking-5dd5467659-xcccf1746668154058"/0
```

To find contention events related to the exception we can use the transaction_id 'prefix' and the contention key information
```sql
SELECT collection_ts, blocking_txn_fingerprint_id, waiting_txn_fingerprint_id
       database_name, schema_name, table_name, index_name, contention_type
FROM crdb_internal.transaction_contention_events
WHERE waiting_txn_id::STRING LIKE 'f1414e28%'
  AND contending_pretty_key = '/Table/297993/1/"QuarkusQuartzScheduler"/"deployment-train-tracking-5dd5467659-xcccf1746668154058"/0';
```

```
          collection_ts         | blocking_txn_fingerprint_id | waiting_txn_fingerprint_id
--------------------------------+-----------------------------+-----------------------------
  2025-05-08 06:18:20.489604+00 | \xbf524896907d9032          | \xce49c45c8f25f088

  database_name |  schema_name   |      table_name      |        index_name         |    contention_type
----------------+----------------+----------------------+---------------------------+-------------------------
  pds_cnnfr     | train_tracking | qrtz_scheduler_state | qrtz_scheduler_state_pkey | SERIALIZATION_CONFLICT

```


## Transaction Information

And then we can find information on the blocking and waiting transactions based on the contention information
```sql
WITH ev AS (
  SELECT *
  FROM (
    VALUES
      ('blocking', decode('bf524896907d9032', 'hex')),
      ('waiting', decode('ce49c45c8f25f088', 'hex'))
  ) AS t (role, fingerprint_id)
)
SELECT ev.role, tx.aggregated_ts, tx.fingerprint_id, tx.app_name, tx.metadata, tx.statistics, tx.aggregation_interval
FROM crdb_internal.transaction_statistics tx
JOIN ev ON ev.fingerprint_id = tx.fingerprint_id
WHERE tx.app_name = 'train_tracking'
  AND tx.aggregated_ts = date_trunc('hour', '2025-05-08 06:18:20.489604+00'::timestamptz);
```

| column | value |
| -- | -- |
| **role** | blocking |
| **aggregated_ts** | 2025-05-08 22:00:00+00 |
| **aggregation_interval** | 01:00:00 |
| **fingerprint_id** | \xbf524896907d9032 |
| **app_name** | train_tracking |
| **metadata** | {"stmtFingerprintIDs": ["4f0cc826a3fbce3e", "9997a00207b8e9db", "121b79d1ad0a272a"]} |

<details>
<summary>statistics</summary>
<pre>
{
	"execution_statistics": {
		"cnt": 4,
		"contentionTime": {
			"mean": 0,
			"sqDiff": 0
		},
		"cpuSQLNanos": {
			"mean": 152122,
			"sqDiff": 49931202598
		},
		"maxDiskUsage": {
			"mean": 0,
			"sqDiff": 0
		},
		"maxMemUsage": {
			"mean": 7.68E+3,
			"sqDiff": 7.86432E+7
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
			"mean": 1322.25,
			"sqDiff": 11346.75
		},
		"cnt": 4,
		"commitLat": {
			"mean": 0.032760520249999994,
			"sqDiff": 0.0014724056619917288
		},
		"idleLat": {
			"mean": 0.03750867,
			"sqDiff": 0.005605736459042886
		},
		"maxRetries": 0,
		"numRows": {
			"mean": 11.75,
			"sqDiff": 0.75
		},
		"retryLat": {
			"mean": 0,
			"sqDiff": 0
		},
		"rowsRead": {
			"mean": 10.75,
			"sqDiff": 0.75
		},
		"rowsWritten": {
			"mean": 1,
			"sqDiff": 0
		},
		"svcLat": {
			"mean": 0.0515039795,
			"sqDiff": 0.004753298370098376
		}
	}
}
</pre>
</details>

| column | value |
| -- | -- |
| **role** | waiting |
| **aggregated_ts** | 2025-05-08 22:00:00+00 |
| **aggregation_interval** | 01:00:00 |
| **fingerprint_id** | \xce49c45c8f25f088 |
| **app_name** | train_tracking |
| **metadata** | {"stmtFingerprintIDs": ["4f0cc826a3fbce3e", "9997a00207b8e9db"]} |

<details>
<summary>statistics</summary>
<pre>
{
	"execution_statistics": {
		"cnt": 539,
		"contentionTime": {
			"mean": 0.0002639707773654917,
			"sqDiff": 0.011214309207888377
		},
		"cpuSQLNanos": {
			"mean": 4133.419294990723,
			"sqDiff": 549838832695.2393
		},
		"maxDiskUsage": {
			"mean": 0,
			"sqDiff": 0
		},
		"maxMemUsage": {
			"mean": 683.9332096474953,
			"sqDiff": 14847369261.595549
		},
		"mvccIteratorStats": {
			"blockBytes": {
				"mean": 19305.367346938776,
				"sqDiff": 11851112489291.264
			},
			"blockBytesInCache": {
				"mean": 19305.367346938776,
				"sqDiff": 11851112489291.264
			},
			"keyBytes": {
				"mean": 19305.367346938776,
				"sqDiff": 11851112489291.264
			},
			"pointCount": {
				"mean": 0.5213358070500925,
				"sqDiff": 8630.504638218923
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
				"mean": 0.05009276437847868,
				"sqDiff": 79.64749536178111
			},
			"seekCountInternal": {
				"mean": 0.05009276437847868,
				"sqDiff": 79.64749536178111
			},
			"stepCount": {
				"mean": 0.2504638218923932,
				"sqDiff": 1991.1873840445269
			},
			"stepCountInternal": {
				"mean": 0.5046382189239331,
				"sqDiff": 8086.738404452689
			},
			"valueBytes": {
				"mean": 5.576994434137292,
				"sqDiff": 1065825.5547309832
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
			"mean": 1577.3487940630796,
			"sqDiff": 265136.42671614233
		},
		"cnt": 539,
		"commitLat": {
			"mean": 0.034972450853432285,
			"sqDiff": 7.679629259764605
		},
		"idleLat": {
			"mean": 0.06742856014656771,
			"sqDiff": 9.973884348957412
		},
		"maxRetries": 0,
		"numRows": {
			"mean": 12.970315398886827,
			"sqDiff": 17.525046382189274
		},
		"retryLat": {
			"mean": 0,
			"sqDiff": 0
		},
		"rowsRead": {
			"mean": 12.970315398886827,
			"sqDiff": 17.525046382189274
		},
		"rowsWritten": {
			"mean": 1,
			"sqDiff": 0
		},
		"svcLat": {
			"mean": 0.09260740705194806,
			"sqDiff": 8.37623685942201
		}
	}
}
</pre>
</details>


## Statement Information

And then we can find information on statements related to the blocking and waiting transactions based on the contention information
```sql
WITH ev AS (
  SELECT *
  FROM (
    VALUES
      ('blocking', decode('bf524896907d9032', 'hex')),
      ('waiting', decode('ce49c45c8f25f088', 'hex'))
  ) AS t (role, fingerprint_id)
)
SELECT ev.role, st.aggregated_ts, st.fingerprint_id, st.transaction_fingerprint_id, st.plan_hash, st.app_name,
       st.metadata, st.statistics, st.sampled_plan, st.aggregation_interval, st.index_recommendations
FROM crdb_internal.statement_statistics st
JOIN ev ON ev.fingerprint_id = st.transaction_fingerprint_id
WHERE metadata ? 'querySummary'
  AND metadata ->> 'querySummary' LIKE '%qrtz_scheduler_state%'
  AND st.aggregated_ts = date_trunc('hour', '2025-05-08 06:18:20.489604+00'::timestamptz)
  AND st.app_name = 'train_tracking';
```

### Contention Statements

| column | value |
| -- | -- |
| **role** | blocking |
| **aggregated_ts** | 2025-05-08 22:00:00+00 |
| **fingerprint_id** | \x4f0cc826a3fbce3e |
| **transaction_fingerprint_id** | \xbf524896907d9032 |
| **plan_hash** | \x491e2ad9dec3c779 |
| **app_name** | train_tracking |
| **sampled_plan** | {"Children": [], "Name": ""} |
| **aggregation_interval** | 01:00:00 |
| **index_recommendations** | {} |

<details>
<summary>metadata</summary>
<pre>
{
	"db": "pds_cnnfr",
	"distsql": false,
	"fullScan": false,
	"implicitTxn": false,
	"query": "SELECT * FROM qrtz_scheduler_state WHERE sched_name = _",
	"querySummary": "SELECT * FROM qrtz_scheduler_state",
	"stmtType": "TypeDML",
	"vec": true
}
</pre>
</details>

<details>
<summary>statistics</summary>
<pre>
{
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
	"index_recommendations": [],
	"statistics": {
		"bytesRead": {
			"mean": 1332.5,
			"sqDiff": 12607.499999999996
		},
		"cnt": 6,
		"failureCount": 0,
		"firstAttemptCnt": 6,
		"idleLat": {
			"mean": 0,
			"sqDiff": 0
		},
		"indexes": ["297993@1"],
		"lastErrorCode": "",
		"lastExecAt": "2025-05-08T22:22:15.511203971Z",
		"latencyInfo": {
			"max": 0.145174186,
			"min": 0.000538829,
			"p50": 0.001450459,
			"p90": 0.001450459,
			"p99": 0.001450459
		},
		"maxRetries": 0,
		"nodes": [],
		"numRows": {
			"mean": 10.833333333333334,
			"sqDiff": 0.8333333333333331
		},
		"ovhLat": {
			"mean": 0.0000017306666666692147,
			"sqDiff": 4.593313333443199E-13
		},
		"parseLat": {
			"mean": 0,
			"sqDiff": 0
		},
		"planGists": ["AgGSsCQCAA8CAAAGCA=="],
		"planLat": {
			"mean": 0.00012205916666666667,
			"sqDiff": 2.4429522874833324E-8
		},
		"regions": [],
		"rowsRead": {
			"mean": 10.833333333333334,
			"sqDiff": 0.8333333333333331
		},
		"rowsWritten": {
			"mean": 0,
			"sqDiff": 0
		},
		"runLat": {
			"mean": 0.02702030266666666,
			"sqDiff": 0.01682861839957885
		},
		"svcLat": {
			"mean": 0.027144092499999998,
			"sqDiff": 0.016867734417827795
		}
	}
}
</pre>
</details>

| column | value |
| -- | -- |
| **role** | blocking |
| **aggregated_ts** | 2025-05-08 22:00:00+00 |
| **fingerprint_id** | \x121b79d1ad0a272a |
| **transaction_fingerprint_id** | \xbf524896907d9032 |
| **plan_hash** | \x7ca95f4a5ff64c58 |
| **app_name** | train_tracking |
| **sampled_plan** | {"Children": [], "Name": ""} |
| **aggregation_interval** | 01:00:00 |
| **index_recommendations** | {} |

<details>
<summary>metadata</summary>
<pre>
{
	"db": "pds_cnnfr",
	"distsql": false,
	"fullScan": false,
	"implicitTxn": false,
	"query": "INSERT INTO qrtz_scheduler_state(sched_name, instance_name, last_checkin_time, checkin_interval) VALUES (_, __more__)",
	"querySummary": "INSERT INTO qrtz_scheduler_state(sched_name, ins...)",
	"stmtType": "TypeDML",
	"vec": true
}
</pre>
</details>

<details>
<summary>statistics</summary>
<pre>
{
	"execution_statistics": {
		"cnt": 5,
		"contentionTime": {
			"mean": 0,
			"sqDiff": 0
		},
		"cpuSQLNanos": {
			"mean": 209790.2,
			"sqDiff": 32483994918.8
		},
		"maxDiskUsage": {
			"mean": 0,
			"sqDiff": 0
		},
		"maxMemUsage": {
			"mean": 1.024E+4,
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
	"index_recommendations": [],
	"statistics": {
		"bytesRead": {
			"mean": 0,
			"sqDiff": 0
		},
		"cnt": 6,
		"failureCount": 0,
		"firstAttemptCnt": 6,
		"idleLat": {
			"mean": 0.03422154383333333,
			"sqDiff": 0.016956476600485347
		},
		"indexes": [],
		"lastErrorCode": "",
		"lastExecAt": "2025-05-08T22:22:15.515743218Z",
		"latencyInfo": {
			"max": 0.014342476,
			"min": 0.000463257,
			"p50": 0.000463257,
			"p90": 0.000463257,
			"p99": 0.000463257
		},
		"maxRetries": 0,
		"nodes": [4, 6, 8, 9],
		"numRows": {
			"mean": 1,
			"sqDiff": 0
		},
		"ovhLat": {
			"mean": 9.60500000000089E-7,
			"sqDiff": 4.3057149999990035E-13
		},
		"parseLat": {
			"mean": 0,
			"sqDiff": 0
		},
		"planGists": ["AiACkrAkAA=="],
		"planLat": {
			"mean": 0.00008357133333333332,
			"sqDiff": 1.1105899953333336E-9
		},
		"regions": ["us-east-1a", "us-east-2"],
		"rowsRead": {
			"mean": 0,
			"sqDiff": 0
		},
		"rowsWritten": {
			"mean": 1,
			"sqDiff": 0
		},
		"runLat": {
			"mean": 0.003123081833333334,
			"sqDiff": 0.00015040944905175488
		},
		"svcLat": {
			"mean": 0.0032076136666666665,
			"sqDiff": 0.00015014875656446536
		}
	}
}
</pre>
</details>

| column | value |
| -- | -- |
| **role** | blocking |
| **aggregated_ts** | 2025-05-08 22:00:00+00 |
| **fingerprint_id** | \x9997a00207b8e9db |
| **transaction_fingerprint_id** | \xbf524896907d9032 |
| **plan_hash** | \x218745f1f8f72a55 |
| **app_name** | train_tracking |
| **sampled_plan** | {"Children": [], "Name": ""} |
| **aggregation_interval** | 01:00:00 |
| **index_recommendations** | {} |

<details>
<summary>metadata</summary>
<pre>
{
	"db": "pds_cnnfr",
	"distsql": false,
	"fullScan": false,
	"implicitTxn": false,
	"query": "UPDATE qrtz_scheduler_state SET last_checkin_time = _ WHERE (sched_name = _) AND (instance_name = _)",
	"querySummary": "UPDATE qrtz_scheduler_state SET last_checkin_ti... WHERE (sched_name = _...)...",
	"stmtType": "TypeDML",
	"vec": true
}
</pre>
</details>

<details>
<summary>statistics</summary>
<pre>
{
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
	"index_recommendations": [],
	"statistics": {
		"bytesRead": {
			"mean": 0,
			"sqDiff": 0
		},
		"cnt": 6,
		"failureCount": 0,
		"firstAttemptCnt": 6,
		"idleLat": {
			"mean": 0.029120049999999998,
			"sqDiff": 0.016838450672878993
		},
		"indexes": ["297993@1"],
		"lastErrorCode": "",
		"lastExecAt": "2025-05-08T22:22:15.513586418Z",
		"latencyInfo": {
			"max": 0.014436898,
			"min": 0.000571164,
			"p50": 0.002027193,
			"p90": 0.002027193,
			"p99": 0.002027193
		},
		"maxRetries": 0,
		"nodes": [],
		"numRows": {
			"mean": 0,
			"sqDiff": 0
		},
		"ovhLat": {
			"mean": 0.000001436333333333343,
			"sqDiff": 2.377613333332387E-13
		},
		"parseLat": {
			"mean": 0,
			"sqDiff": 0
		},
		"planGists": ["AgGSsCQCAA8CAAAHCgUKIZKwJAAA"],
		"planLat": {
			"mean": 0.0002647985,
			"sqDiff": 2.4566063327500002E-8
		},
		"regions": [],
		"rowsRead": {
			"mean": 0,
			"sqDiff": 0
		},
		"rowsWritten": {
			"mean": 0,
			"sqDiff": 0
		},
		"runLat": {
			"mean": 0.003024581,
			"sqDiff": 0.00015183366544190203
		},
		"svcLat": {
			"mean": 0.0032908158333333336,
			"sqDiff": 0.00015083360404264285
		}
	}
}
</pre>
</details>

| column | value |
| -- | -- |
| **role** | waiting |
| **aggregated_ts** | 2025-05-08 22:00:00+00 |
| **fingerprint_id** | \x4f0cc826a3fbce3e |
| **transaction_fingerprint_id** | \xce49c45c8f25f088 |
| **plan_hash** | \x491e2ad9dec3c779 |
| **app_name** | train_tracking |
| **sampled_plan** | {"Children": [], "Name": ""} |
| **aggregation_interval** | 01:00:00 |
| **index_recommendations** | {} |

<details>
<summary>metadata</summary>
<pre>
{
	"db": "pds_cnnfr",
	"distsql": false,
	"fullScan": false,
	"implicitTxn": false,
	"query": "SELECT * FROM qrtz_scheduler_state WHERE sched_name = _",
	"querySummary": "SELECT * FROM qrtz_scheduler_state",
	"stmtType": "TypeDML",
	"vec": true
}
</pre>
</details>

<details>
<summary>statistics</summary>
<pre>
{
	"execution_statistics": {
		"cnt": 47,
		"contentionTime": {
			"mean": 0.01033987910638298,
			"sqDiff": 0.07214567867302729
		},
		"cpuSQLNanos": {
			"mean": 26192.702127659573,
			"sqDiff": 2233899173.8297873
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
				"mean": 569226.5531914893,
				"sqDiff": 11215341121.617035
			},
			"blockBytesInCache": {
				"mean": 566574.5531914893,
				"sqDiff": 27333442393.61703
			},
			"keyBytes": {
				"mean": 566574.5531914893,
				"sqDiff": 27333442393.61703
			},
			"pointCount": {
				"mean": 30.06382978723404,
				"sqDiff": 4.808510638297868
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
				"mean": 15,
				"sqDiff": 0
			},
			"stepCountInternal": {
				"mean": 30.06382978723404,
				"sqDiff": 4.808510638297868
			},
			"valueBytes": {
				"mean": 305.21276595744683,
				"sqDiff": 86599.87234042553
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
	"index_recommendations": [],
	"statistics": {
		"bytesRead": {
			"mean": 1474.5065565808645,
			"sqDiff": 403890.66148616
		},
		"cnt": 2059,
		"failureCount": 0,
		"firstAttemptCnt": 2059,
		"idleLat": {
			"mean": 2.2207430791646435E-7,
			"sqDiff": 3.107916849963089E-8
		},
		"indexes": ["297993@1"],
		"lastErrorCode": "",
		"lastExecAt": "2025-05-08T22:37:43.845336828Z",
		"latencyInfo": {
			"max": 0.906182482,
			"min": 0.000447688,
			"p50": 0.001790809,
			"p90": 0.001790809,
			"p99": 0.001790809
		},
		"maxRetries": 0,
		"nodes": [1, 2, 3, 4, 5, 6, 7, 8, 9],
		"numRows": {
			"mean": 11.987858183584263,
			"sqDiff": 26.69645458960648
		},
		"ovhLat": {
			"mean": 0.0000017438169014084913,
			"sqDiff": 1.590098905971706E-9
		},
		"parseLat": {
			"mean": 0,
			"sqDiff": 0
		},
		"planGists": ["AgGSsCQCAA8CAAAGCA=="],
		"planLat": {
			"mean": 0.0000927659062651773,
			"sqDiff": 0.0000018914433871389098
		},
		"regions": ["us-east-1a", "us-east-1b", "us-east-2"],
		"rowsRead": {
			"mean": 11.987858183584263,
			"sqDiff": 26.69645458960648
		},
		"rowsWritten": {
			"mean": 0,
			"sqDiff": 0
		},
		"runLat": {
			"mean": 0.015060830610490527,
			"sqDiff": 3.091514828969043
		},
		"svcLat": {
			"mean": 0.015155340333657117,
			"sqDiff": 3.0915869580039916
		}
	}
}
</pre>
</details>

| column | value |
| -- | -- |
| **role** | waiting |
| **aggregated_ts** | 2025-05-08 22:00:00+00 |
| **fingerprint_id** | \x9997a00207b8e9db |
| **transaction_fingerprint_id** | \xce49c45c8f25f088 |
| **plan_hash** | \x218745f1f8f72a55 |
| **app_name** | train_tracking |
| **sampled_plan** | {"Children": [], "Name": ""} |
| **aggregation_interval** | 01:00:00 |
| **index_recommendations** | {} |

<details>
<summary>metadata</summary>
<pre>
{
	"db": "pds_cnnfr",
	"distsql": false,
	"fullScan": false,
	"implicitTxn": false,
	"query": "UPDATE qrtz_scheduler_state SET last_checkin_time = _ WHERE (sched_name = _) AND (instance_name = _)",
	"querySummary": "UPDATE qrtz_scheduler_state SET last_checkin_ti... WHERE (sched_name = _...)...",
	"stmtType": "TypeDML",
	"vec": true
}
</pre>
</details>

<details>
<summary>statistics</summary>
<pre>
{
	"execution_statistics": {
		"cnt": 47,
		"contentionTime": {
			"mean": 0,
			"sqDiff": 0
		},
		"cpuSQLNanos": {
			"mean": 217032.1489361702,
			"sqDiff": 85205930511.95744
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
				"mean": 788349,
				"sqDiff": 2959206687839.9995
			},
			"blockBytesInCache": {
				"mean": 787506,
				"sqDiff": 2942117120394
			},
			"keyBytes": {
				"mean": 787506,
				"sqDiff": 2942117120394
			},
			"pointCount": {
				"mean": 1.4042553191489362,
				"sqDiff": 107.31914893617022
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
				"mean": 0.40425531914893614,
				"sqDiff": 107.31914893617022
			},
			"valueBytes": {
				"mean": 23.06382978723404,
				"sqDiff": 52766.8085106383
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
	"index_recommendations": [],
	"statistics": {
		"bytesRead": {
			"mean": 105,
			"sqDiff": 0
		},
		"cnt": 2059,
		"failureCount": 0,
		"firstAttemptCnt": 2059,
		"idleLat": {
			"mean": 0.017254695261777562,
			"sqDiff": 3.0940434133393566
		},
		"indexes": ["297993@1"],
		"lastErrorCode": "",
		"lastExecAt": "2025-05-08T22:37:43.871681565Z",
		"latencyInfo": {
			"max": 0.428257755,
			"min": 0.000655053,
			"p50": 0.002259553,
			"p90": 0.026107494,
			"p99": 0.027366587
		},
		"maxRetries": 0,
		"nodes": [1, 2, 3, 4, 5, 6, 7, 8, 9],
		"numRows": {
			"mean": 1,
			"sqDiff": 0
		},
		"ovhLat": {
			"mean": 0.000001457092277804696,
			"sqDiff": 1.7394619404672508E-9
		},
		"parseLat": {
			"mean": 0,
			"sqDiff": 0
		},
		"planGists": ["AgGSsCQCAA8CAAAHCgUKIZKwJAAA"],
		"planLat": {
			"mean": 0.00022937496891694994,
			"sqDiff": 0.000004976094461846014
		},
		"regions": ["us-east-1a", "us-east-1b", "us-east-2"],
		"rowsRead": {
			"mean": 1,
			"sqDiff": 0
		},
		"rowsWritten": {
			"mean": 1,
			"sqDiff": 0
		},
		"runLat": {
			"mean": 0.019385662395823216,
			"sqDiff": 0.5541962760067216
		},
		"svcLat": {
			"mean": 0.01961649445701797,
			"sqDiff": 0.5540149967697048
		}
	}
}
</pre>
</details>

### Blocking Statement SQL
```sql
WITH ev AS (
  SELECT *
  FROM (
    VALUES
      ('blocking', decode('bf524896907d9032', 'hex')),
      ('waiting', decode('ce49c45c8f25f088', 'hex'))
  ) AS t (role, fingerprint_id)
),
txn AS (
  SELECT
    metadata->'stmtFingerprintIDs' AS stmt_ids
  FROM crdb_internal.transaction_statistics tx
  JOIN ev ON ev.fingerprint_id = tx.fingerprint_id
  WHERE ev.role = 'blocking'
),
exploded AS (
  SELECT
    jsonb_array_elements_text(stmt_ids) AS stmt_hex,
    row_number() OVER() AS ord
  FROM txn
)
SELECT
  ord, st.aggregated_ts, st.fingerprint_id, st.transaction_fingerprint_id,
  st.plan_hash, st.app_name, st.metadata, st.statistics, st.sampled_plan,
  st.aggregation_interval, st.index_recommendations
FROM crdb_internal.statement_statistics st
JOIN exploded on stmt_hex = encode(st.fingerprint_id, 'hex')
WHERE st.aggregated_ts = date_trunc('hour', '2025-05-08 06:18:20.489604+00'::timestamptz);
  AND st.app_name = 'train_tracking'
ORDER BY ord;
```

### Waiting Statement SQL
```sql
WITH ev AS (
  SELECT *
  FROM (
    VALUES
      ('blocking', decode('bf524896907d9032', 'hex')),
      ('waiting', decode('ce49c45c8f25f088', 'hex'))
  ) AS t (role, fingerprint_id)
),
txn AS (
  SELECT
    metadata->'stmtFingerprintIDs' AS stmt_ids
  FROM crdb_internal.transaction_statistics tx
  JOIN ev ON ev.fingerprint_id = tx.fingerprint_id
  WHERE ev.role = 'waiting'
),
exploded AS (
  SELECT
    jsonb_array_elements_text(stmt_ids) AS stmt_hex,
    row_number() OVER() AS ord
  FROM txn
)
SELECT
  ord, st.aggregated_ts, st.fingerprint_id, st.transaction_fingerprint_id,
  st.plan_hash, st.app_name, st.metadata, st.statistics, st.sampled_plan,
  st.aggregation_interval, st.index_recommendations
FROM crdb_internal.statement_statistics st
JOIN exploded on stmt_hex = encode(st.fingerprint_id, 'hex')
WHERE st.aggregated_ts = date_trunc('hour', '2025-05-08 06:18:20.489604+00'::timestamptz);
  AND st.app_name = 'train_tracking'
ORDER BY ord;
```