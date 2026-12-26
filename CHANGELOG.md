## 0.0.3

- Fix hang: a query waiting for its response now fails ("Connection closed while waiting for server response") when the connection is closed, instead of waiting forever
- Fix pool: a connection closed while in use is no longer put back in the pool ("Can not execute query: connection closed" on every later query)
- Fix transactional: the transaction flag is always reset, even when START TRANSACTION, COMMIT or ROLLBACK fails ("Already in transaction" forever on the connection)

## 0.0.2

- Fix readme and docs and close safely transactionnal connections

## 0.0.1

- Initial version.
