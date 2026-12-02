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

## Deploy with preloaded images

For a host without registry access, prepare approved images for the host architecture on a connected machine. Transfer the image archive and verify its checksum against a trusted manifest before running `docker load --input images.tar`. Check that the loaded tags match the Compose `image` values. On a Compose version that supports these options, run `docker compose up -d --no-build --pull never` to use the local images. Check `docker compose ps` and service logs, then verify an application request. Keep the previous image tags and deployment configuration for rollback.
