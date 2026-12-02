# Compose readiness and persistence

**Type:** Knowledge base

Short-form `depends_on` orders startup. Long-form dependencies can wait for a health check:

```yaml
depends_on:
  db:
    condition: service_healthy
```

Define a healthcheck on `db`. An open port does not establish that credentials and schema are ready. Keep application retries for outages after startup and connect to dependencies by service name. Inside a container, `localhost` refers to that container.

Use a named volume for persistent data and a separate [logical backup](../databases/mysql-backup-restore.md). Verify configuration with the [service cheat sheet](service-commands.md). In Dockerfiles, set a work directory and copy dependency manifests before source files where that improves caching.
