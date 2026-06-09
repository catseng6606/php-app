# AGENTS.md — php-app

## What's on disk vs README

The README is stale in several places. Trust the filesystem:

| Claim in README | Reality |
|---|---|
| Port `8080` | `compose.yaml` exposes port **8000** |
| `nginx/default.conf` | Does **not** exist |
| `php.ini` | Does **not** exist |
| `docker-compose.yml` | File is `compose.yaml` |
| DB service (`host: db`, port 3306) | No `db` service in `compose.yaml` |
| `src/public/index.php` entrypoint | Entrypoint is `src/index.php` |

## Architecture

| Item | Value |
|---|---|
| Base image | `php:8.2-apache` |
| Web server | Apache (mod_php, no Nginx) |
| Entrypoint | `src/index.php` (currently just `phpinfo()`) |
| Source mount | `./src` → `/var/www/html` (container) |
| Document root | Apache default (`/var/www/html`) |
| No framework / no composer | No `composer.json`, no autoloader |

## Commands

```bash
# start
docker compose up -d

# stop
docker compose down

# rebuild from scratch
docker compose build --no-cache && docker compose up -d

# open shell in container
docker compose exec web bash

# run composer (if added later)
docker compose exec web composer --version
```

## Notes

- No testing framework, no lint config, no CI — this is a blank canvas.
- No `.gitignore` exists. One should be added before committing.
- The container runs as `www-data` (enforced by `Dockerfile`).
- Code changes in `./src` are live-reloaded via the bind mount in `compose.yaml`.
