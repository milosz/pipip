# pi-pip!

pi-pip! checks for new versions of the software you use. See what changed on the dashboard or get a notification through ntfy.

![pi-pip! dashboard showing monitored software and current versions](screenshots/pipip-dashboard.png)

## Run it

Run these commands from the repository directory.

```sh
mkdir -p data
docker compose up -d --build
```

Open <http://localhost:8080>. The app reads [config.yaml](config.yaml) and saves version history in `data/pipip.db`. The container runs as UID 1000 and needs write access to `data/`.

To change the host port, run `PIPIP_HTTP_PORT=9090 docker compose up -d`. You can also run the app with `uv run python -m pipip` using Python 3.12 or newer. Set `PIPIP_CONFIG` to use a different config file.

For remote access, put a reverse proxy with HTTPS and authentication in front of the app. Compose binds the port to localhost, and the dashboard has no login of its own. To serve it under a prefix such as `/pipip/`, set `http.root_path` to `/pipip` and forward the full path.

## Choose what to watch

Edit `targets` in [config.yaml](config.yaml). This example watches stable Valkey image tags on Docker Hub.

```yaml
targets:
  - name: valkey-docker
    source: docker
    options:
      image: valkey/valkey
      version_regex: '^[0-9]+\.[0-9]+\.[0-9]+$'
```

You can also watch Zot, GitHub, Codeberg, Git tags, APT repositories, Debian releases, PyPI, and npm. Checks run every six hours by default. Set `interval_seconds` to change the schedule for a target or `group` to organize the dashboard.

Use `enabled: false` to pause a target and keep its history. Removing a target from the config deletes its history at the next startup. Run `docker compose restart pipip` after editing the config.

### Get notifications

Set `NTFY_ENABLED=true`, `NTFY_SERVER`, and `NTFY_TOPIC` when running `docker compose up -d`, or put them in a Compose `.env` file. If your server requires authentication, set `NTFY_TOKEN` or both `NTFY_USER` and `NTFY_PASSWORD`. The app queues notifications and retries failed deliveries. You can inspect the queue with `uv run python -m scripts.notification_queue list`.

## Dashboard and integrations

| Path | What you'll find |
| --- | --- |
| `/` | Current versions and links to each target's history |
| `/recent` | Recent version changes |
| `/comparisons` | Versions side by side, such as a package version and its upstream release |
| `/feed.atom` | Recent version changes in an Atom feed |
| `/comparisons.atom` | Version comparisons in an Atom feed |
| `/badges` | SVG badges you can embed elsewhere |
| `/docs` | Interactive documentation for the read-only API |

For Prometheus, set `metrics.enabled` to `true` to expose `/metrics`. To see container logs, run `docker compose logs -f pipip`.

## Development

```sh
uv run --extra dev ruff check .
uv run --extra dev mypy pipip
uv run --extra dev python -m pytest -q --cov=pipip --cov-report=term-missing --cov-fail-under=80
uv run --extra dev pip-audit -r requirements.lock
```

Development was assisted by AI coding tools.
