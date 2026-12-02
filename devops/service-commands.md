# systemd and Docker Compose quick reference

**Type:** Cheat sheet

| Task | Command |
| --- | --- |
| Inspect a unit | `systemctl status example-app.service --no-pager` |
| Read recent unit logs | `journalctl -u example-app.service -n 100 --no-pager` |
| Validate Nginx | `sudo nginx -t` |
| Validate Compose configuration | `docker compose config --quiet` |
| Inspect containers | `docker compose ps --all` |
| Read recent container logs | `docker compose logs --tail 100 web` |

Replace example service names. Run Compose from the intended project directory or select its configuration with `-f`. Check status and logs before restarting.

## Inspect Gunicorn request and error logs

When Gunicorn runs under systemd, send its access and error logs to the journal by adding `--access-logfile - --error-logfile -` to the existing Gunicorn command. Keep the current bind and application arguments. Check the effective unit settings with `systemctl cat example-app.service`, then make a test request in staging and verify it appears in `journalctl -u example-app.service -n 100 --no-pager`. Access logs can contain request paths and client data. Review what is captured before enabling detailed logging.
