I'm using this page to capture notes on contention analysis before writing a stored proc to help identify contention based on application log exceptions.  See CockroachDB's [Transaction Retry Error Reference](https://www.cockroachlabs.com/docs/stable/transaction-retry-error-reference) documentation for more information.  Also refer to this excellent article on [Troubleshooting Workload Contention](https://github.com/cockroachlabs/cockroachdb-runbook-template/blob/main/diagnostic-support/troubleshooting-sql-contention.md).

This wiki is not meant to restate information that is readily available on retry errors and contention, but rather to investigate how these errors can be generated for evaluation purposes and to propose a query mechanism that will report transaction statements affected by retry errors.  This data can be provided for application teams to troubleshoot their processes and hopefully identify systematic issues and root causes.

1) [Overview](https://github.com/roachlong/batch-load-test/wiki/1-Overview): We'll start with a general overview of what a TransactionRetryWithProtoRefreshError exception looks like and discuss how we can find the contention record and explore any conflicting statements.

1) [WriteTooOldError](https://github.com/roachlong/batch-load-test/wiki/2-WriteTooOldError): Then we'll show how to generate a write to old exception and confirm how to pull the information from our crdb_internal tables.

1) [TransactionRetryError](https://github.com/roachlong/batch-load-test/wiki/3-TransactionRetryError): These failures generally indicate that a transaction timestamp was pushed past its deadline, even if there was no lock conflict.

1) [ReadWithinUncertaintyIntervalError](https://github.com/roachlong/batch-load-test/wiki/4-ReadWithinUncertaintyIntervalError): These don't show-up as contention events but we can still pull the transaction statements associated with the error.

1) [TransactionAbortedError](https://github.com/roachlong/batch-load-test/wiki/5-TransactionAbortedError): These are abort‐path errors that do not include a “blocking txn” ID in the error payload.

1) [StatementResults](https://github.com/roachlong/batch-load-test/wiki/6-Statement-Results): Then we'll explore the SQL that can be used to pull relevant information based on transaction retry error details.

