# Deploy Django behind Nginx

**Type:** Runbook

Prepare an application service account, virtual environment, reviewed Nginx configuration and a tested database backup. Use Gunicorn for WSGI or an ASGI server such as Daphne when the app needs ASGI features.

1. Install release dependencies and configure [Django host and origin settings](../django/host-and-csrf.md).
2. Run `python manage.py check --deploy` with deployment settings. Review the migration and recovery plan. Run `python manage.py collectstatic --noinput` if serving collected assets.
3. Configure a systemd unit with a dedicated user, working directory and virtual environment executable. Bind the upstream to loopback or a local socket. Run `sudo systemctl daemon-reload` after a unit change.
4. Verify the service with the [status and logs commands](service-commands.md). Give static assets their own Nginx route. Configure [WebSocket forwarding](websocket-proxy.md) on the relevant path.
5. Run `sudo nginx -t` before reload. Verify HTTPS, a static asset and a test authenticated write. Check the WebSocket handshake when applicable.

For a 502, compare the configured upstream against the bind address and inspect the service logs. If verification fails, restore the previous release and proxy configuration, then use the separately rehearsed recovery plan for database changes.
