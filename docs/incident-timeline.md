# Incident Timeline

Atalaya can show a manually maintained incident timeline on the status page. Use it to note past
outages, maintenance, or other events that are not represented by a monitor's current up/down
state.

The timeline is informational only. It does not affect health checks, uptime percentages, or
alerts.

## Syntax

`incidents` is a top-level key in `MONITORS_CONFIG`, next to `settings`, `alerts`, and `monitors`:

```yaml
incidents:
  - time: '2026-11-14T10:30:00Z'
    description: 'Elevated latency on the API gateway.'
  - time: '2026-11-13T08:00:00Z'
    description: 'Scheduled database maintenance.'
```

| Field | Required | Description |
|---|---|---|
| `time` | Yes | ISO 8601 UTC timestamp with a trailing `Z` |
| `description` | Yes | Non-empty text shown in the timeline |

Entries are sorted newest first when the configuration is parsed, so their order in YAML does not
matter. Timestamps are specified in UTC but displayed in the viewer's local time zone.

## Behavior

- The timeline is optional. If `incidents` is omitted or empty, nothing is rendered.
- Entries with a missing or empty `time`/`description`, a timestamp without `Z`, or an
  unparseable timestamp are ignored and logged as an `invalid_incident` event.
- The timeline appears below the "Updated" line at the top of the status page.
- Entries are static configuration. Atalaya does not create, update, or remove incidents
  automatically — edit the config and redeploy to change the timeline.
