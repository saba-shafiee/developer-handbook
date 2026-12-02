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
