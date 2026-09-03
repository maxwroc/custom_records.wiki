# Creating records from automations

Any automation can log a record by calling the `custom_metrics.add_record`
action. It takes `record_type`, a `fields` map, and an optional `timestamp`
(defaults to now).

## Example — log a weigh-in on sensor change

A smart-scale sensor changes state → log a weigh-in (useful if the scale is
shared, so a `name` field records who stepped on it):

```yaml
triggers:
  - trigger: state
    entity_id: sensor.smart_scale_weight
actions:
  - action: custom_metrics.add_record
    data:
      record_type: weight
      fields:
        name: Alex
        weight_kg: "{{ trigger.to_state.state }}"
```

## Example — doorbell snapshot into an `image` field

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
  - action: custom_metrics.add_record
    data:
      record_type: doorbell_visits
      fields:
        photo: /config/www/doorbell_snapshot.jpg
        people_count: 1
```

## Notes

- Field keys in `fields` are the record type's field keys (see
  [Creating a record type](Creating-a-Record-Type)).
- The same validation applies as when adding a record by hand — required
  fields must be present and values must match their field type.
- The service is also exposed over the WebSocket API as
  `custom_metrics/add_record` — see the
  [WebSocket API reference](WebSocket-API-Reference).
