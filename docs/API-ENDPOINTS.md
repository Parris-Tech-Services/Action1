# Action1 API 3.0 — working endpoints

Verified against `https://app.au.action1.com/api/3.0` on 6 December 2026 with the
organisation-scoped API credential for organisation
`d11f37bc-ada3-4680-82eb-fc96c295ec49`.

This file exists because an agent burned a session on 403s: it used the generic
`/endpoints` collection, concluded the credential was unprivileged, and asked for a
new key. The credential was fine. **Endpoint and automation resources are
organisation-scoped; the bare collections do not exist.**

The reference implementation already uses the correct paths — see
[`fedora/action1_client.py`](../fedora/action1_client.py). Read it before writing a
new API call.

## Authentication

```sh
curl -XPOST -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=<client-id>&client_secret=<client-secret>" \
  https://app.au.action1.com/api/3.0/oauth2/token
```

Returns `{"access_token": "...", "expires_in": 3600}`. Send
`Authorization: Bearer <token>`. Token lifetime is one hour; there is no refresh
token — re-authenticate.

Region bases (from `action1_client.py`):

| Region         | Base                                    |
| -------------- | --------------------------------------- |
| Australia      | `https://app.au.action1.com/api/3.0`    |
| Europe         | `https://app.eu.action1.com/api/3.0`    |
| North America  | `https://app.action1.com/api/3.0`       |
| North America 2| `https://app.na-2.action1.com/api/3.0`  |

## Reads that work

`{orgId}` = `d11f37bc-ada3-4680-82eb-fc96c295ec49`.

| Method | Path | Notes |
| ------ | ---- | ----- |
| GET | `/organizations` | 200 |
| GET | `/users` | 200 |
| GET | `/endpoints/managed/{orgId}?fields=*&limit=50` | 200, 19 endpoints |
| GET | `/endpoints/managed/{orgId}/{endpointId}` | 200, full inventory (OS, IP, MAC, agent version) |
| GET | `/endpoints/status/{orgId}` | 200 |
| GET | `/automations/instances/{orgId}?limit=50` | 200, newest first |
| GET | `/automations/instances/{orgId}/{instanceId}` | 200, includes `actions[].params` |
| GET | `/automations/instances/{orgId}/{instanceId}/endpoint-results` | 200, per-endpoint status + failure text |
| GET | `/automations/instances/{orgId}/{instanceId}/endpoint-results/{endpointId}/details` | 200 |
| GET | `/automations/schedules/{orgId}?limit=50` | 200 |
| GET | `/automations/schedules/{orgId}/{scheduleId}` | 200, includes `retry_minutes` |

Instance IDs are slugged, human-readable values, not UUIDs — URL-encode them
(`DeepSeek_coordination__mac_exec_…` contains no reserved chars, but names with
spaces or slashes do).

## Writes that work

### Run a script on one endpoint

`POST /automations/instances/{orgId}` returns 200 and the new instance. Copy the
shape from an existing instance (`actions[].params`) rather than guessing.

```json
{
  "name": "Add Brother printer to JParrisDesktop",
  "retry_minutes": "30",
  "endpoints": [{ "id": "<endpointId>", "type": "Endpoint" }],
  "actions": [{
    "name": "Run Script",
    "template_id": "run_script",
    "params": {
      "display_summary": "short summary",
      "condition_script_text": "",
      "condition_script_file_name": "",
      "condition_script_language": "PowerShell",
      "run_script_params": [],
      "run_script_text": "<script>",
      "run_script_file_name": "",
      "run_script_language": "PowerShell",
      "platform": "Windows",
      "reboot_exit_codes": "",
      "reboot_options": {
        "auto_reboot": "no", "show_message": "no", "message_text": "", "timeout": 240
      }
    }
  }]
}
```

Then poll `GET /automations/instances/{orgId}/{instanceId}` for
`status` / `percent_completed`, and read
`…/endpoint-results` for the agent's own message.

`POST /policies/instances/{orgId}` also exists (400 `"Property name 'name' must be
set"` when the body is empty) but the automations route is the one in use.

### Update a schedule without touching its cadence

`PATCH /automations/schedules/{orgId}/{scheduleId}` with a partial body. Only the
named field changes; `settings`, `endpoints` and `actions` are preserved.

```sh
curl -XPATCH -H "Authorization: Bearer $TOK" -H "Content-Type: application/json" \
  -d '{"retry_minutes":"1440"}' \
  "https://app.au.action1.com/api/3.0/automations/schedules/$ORG/$SCHEDULE_ID"
```

## Paths that return 403 (do not retry, do not reissue credentials)

```
GET  /endpoints
GET  /endpoints/
GET  /endpoints?organizationId={orgId}
GET  /organizations/{orgId}/endpoints
GET  /me/endpoints
GET  /actions
GET  /actions/run_script
GET  /automations
GET  /automations/definitions/{orgId}
GET  /policies
GET  /policies/instances/{orgId}          # GET 403; POST works
GET  /scripts
GET  /services
GET  /templates
GET  /audit
GET  /enterprises
GET  /automations/instances/{orgId}/{instanceId}/details
```

Adding `X-Organization-Id` or an `Accept` header does not change any of these.
A trailing slash on `/endpoints/` 301-redirects to the global region, which then
returns 403 as well. The credential below is `enterprise_admin` with a
`view_endpoints`/`manage_endpoints` scope — a 403 on these paths is a routing
mistake, not a permission problem.

## Diagnostics worth running before changing a schedule

- `retry_minutes` is the window an endpoint has to *pick up and finish* the
  automation. A value of `1` on an hourly schedule means every sleeping or offline
  endpoint is recorded as `Error: "The endpoint has not completed the automation
  within 1 minute(s)"`. Those six failures in `Deploy Updates: All` were exactly
  this, not patch failures. Raising it to `1440` fixed it without forcing restarts.
- `status: "Connected"` on an endpoint is cached. Confirm with
  `last_seen` advancing and, on-LAN, a ping. A frozen `last_seen` plus a queued
  automation stuck at `percent_completed: 0` ("Waiting for the endpoint to run the
  automation") means the agent is not checking in — usually an asleep machine, not
  a credential fault.
- `endpoint-results` is the only place the per-endpoint failure text appears;
  the instance-level `status: "Warning"` is not diagnostic on its own.
