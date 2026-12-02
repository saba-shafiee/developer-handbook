# Deploy Django behind Nginx

**Type:** Runbook

Prepare an application service account, virtual environment, reviewed Nginx configuration and a tested database backup. Use Gunicorn for WSGI or an ASGI server such as Daphne when the app needs ASGI features.

1. Install release dependencies and configure [Django host and origin settings](../django/host-and-csrf.md).
2. Run `python manage.py check --deploy` with deployment settings. Review the migration and recovery plan. Run `python manage.py collectstatic --noinput` if serving collected assets.
3. Configure a systemd unit with a dedicated user, working directory and virtual environment executable. Bind the upstream to loopback or a local socket. Run `sudo systemctl daemon-reload` after a unit change.
4. Verify the service with the [status and logs commands](service-commands.md). Give static assets their own Nginx route. Configure [WebSocket forwarding](websocket-proxy.md) on the relevant path.
5. Run `sudo nginx -t` before reload. Verify HTTPS, a static asset and a test authenticated write. Check the WebSocket handshake when applicable.

For a 502, compare the configured upstream against the bind address and inspect the service logs. If verification fails, restore the previous release and proxy configuration, then use the separately rehearsed recovery plan for database changes.

## Provision a fresh Ubuntu host

Use packages supported by the target Ubuntu release. Create a project virtual environment with `python3 -m venv .venv` and install the release requirements with `.venv/bin/python -m pip install -r requirements.txt`. Keep the release tree read-only for the application service where practical. Give its service account write access only to directories it owns or uses for runtime data, and confirm that Nginx can read the files it serves.

After installing the systemd unit, run `sudo systemctl enable --now example-app.service` if it should start at boot. Verify both `systemctl is-enabled example-app.service` and `systemctl is-active example-app.service`. Boot enablement and current service status are separate checks.
