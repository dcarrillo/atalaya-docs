# Configuration

Monitor and alert definitions live in `MONITORS_CONFIG`, a YAML string embedded in `wrangler.toml`.
Worker bindings and deployment-wide variables are configured directly in the TOML file.

## Global settings

These apply to all monitors unless a monitor overrides them:

```yaml
settings:
  title: 'Atalaya Uptime Monitor'
  default_retries: 2
  default_retry_delay_ms: 1000
  default_timeout_ms: 5000
  default_failure_threshold: 2
```

| Setting | Default | What it does |
|---|---|---|
| `title` | `Atalaya Uptime Monitor` | Status page title |
| `default_retries` | `2` | Retry attempts on failure |
| `default_retry_delay_ms` | `1000` | Milliseconds between retries |
| `default_timeout_ms` | `5000` | Request timeout in milliseconds |
| `default_failure_threshold` | `2` | Consecutive failures before alerting |

## Per-monitor overrides

Each monitor can override any of the global defaults:

```yaml
- name: 'critical-api'
  type: http
  target: 'https://api.example.com/health'
  timeout_ms: 10000
  retries: 3
  retry_delay_ms: 500
  failure_threshold: 1
  alerts: ['default']
```

## Monitor types

### HTTP

```yaml
- name: 'api-health'
  type: http
  target: 'https://api.example.com/health'
  method: GET
  expected_status: 200
  expected_body_contains: 'OK'          # optional
  headers:
    Authorization: 'Bearer ${API_TOKEN}'
    Accept: 'application/json'
  alerts: ['default']
```

All HTTP checks send `User-Agent: atalaya-uptime`. Monitor-level headers are merged with it;
setting your own `User-Agent` header overrides the default.

### TCP

```yaml
- name: 'database'
  type: tcp
  target: 'db.example.com:5432'
  alerts: ['default']
```

### DNS

```yaml
- name: 'dns-check'
  type: dns
  target: 'example.com'
  record_type: A
  expected_values: ['93.184.216.34']
  alerts: ['default']
```

### SSL certificate

```yaml
- name: 'example-cert'
  type: ssl
  target: 'https://example.com'      # URL or bare hostname (optional :port)
  port: 443                          # optional; defaults to target port, else 443
  warn_days_before_expiry: 14        # optional, default 14
  retries: 0
  failure_threshold: 1
  alerts: ['default']
```

SSL monitors check the TLS certificate served by `target` through the free
[Domainee](https://domainee.dev/free-apis/ssl-certificate-checker) API. A certificate that has
expired, or that expires within `warn_days_before_expiry` days, marks the monitor **down**; a
certificate with more time remaining is **up**. Expiry details are included in the alert
`{{check.error}}` value.

Certificate checks run once per day on a dedicated cron (`15 3 * * *`), independently of the
every-minute HTTP, TCP, and DNS checks. Make sure `wrangler.toml` includes the daily cron:

```toml
[triggers]
crons = ["* * * * *", "0 * * * *", "15 3 * * *"]
```

`region` is not supported for SSL monitors. If the Domainee API itself is unreachable or returns
an error, the check is skipped instead of marking the monitor down, so a temporary provider outage
does not trigger false alerts. The free API allows 30 requests per minute and 500 per day per IP.

## Alerts

Define named alerts in the top-level `alerts` array in `MONITORS_CONFIG`. A monitor's `alerts`
list references those names. A monitor can use both webhooks and email, for example
`alerts: ['slack', 'ops-email']`.

### Webhooks

```yaml
alerts:
  - name: 'slack'
    type: webhook
    url: 'https://hooks.slack.com/services/xxx'
    method: POST
    headers:
      Content-Type: 'application/json'
    body_template: |
      {"text": "{{monitor.name}} is {{status.current}}"}
```

### Email alerts

Email alerts use [Cloudflare Email Sending](https://developers.cloudflare.com/email-service/api/send-emails/workers-api/).
On Workers Free, sending to verified destination addresses is free. Cloudflare's
[rate and burst limits](https://developers.cloudflare.com/email-service/platform/limits/) still apply.

1. In the Cloudflare dashboard, go to **Compute → Email Service → Email Sending** and
   [onboard the domain](https://developers.cloudflare.com/email-service/configuration/domains/)
   you want to send from. Outbound sending does not require an inbound forwarding rule or a move
   from your existing inbound mail provider.
2. In the same Cloudflare account, go to **Compute → Email Service → Email Routing → Destination
   Addresses**. [Add each recipient](https://developers.cloudflare.com/email-service/configuration/destination-addresses/)
   and have them click **Verify email address** in Cloudflare's verification email before using
   the address in Atalaya.
3. In `wrangler.toml`, add the `EMAIL` binding as a top-level block.

    ```toml
    [[send_email]]
    name = "EMAIL"
    ```

4. Add an email entry to the existing `alerts` array inside `MONITORS_CONFIG`, then add its name
   to each monitor that should send it:

    ```yaml
    alerts:
      - name: 'ops-email'
        type: email
        from: 'alerts@example.com'
        to: ['ops@example.com', 'oncall@example.com']
        subject_template: '[Atalaya] {{monitor.name}}: {{event}}'
        body_template: |
          {{monitor.name}} reported {{status.current}} at {{check.timestamp}}.

    monitors:
      - name: 'api-health'
        target: 'https://api.example.com/health'
        alerts: ['ops-email']
    ```

Each email alert requires `from`, a single full address on an onboarded sending domain. Alerts
can use different senders. `to` accepts one address or a non-empty list. Both templates are
required. The rendered subject must be a single line, and the body is sent as plain text. Atalaya
sends separate messages to each recipient on outage and recovery. Delivery is best effort:
Atalaya tries the remaining recipients if one send fails and does not retry failed sends.

For a first deployment, trigger an outage and recovery on a test monitor and check a verified
inbox. If an alert is missing, check the Worker logs for configuration or send errors, then check
the Cloudflare **Email Sending** activity log for the delivery outcome. An accepted send does not
guarantee inbox delivery.

### Template variables

Webhooks use these variables in `body_template`. Email alerts use the same variables in
`subject_template` and `body_template`, with plain-text substitution. To include raw check errors
or monitor targets, make sure they are safe to share with the recipients.

- `{{event}}` — `monitor.down` or `monitor.recovery`
- `{{monitor.name}}`, `{{monitor.type}}`, `{{monitor.target}}`
- `{{status.current}}`, `{{status.previous}}`, `{{status.emoji}}`, `{{status.consecutive_failures}}`,
  `{{status.last_status_change}}`, `{{status.downtime_duration_seconds}}`
- `{{check.error}}`, `{{check.timestamp}}`, `{{check.response_time_ms}}`,
  `{{check.attempts}}`

!!! note "Template vs. secret syntax"
    `{{var}}` is substituted when Atalaya renders an alert template.
    `${VAR}` is substituted from the Worker environment when Atalaya reads the configuration.

## Status page

The status page is an Astro 6 SSR site in the `status-page/` directory. It reads D1 directly,
so it works inside the same Worker with no extra bindings.

Enable it with Wrangler secrets on the Worker:

```bash
# Set credentials for basic auth
wrangler secret put STATUS_USERNAME
wrangler secret put STATUS_PASSWORD

# Or make the page public
wrangler secret put STATUS_PUBLIC
```

Access rules, in order:

1. If `STATUS_PUBLIC` is `"true"`, the page is open.
2. If credentials are set, basic auth is required.
3. Otherwise — 403.

### Custom banner

Replace the title text with an image:

```toml
[vars]
STATUS_BANNER_URL = "https://example.com/banner.png"
STATUS_BANNER_LINK = "https://example.com"   # optional
```

### Incident timeline

Add an optional top-level `incidents` list to show a manual timeline below the status summary:

```yaml
incidents:
  - time: '2026-11-14T10:30:00Z'
    description: 'Elevated latency on the API gateway.'
  - time: '2026-11-13T08:00:00Z'
    description: 'Scheduled database maintenance.'
```

`time` must be ISO 8601 UTC with a trailing `Z`, and `description` must be non-empty. Entries are
sorted newest first and displayed in the viewer's local time zone. See
[Incident Timeline](incident-timeline.md) for validation rules and behavior.
