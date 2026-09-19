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
  media_source.py         # media-source browsing and resolution
  media_store.py          # image storage, uploads + authenticated media HTTP view
  record_view.py          # public record serialization, incl. media_source URIs
  export_view.py          # CSV download HTTP view
  frontend.py            # serves + registers the bundled card
  www/custom-metrics-card.js   # the Lovelace card (plain JS, no build)
config/                  # HA config used by the dev instance
tests/                   # pytest suite
scripts/                 # setup / develop / lint helpers
```

## Dev container

The repo ships a VS Code dev container (`.devcontainer.json`) that gives you a
standalone Home Assistant instance with this integration already wired up. To
load the repo into it:

1. Install [Visual Studio Code](https://code.visualstudio.com/), the
   [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers),
   and a container runtime (Docker Desktop, or a compatible engine).
2. In VS Code open the Command Palette (<kbd>F1</kbd>) and run
   **Dev Containers: Clone Repository in Named Container Volume…** — this is the
   recommended way to load the project (it clones into an isolated volume,
   which is faster and avoids bind-mount/permission issues). Point it at your
   fork/clone of `https://github.com/maxwroc/custom_metrics`.
   - Already have the repo checked out locally? Open the folder in VS Code and
     choose **Dev Containers: Reopen in Container** instead.
3. Wait for the container to build. On first creation VS Code runs
   `scripts/setup` automatically (`postCreateCommand`) to install the Python
   dependencies. The container uses Python 3.14.
4. Run `scripts/develop` (see below) to start Home Assistant. Port **8123** is
   forwarded, so open http://localhost:8123 and add the integration
   (Settings → Devices & Services → Add Integration → "Custom Metrics
   Recorder").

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

For changes **only** to the bundled card under `www/`, do not run pytest or
ruff: neither checks the JavaScript. There is no JS build step, test suite, or
linter in this repo. Check editor diagnostics and exercise the affected card
behavior in Home Assistant instead. If Python files also change, run the
relevant Python checks.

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
In short: fork, branch from `main`, update docs for any user-facing change,
follow the validation guidance above, and open a pull request.
