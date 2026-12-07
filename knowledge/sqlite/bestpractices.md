# SQLite best practices

- Bind query parameters through the driver. Verify `PRAGMA foreign_keys = ON` on every connection during pool initialization. Use transactions for changes that must succeed together and keep write transactions short.
- Add indexes based on real queries. Run `EXPLAIN QUERY PLAN` for important queries. Consider WAL for concurrent reads and writes on a suitable filesystem. Configure a lock wait timeout and handle `SQLITE_BUSY`.
- Use a consistent backup mechanism provided by SQLite or the driver and test restoration. In WAL mode, avoid copying only the live database file because committed changes can remain in the WAL.

See [SQLite WAL](https://sqlite.org/wal.html) and the [SQLite Backup API](https://sqlite.org/backup.html).
