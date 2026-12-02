# Developer Handbook

**Runbooks, cheat sheets, and engineering notes for everyday development and deployment.**

Use this handbook to diagnose a service, rehearse a recovery, or check deployment settings. Each entry includes practical examples and the context needed to adapt them.

## Find a guide

| Topic | Guide | Format |
| :--- | :--- | :--- |
| MySQL | [Logical backup and restore](databases/mysql-backup-restore.md) | Runbook |
| MySQL | [Connection and transaction diagnostics](databases/mysql-diagnostics.md) | Technical note |
| Linux operations | [systemd and Docker Compose commands](devops/service-commands.md) | Cheat sheet |
| Containers | [Compose readiness and persistence](devops/compose-readiness.md) | Knowledge base |
| Deployment | [Django behind Nginx](devops/django-nginx.md) | Runbook |
| Django | [Allowed hosts and trusted origins](django/host-and-csrf.md) | Technical note |
| Nginx | [WebSocket proxy headers](devops/websocket-proxy.md) | Code snippet |
| JavaScript | [Reproducible frontend builds](javascript/frontend-builds.md) | Runbook |

## Use and contribute

During an incident, start with the [service commands](devops/service-commands.md). For deployments and recovery, use the runbook for the relevant component. Adapt example hosts, paths, and service names to your environment. The procedures were reviewed as text and should be rehearsed in an isolated environment before operational use.

See the [contribution guide](CONTRIBUTING.md) for naming, examples, and verification standards.
