I'm using this page to capture notes on contention analysis before writing a stored proc to help identify contention based on application log exceptions.

1) [Overview](https://github.com/roachlong/batch-load-test/wiki/Overview): we'll start with a general overview of what a TransactionRetryWithProtoRefreshError exception looks like and how we can find the contention record and explore any conflicting statements.

2) [WriteTooOldError](https://github.com/roachlong/batch-load-test/wiki/WriteTooOldError): then show how to reproduce and analyze an example of a write to old error from the exception

