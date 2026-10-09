Once you've [created a record type](Creating-a-record-type), you can add
records to it in three ways: from the dashboard card, by hand from Developer
Tools, or [from an automation](#from-automations).

Records are added by calling the `custom_records.add_record` action, which
takes `record_type`, a `fields` map, and an optional `timestamp` (defaults to
now — set it to log a reading as of when it actually happened). Field keys in
`fields` are the record type's field keys. The same validation applies however
you add a record: required fields must be present and values must match their
field type.

## From the dashboard card

Add the [dashboard card](Dashboard-card) for a record type. Its **Add record**
button opens a popup form. Required fields are marked with `*`, configured
defaults are pre-filled, and Enter submits the form.

For an image field, upload a file from your browser (the default) or switch to
entering a file path on the Home Assistant server. You do not need to copy a
browser-uploaded image into `/config` yourself.

## Manually, via Developer Tools

Developer Tools → Actions → call `custom_records.add_record`:

```yaml
action: custom_records.add_record
data:
  record_type: blood_pressure
  fields:
    systolic: 120
    diastolic: 80
    pulse: 65
```

Enable **Response data** to see the stored record (its generated `id` and
`timestamp` plus your fields).

## From automations

Any automation can log a record by calling the same `custom_records.add_record`
action.

### Example — log a weigh-in on sensor change

A smart-scale sensor changes state → log a weigh-in (useful if the scale is
shared, so a `name` field records who stepped on it):

```yaml
triggers:
  - trigger: state
    entity_id: sensor.smart_scale_weight
actions:
  - action: custom_records.add_record
    data:
      record_type: weight
      fields:
        name: Alex
        weight_kg: "{{ trigger.to_state.state }}"
```

### Example — doorbell snapshot into an `image` field

A doorbell button press saves a snapshot, then logs it against an `image`
field. The field's value is a **filesystem path** to an already-saved image —
this integration copies it into its own managed storage; it does not decode or
validate the image contents.

The path must resolve to somewhere inside your Home Assistant config directory
(e.g. under `/config`) — paths outside of it are rejected:

```yaml
triggers:
  - trigger: state
    entity_id: binary_sensor.doorbell_button
    to: "on"
actions:
  - action: camera.snapshot
    target:
      entity_id: camera.doorbell
    data:
      filename: /config/www/doorbell_snapshot.jpg
  - action: custom_records.add_record
    data:
      record_type: doorbell_visits
      fields:
        photo: /config/www/doorbell_snapshot.jpg
        people_count: 1
```

The `add_record` service is also exposed over the WebSocket API as
`custom_records/add_record` — see the
[WebSocket API reference](WebSocket-API-reference).

## Editing a record

Use the card's per-row actions menu (⋮ → Edit) to change fields or the
timestamp. Existing images stay unless you replace or clear them; required
images cannot be cleared without a replacement.

For your own frontend, use
[`custom_records/update_record`](WebSocket-API-reference#custom_recordsupdate_record).
Send the full field map, not just the changes, and explicitly include images
you want to keep — see [Updating images](WebSocket-API-reference#updating-images).
There is no `custom_records.update_record` action for automations.

## Deleting a record

Delete individual records from the card's per-row actions menu (⋮ → Delete,
behind a confirmation), or programmatically via the
[`custom_records/delete_record`](WebSocket-API-reference) WebSocket command.
