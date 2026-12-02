# MySQL logical backup and restore

**Type:** Runbook

Use an isolated, compatible MySQL server for recovery rehearsals. Verify privileges, available disk space and client/server versions first.

1. Capture a restricted logical dump. Only promote the temporary file when the command succeeds.

   ```sh
   umask 077
   mkdir -p backups
   mysqldump --host=db.example.test --user=backup_operator --password --single-transaction --quick --no-tablespaces app_db > backups/app-db.sql.partial &&
     mv backups/app-db.sql.partial backups/app-db.sql
   ```

2. Inspect the dump for database-selection statements. Restore into a fresh scratch database using a narrowly scoped account.

   ```sh
   mysql --host=restore.example.test --user=restore_operator --password app_restore_test < backups/app-db.sql
   ```

3. Check the exit status, compare critical tables and representative row counts, and run a read-only application smoke test.

The transaction option provides a consistent snapshot for transactional tables such as InnoDB. Coordinate concurrent DDL and account for nontransactional tables, routines and events. Keep dumps in restricted storage. On partial restore failure, investigate the first error and retry into a fresh scratch database. Rehearse cutover and rollback separately.
