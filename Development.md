# Developing this integration

This custom component was scaffolded from the
[integration_blueprint template](https://github.com/ludeeus/integration_blueprint)
and ships with a VS Code dev container that runs a standalone Home Assistant
instance pre-configured with the integration.

## Repository layout

```
custom_components/custom_metrics/   # the integration
  __init__.py            # setup / entry lifecycle
  config_flow.py         # UI config + options flow (record types, fields)
  models.py, schema.py   # record type / field models + validation
  store.py               # SQLite-backed storage
  services.py, services.yaml   # add_record / export_records / import_records
  websocket_api.py       # WebSocket commands (see WebSocket API reference)
  backup.py              # HA backup pause/close/reopen hooks
  csv_transfer.py        # CSV export/import
  media_source.py, media_store.py, media_view.py  # image field handling
  frontend.py            # serves + registers the bundled card
  www/custom-metrics-card.js   # the Lovelace card (plain JS, no build)
config/                  # HA config used by the dev instance
tests/                   # pytest suite
scripts/                 # setup / develop / lint helpers
```

## Dev container

Open the repo in VS Code and reopen in the container. `scripts/setup` runs
automatically (`postCreateCommand`) and Home Assistant is forwarded on port
**8123**. The container uses Python 3.14.

## Scripts

- **`scripts/setup`** — install dependencies (`requirements_common.txt` then
  `requirements_dev.txt`).
- **`scripts/develop`** — create the `config/` dir if needed and start Home
  Assistant in debug mode with this integration on the `PYTHONPATH`.
- **`scripts/lint`** — `ruff format .` then `ruff check . --fix`.

## Running Home Assistant locally

```bash
scripts/setup     # first time only
scripts/develop
```

Then open http://localhost:8123 and add the integration
(Settings → Devices & Services → Add Integration → "Custom Metrics Recorder").

## Tests

The suite uses `pytest` with `pytest-homeassistant-custom-component`
(`asyncio_mode = auto`, `testpaths = ["tests"]`):

```bash
pytest                       # whole suite
pytest tests/test_store.py   # a single module
```

## Linting

`ruff` handles both formatting and linting:

```bash
scripts/lint
# or directly:
ruff format .
ruff check . --fix
```

## Contributing

See [`CONTRIBUTING.md`](https://github.com/maxwroc/custom_metrics/blob/main/CONTRIBUTING.md).
In short: fork, branch from `main`, update docs for any user-facing change, make
sure `scripts/lint` passes, test your change, and open a pull request.
