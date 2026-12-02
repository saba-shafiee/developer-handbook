# MySQL connection and transaction diagnostics

**Type:** Technical note

On Unix, MySQL may use a socket for `localhost`. Compare socket and TCP explicitly when a command works locally but fails in the application.

```sh
mysql --protocol=SOCKET --user=app_reader --password
mysql --protocol=TCP --host=127.0.0.1 --user=app_reader --password
```

Run `SELECT USER(), CURRENT_USER(), DATABASE();` and `SHOW GRANTS;` in each session. Compare the effective account and privileges before changing grants. MySQL statements such as `ALTER TABLE` can implicitly commit. Rehearse schema changes against a [scratch restore](mysql-backup-restore.md).
