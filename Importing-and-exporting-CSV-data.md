You can **export** a record type's data to a CSV file and **import** CSV data
back into it — from the UI for one-off transfers, or via services from an
automation. This is handy for backups, moving a record type between Home
Assistant instances, or analyzing your data in a spreadsheet.

## Relationship to Home Assistant backups

Normal Home Assistant backups already include the Custom Metrics database. The
integration pauses new database operations and closes the database while HA
copies the backup, then validates and reopens it afterwards. The CSV
export/import below remains useful for restoring or moving **individual record
types**.

## From the UI

Each record type's **Configure** menu has **Export data** and **Import data**
actions:

- **Export data** builds a download link for a CSV file of that record type's
  records. Tick **Include internal record ID** for a record-data backup (safe to
  re-import later — rows with an ID that already exists are skipped, not
  duplicated); untick it for a "data only" export (drops the ID, keeps the
  timestamp) suited to viewing/analyzing the data elsewhere, such as a
  spreadsheet.
- **Import data** uploads a CSV file (in the same format) and adds its rows to
  the record type. Rows whose ID already exists are skipped, as are rows with
  no ID whose timestamp and data exactly match an existing record (so
  re-importing a "data only" export doesn't create duplicates); malformed rows
  are reported and skipped without blocking the rest of the file.

## Image fields in CSV

An image cell contains only its stored filename (for example, `abc123.jpg`),
not the image bytes, the original source path, or a `media_source` object.
Import restores that filename reference; it does not copy or upload the image
or check that the file exists. CSV alone is therefore **not a complete backup
or transfer of images**: the corresponding managed image files must also be
available on the destination.

## From automations (services)

The same operations are available as services, so you can automate exports and
imports (e.g. a scheduled backup).

### Export

```yaml
action: custom_metrics.export_records
data:
  record_type: blood_pressure
  path: /config/www/blood_pressure_backup.csv
  include_id: true # default; set false to drop the ID column
```

Omit `path` (and enable **Response data**) to get the CSV text back directly
instead of writing a file.

### Import

```yaml
action: custom_metrics.import_records
data:
  record_type: blood_pressure
  path: /config/www/blood_pressure_backup.csv
```

Provide exactly one of `path` or `content` (raw CSV text). Both services
require `path` to resolve inside your Home Assistant config directory.

## Example — scheduled daily backup

```yaml
triggers:
  - trigger: time
    at: "03:00:00"
actions:
  - action: custom_metrics.export_records
    data:
      record_type: blood_pressure
      path: /config/www/backups/blood_pressure.csv
      include_id: true
```
