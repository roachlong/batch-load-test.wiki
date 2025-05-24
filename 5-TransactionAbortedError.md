## Initial Setup
Open a SQL session on your favorite database and create a table with three records.
```
$ cockroach sql --url postgresql://root@localhost:26257/defaultdb?sslmode=disable -e """
DROP TABLE IF EXISTS kv;
CREATE TABLE kv (id INT PRIMARY KEY, value INT);
INSERT INTO kv VALUES (1, 100), (2, 200), (3, 300);
"""
```

Then open separate terminals for Sessions A and B
```
$ cockroach sql --url postgresql://root@localhost:26257/defaultdb?sslmode=disable
SET application_name = 'sessionA';
```

```
$ cockroach sql --url postgresql://root@localhost:26257/defaultdb?sslmode=disable
SET application_name = 'sessionB';
```


## ABORT_REASON_PUSHER_ABORTED Example
| Session A | Session B |
| --- | --- |
| BEGIN; | BEGIN; |
| SELECT * FROM kv WHERE id=2 FOR UPDATE; | |
| | SELECT * FROM kv WHERE id=3 FOR UPDATE; |
| SELECT * FROM kv WHERE id=3 FOR UPDATE; | |
| | SELECT * FROM kv WHERE id=2 FOR UPDATE; |
| ```aborted``` | COMMIT; |
| COMMIT; | |

Session A should now report the conflict and rollback:
```
ERROR: restart transaction: TransactionRetryWithProtoRefreshError: TransactionAbortedError(ABORT_REASON_PUSHER_ABORTED): "sql txn" meta={id=83add928 key=/Table/183/1/2/0 iso=Serializable pri=0.02845917 epo=0 ts=1748066036.163966000,0 min=1748065943.618778000,0 seq=0} lock=true stat=ABORTED rts=1748065943.618778000,0 wto=false gul=1748065944.118778000,0 obs={n1@1748065943.618778000,0}
SQLSTATE: 40001
HINT: See: https://www.cockroachlabs.com/docs/v25.2/transaction-retry-error-reference.html#abort_reason_pusher_aborted
ROLLBACK
```


## Contention Analysis
We encapsulated the logic to retrieve statements related to this conflict in a [UDF](https://github.com/roachlong/batch-load-test/blob/main/sql/inspect_contention_from_exception.sql) which can be executed for this sample exception as follows.
```
SELECT * 
FROM inspect_contention_from_exception(
  'ERROR: restart transaction: TransactionRetryWithProtoRefreshError: TransactionAbortedError(ABORT_REASON_PUSHER_ABORTED): "sql txn" meta={id=83add928 key=/Table/183/1/2/0 iso=Serializable pri=0.02845917 epo=0 ts=1748066036.163966000,0 min=1748065943.618778000,0 seq=0} lock=true stat=ABORTED rts=1748065943.618778000,0 wto=false gul=1748065944.118778000,0 obs={n1@1748065943.618778000,0}',
  'sessionA',    -- app_name default
  'public',      -- schema_name default
  'diff_app'     -- contention option
);
```

Which yields the following results for the above example:
```
[
	{
		"ord": 1,
		"role": "waiting",
		"status": null,
		"collection_ts": null,
		"aggregated_ts": "2025-05-24 06:00:00+00",
		"app_name": "sessionA",
		"database_name": null,
		"schema_name": null,
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"ef75407baaf1da58",
				"d688b78db1e6e4cb",
				"ef75407baaf1da58"
			]
		},
		"txn_statistics": {...},
		"contention_type": null,
		"contention": false,
		"fingerprint_id": "D688B78DB1E6E4CB",
		"transaction_fingerprint_id": "FBB1FA502A08CF5D",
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
		"stmt_statistics": {...},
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
		"role": "waiting",
		"status": "failed",
		"collection_ts": "2025-05-24 05:53:34.068483+00",
		"aggregated_ts": "2025-05-24 06:00:00+00",
		"app_name": "sessionA",
		"database_name": "defaultdb",
		"schema_name": "public",
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"ef75407baaf1da58",
				"d688b78db1e6e4cb",
				"ef75407baaf1da58"
			]
		},
		"txn_statistics": {...},
		"contention_type": null,
		"contention": false,
		"fingerprint_id": "EF75407BAAF1DA58",
		"transaction_fingerprint_id": "FBB1FA502A08CF5D",
		"plan_hash": "E86F029AD1A88C71",
		"stmt_metadata": {
			"db": "defaultdb",
			"distsql": false,
			"fullScan": false,
			"implicitTxn": false,
			"query": "SELECT * FROM kv WHERE id = _ FOR UPDATE",
			"querySummary": "SELECT * FROM kv",
			"stmtType": "TypeDML",
			"vec": true
		},
		"stmt_statistics": {...},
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
		"role": "waiting",
		"status": null,
		"collection_ts": null,
		"aggregated_ts": "2025-05-24 06:00:00+00",
		"app_name": "sessionA",
		"database_name": null,
		"schema_name": null,
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"ef75407baaf1da58",
				"d688b78db1e6e4cb",
				"ef75407baaf1da58"
			]
		},
		"txn_statistics": {...},
		"contention_type": null,
		"contention": false,
		"fingerprint_id": "D688B78DB1E6E4CB",
		"transaction_fingerprint_id": "FBB1FA502A08CF5D",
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
		"stmt_statistics": {...},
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
		"status": "failed",
		"collection_ts": "2025-05-24 05:53:34.068483+00",
		"aggregated_ts": "2025-05-24 06:00:00+00",
		"app_name": "sessionA",
		"database_name": "defaultdb",
		"schema_name": "public",
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"ef75407baaf1da58",
				"d688b78db1e6e4cb",
				"ef75407baaf1da58"
			]
		},
		"txn_statistics": {...},
		"contention_type": null,
		"contention": false,
		"fingerprint_id": "EF75407BAAF1DA58",
		"transaction_fingerprint_id": "FBB1FA502A08CF5D",
		"plan_hash": "E86F029AD1A88C71",
		"stmt_metadata": {
			"db": "defaultdb",
			"distsql": false,
			"fullScan": false,
			"implicitTxn": false,
			"query": "SELECT * FROM kv WHERE id = _ FOR UPDATE",
			"querySummary": "SELECT * FROM kv",
			"stmtType": "TypeDML",
			"vec": true
		},
		"stmt_statistics": {...},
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