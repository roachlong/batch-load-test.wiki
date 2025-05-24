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
| BEGIN; | |
| SELECT * FROM kv; | |
| | BEGIN; |
| | SELECT * FROM kv; |
| UPDATE kv SET value=222 WHERE id=2; | |
| | UPDATE kv SET value=333 WHERE id=3; |
| COMMIT; | |
| | COMMIT; |

Session B should now report the conflict and rollback:
```
ERROR: restart transaction: TransactionRetryWithProtoRefreshError: TransactionRetryError: retry txn (RETRY_SERIALIZABLE - failed preemptive refresh due to encountered recently written committed value /Table/183/1/2/0 @1748071325.930252000,2): "sql txn" meta={id=7b01f4ba key=/Table/183/1/3/0 iso=Serializable pri=0.00305185 epo=0 ts=1748071357.753510000,2 min=1748071286.673900000,0 seq=1} lock=true stat=PENDING rts=1748071286.673900000,0 wto=false gul=1748071287.173900000,0 obs={n1@1748071286.673900000,0}
SQLSTATE: 40001
HINT: See: https://www.cockroachlabs.com/docs/v25.2/transaction-retry-error-reference.html#retry_serializable
```


## Contention Analysis
We encapsulated the logic to retrieve statements related to this conflict in a [UDF](https://github.com/roachlong/batch-load-test/blob/main/sql/inspect_contention_from_exception.sql) which can be executed for this sample exception as follows.
```
SELECT * 
FROM inspect_contention_from_exception(
  'ERROR: restart transaction: TransactionRetryWithProtoRefreshError: TransactionRetryError: retry txn (RETRY_SERIALIZABLE - failed preemptive refresh due to encountered recently written committed value /Table/183/1/2/0 @1748071325.930252000,2): "sql txn" meta={id=7b01f4ba key=/Table/183/1/3/0 iso=Serializable pri=0.00305185 epo=0 ts=1748071357.753510000,2 min=1748071286.673900000,0 seq=1} lock=true stat=PENDING rts=1748071286.673900000,0 wto=false gul=1748071287.173900000,0 obs={n1@1748071286.673900000,0}',
  'sessionB',    -- app_name default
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
		"aggregated_ts": "2025-05-24 07:00:00+00",
		"app_name": "sessionB",
		"database_name": null,
		"schema_name": null,
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"bfd38255e2262ade",
				"d688b78db1e6e4cb",
				"55ae2057c7e870fc",
				"d688b78db1e6e4cb"
			]
		},
		"txn_statistics": {...},
		"contention_type": null,
		"contention": false,
		"fingerprint_id": "D688B78DB1E6E4CB",
		"transaction_fingerprint_id": "1DB522ECE22DA29A",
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
		"status": null,
		"collection_ts": null,
		"aggregated_ts": "2025-05-24 07:00:00+00",
		"app_name": "sessionB",
		"database_name": null,
		"schema_name": null,
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"bfd38255e2262ade",
				"d688b78db1e6e4cb",
				"55ae2057c7e870fc",
				"d688b78db1e6e4cb"
			]
		},
		"txn_statistics": {...},
		"contention_type": null,
		"contention": false,
		"fingerprint_id": "BFD38255E2262ADE",
		"transaction_fingerprint_id": "1DB522ECE22DA29A",
		"plan_hash": "A879A68A253D0C83",
		"stmt_metadata": {
			"db": "defaultdb",
			"distsql": false,
			"fullScan": true,
			"implicitTxn": false,
			"query": "SELECT * FROM kv",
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
		"aggregated_ts": "2025-05-24 07:00:00+00",
		"app_name": "sessionB",
		"database_name": null,
		"schema_name": null,
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"bfd38255e2262ade",
				"d688b78db1e6e4cb",
				"55ae2057c7e870fc",
				"d688b78db1e6e4cb"
			]
		},
		"txn_statistics": {...},
		"contention_type": null,
		"contention": false,
		"fingerprint_id": "D688B78DB1E6E4CB",
		"transaction_fingerprint_id": "1DB522ECE22DA29A",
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
		"collection_ts": "2025-05-24 07:22:40.751309+00",
		"aggregated_ts": "2025-05-24 07:00:00+00",
		"app_name": "sessionB",
		"database_name": "defaultdb",
		"schema_name": "public",
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"bfd38255e2262ade",
				"d688b78db1e6e4cb",
				"55ae2057c7e870fc",
				"d688b78db1e6e4cb"
			]
		},
		"txn_statistics": {...},
		"contention_type": null,
		"contention": false,
		"fingerprint_id": "55AE2057C7E870FC",
		"transaction_fingerprint_id": "1DB522ECE22DA29A",
		"plan_hash": "D9A452A89A5115A5",
		"stmt_metadata": {
			"db": "defaultdb",
			"distsql": false,
			"fullScan": false,
			"implicitTxn": false,
			"query": "UPDATE kv SET value = _ WHERE id = _",
			"querySummary": "UPDATE kv SET value = _ WHERE id = _",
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
		"ord": 5,
		"role": "waiting",
		"status": null,
		"collection_ts": null,
		"aggregated_ts": "2025-05-24 07:00:00+00",
		"app_name": "sessionB",
		"database_name": null,
		"schema_name": null,
		"table_name": null,
		"index_name": null,
		"txn_metadata": {
			"stmtFingerprintIDs": [
				"d688b78db1e6e4cb",
				"bfd38255e2262ade",
				"d688b78db1e6e4cb",
				"55ae2057c7e870fc",
				"d688b78db1e6e4cb"
			]
		},
		"txn_statistics": {...},
		"contention_type": null,
		"contention": false,
		"fingerprint_id": "D688B78DB1E6E4CB",
		"transaction_fingerprint_id": "1DB522ECE22DA29A",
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
	}
]
```