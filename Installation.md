**Fresh setup required:** Custom Records replaces Custom Metrics Recorder.
Existing records, configuration, and old action/card names are not migrated.
Back up anything you want to keep before removing the old integration:
removing it from **Settings → Devices & Services** deletes its stored records
and image files.

## HACS (recommended)

1. In HACS, add this repository as a custom repository (category:
   **Integration**): `https://github.com/maxwroc/custom_records`.
2. Install **Custom Records** and restart Home Assistant.

## Manual

Copy `custom_components/custom_records` into your Home Assistant
`config/custom_components/` directory and restart Home Assistant.

## Adding the integration

Settings → Devices & Services → **Add Integration** → search for
"Custom Records" → confirm.

That's it — no YAML required at any point, and only **one instance** is needed
(it manages all of your record types).

Next: [create your first record type](Creating-a-record-type).

## Uninstalling

Remove the integration from **Settings → Devices & Services** (not just by
deleting files via HACS) so its stored records and image files are cleaned up
from disk. A plain reload/restart never deletes your data — only an explicit
removal does.
