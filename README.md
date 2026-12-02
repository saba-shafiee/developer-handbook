# Developer Handbook

A practical reference for deploying and troubleshooting Django and JavaScript applications, inspecting Linux services, and recovering MySQL data. It distills recurring patterns from engineering notes into environment-independent examples.

| Topic | Entry | Type |
| --- | --- | --- |
| MySQL | [Logical backup and restore](databases/mysql-backup-restore.md) | Runbook |
| MySQL | [Connection and transaction diagnostics](databases/mysql-diagnostics.md) | Technical note |
| Linux operations | [systemd and Compose commands](devops/service-commands.md) | Cheat sheet |
| Deployment | [Django behind Nginx](devops/django-nginx.md) | Runbook |
| Containers | [Compose readiness and persistence](devops/compose-readiness.md) | Knowledge base |
| Django | [Host and CSRF settings](django/host-and-csrf.md) | Technical note |
| Nginx | [WebSocket proxy headers](devops/websocket-proxy.md) | Code snippet |
| JavaScript | [Reproducible frontend builds](javascript/frontend-builds.md) | Runbook |

Start with the cheat sheet during triage. Use the matching runbook for changes or recovery. Examples use generic service names, hosts, paths, and databases. Adapt them to your versions and permissions and first validate operational steps in an isolated environment. The examples were reviewed as text and were not exercised against a live service.

See [CONTRIBUTING.md](CONTRIBUTING.md) for naming, examples, and verification standards.
