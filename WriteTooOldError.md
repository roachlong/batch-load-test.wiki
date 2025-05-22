## Explanation
A write to old error doesn't always imply a contention issue, it depends on the order of execution.  For example, if I have two transactions running at the same time such that

| Session A | Session B |
| --- | --- |
| opens a transaction context | |
| reads row 123 from table xyz | |
| | opens a transaction context |
| | writes to row 123 in table xyz |
| | commits transaction |
| writes to row 123 in table xyz | |
| receives a WriteTooOldError | |

Then this will not show up as contention because Session B committed it's changes before Session A attempted to write.  We don't know what the conflict was, because Session B's intents would have already been cleaned up.  We just know that Session A is trying to update a record that has changed since it's transaction was opened.

However, if I have two transactions running at the same time such that

| Session A | Session B |
| --- | --- |
| opens a transaction context | |
| | opens a transaction context |
| | reads row 123 from table xyz |
| writes to row 123 in table xyz | |
| | writes to row 123 in table xyz |
| | commits transaction |
| commits transaction | |
| | receives a WriteTooOldError |

Now we have contention and we know that the write intent from Session A is blocking any other changes until it's transaction completes.



## Example without Contention
Let's create a write to old based simply on a serializability.  Open a SQL session on your favorite database and create a table with one record.
```
$ cockroach sql --url postgresql://root@localhost:26257/defaultdb?sslmode=disable -e """
DROP TABLE IF EXISTS kv;
CREATE TABLE kv (id INT PRIMARY KEY, value INT);
INSERT INTO kv VALUES (1, 100);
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

Start a transaction as Session A and read from the table:
```
BEGIN;
  SELECT value FROM kv WHERE id = 1;
```

Under Session B start a transaction write to the table and commit your change.
```
BEGIN;
  UPDATE kv SET value = value + 10 WHERE id = 1;
COMMIT;
```

Back in Session A write to the same record and commit:
```
  UPDATE kv SET value = value + 1 WHERE id = 1;
COMMIT;
```

Session A should now report the conflict and rollback:
```
ERROR: restart transaction: TransactionRetryWithProtoRefreshError: WriteTooOldError: write for key /Table/182/1/1/0 at timestamp 1747855446.916703000,0 too old; must write at or above 1747855460.892182000,1: "sql txn" meta={id=9743ba7d key=/Table/182/1/1/0 iso=Serializable pri=0.03245790 epo=0 ts=1747855460.892182000,1 min=1747855446.916703000,0 seq=0} lock=true stat=PENDING rts=1747855446.916703000,0 wto=false gul=1747855447.416703000,0 obs={n1@1747855446.916703000,0}
SQLSTATE: 40001
HINT: See: https://www.cockroachlabs.com/docs/v25.2/transaction-retry-error-reference.html
ROLLBACK
```



## Example with Contention
Let's create a write to old contention event.  Again, open a SQL session on your favorite database and create a table with one record.
```
$ cockroach sql --url postgresql://root@localhost:26257/defaultdb?sslmode=disable -e """
DROP TABLE IF EXISTS kv;
CREATE TABLE kv (id INT PRIMARY KEY, value INT);
INSERT INTO kv VALUES (1, 100);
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

Start a transaction as Session A:
```
BEGIN;
```

Under Session B start a transaction that reads at a lower timestamp.
```
BEGIN;
  SELECT value FROM kv WHERE id = 1;
```

Back in Session A write to the table:
```
  UPDATE kv SET value = value + 10 WHERE id = 1;
```

Now in Session B try to stomp on Session A's write:
```
  UPDATE kv SET value = value + 1 WHERE id = 1;
COMMIT;
```

And then let's close the transaction on Session A:
```
COMMIT;
```

Session B should now report the conflict and rollback:
```
ERROR: restart transaction: TransactionRetryWithProtoRefreshError: WriteTooOldError: write for key /Table/173/1/1/0 at timestamp 1747839720.482350000,0 too old; must write at or above 1747839747.199281000,3: "sql txn" meta={id=aa32b8fb key=/Table/173/1/1/0 iso=Serializable pri=0.02878099 epo=0 ts=1747839747.199281000,3 min=1747839720.482350000,0 seq=0} lock=true stat=PENDING rts=1747839720.482350000,0 wto=false gul=1747839720.982350000,0 obs={n1@1747839720.482350000,0}
SQLSTATE: 40001
HINT: See: https://www.cockroachlabs.com/docs/v25.2/transaction-retry-error-reference.html
ROLLBACK
```



