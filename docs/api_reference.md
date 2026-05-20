# GraftWatch REST API Reference

**Version:** 2.3.1 (wait, might be 2.4.0 now — check with Renata before publishing this)
**Base URL:** `https://api.graftwatch.io/v2`
**Last updated:** 2026-05-09 (mostly — sections on webhook retries are still from January, TODO fix before sending to UCSF)

---

## Authentication

All requests require a bearer token in the `Authorization` header. Tokens are issued per transplant center and scoped to their OPO region.

```
Authorization: Bearer <your_token_here>
```

Token expiry is 24h by default. Extended tokens (72h) are available for procurement coordinators — ask us, we don't expose that endpoint publicly yet because Félix hasn't finished the rotation logic.

**DO NOT** share tokens across centers. We will revoke them and we will know. We have logging. Please.

---

## Organs

### `GET /organs`

Returns a paginated list of currently tracked organs within viability window.

**Query Parameters**

| Param | Type | Required | Description |
|---|---|---|---|
| `organ_type` | string | no | Filter by type: `heart`, `liver`, `kidney`, `lung`, `pancreas` |
| `status` | string | no | `viable`, `marginal`, `expired`, `pending_crossmatch` |
| `opo_id` | string | no | OPO region identifier (UNOS format) |
| `limit` | int | no | Default 20, max 100 |
| `cursor` | string | no | Pagination cursor from previous response |

**Example Request**

```http
GET /organs?organ_type=kidney&status=viable&limit=50
Authorization: Bearer gw_prod_token_here
```

**Example Response**

```json
{
  "data": [
    {
      "organ_id": "org_7x9mKPQ2Rn",
      "type": "kidney",
      "laterality": "left",
      "donor_case_id": "case_3BvTY8",
      "procurement_time": "2026-05-20T04:12:00Z",
      "viability_window_closes": "2026-05-20T28:12:00Z",
      "time_remaining_minutes": 847,
      "status": "viable",
      "blood_type": "A+",
      "opo_region": "CADN",
      "crossmatch_required": true,
      "flags": []
    }
  ],
  "cursor_next": "eyJpZCI6Im9yZ18...",
  "total_in_window": 12
}
```

> Note: `time_remaining_minutes` is calculated server-side at response time. Do not cache this field. I mean it. We had a situation with Regional in March. It was bad.

---

### `GET /organs/{organ_id}`

Returns full viability record for a specific organ.

```http
GET /organs/org_7x9mKPQ2Rn
Authorization: Bearer gw_prod_token_here
```

Additional fields returned in single-organ view:

- `procurement_surgeon` — name + contact (HIPAA note: center-scoped only)
- `cold_ischemia_start` — actual or estimated
- `perfusion_machine` — if on normothermic/hypothermic perfusion, includes device telemetry URI
- `match_run_position` — if active match run exists
- `notes` — coordinator free-text, UTF-8, max 4000 chars

**Possible status values:**

`viable` → `marginal` → `expired` (one-way, no going back, I shouldn't have to say this)

---

### `POST /organs/{organ_id}/flag`

Flag an organ record with a clinical concern. Triggers notifications to assigned coordinators.

**Request Body**

```json
{
  "flag_type": "procurement_delay" | "quality_concern" | "transport_issue" | "crossmatch_failure",
  "notes": "string",
  "severity": "info" | "warning" | "critical"
}
```

Severity `critical` will page the on-call coordinator. Be sure. We got a noise complaint from the Toronto team about this. See ticket #441.

---

## Viability Windows

### `GET /viability/{organ_id}/timeline`

Returns the full viability timeline with confidence intervals. This is the endpoint the dashboard uses. If you're building your own viz please just use this instead of computing it yourself, the ischemia decay model is not simple and Dmitri spent six months on it.

```json
{
  "organ_id": "org_7x9mKPQ2Rn",
  "model_version": "decay_v4.1",
  "procurement_time": "2026-05-20T04:12:00Z",
  "timeline": [
    {
      "t_minutes": 0,
      "viability_score": 1.0,
      "confidence_low": 0.97,
      "confidence_high": 1.0
    },
    {
      "t_minutes": 240,
      "viability_score": 0.83,
      "confidence_low": 0.74,
      "confidence_high": 0.89
    }
  ],
  "hard_cutoff_minutes": 1440,
  "recommended_implant_by": "2026-05-21T01:12:00Z"
}
```

`viability_score` is dimensionless (0–1). Do not display raw scores to clinical staff without context labels. We almost had a UI incident over this, see internal post-mortem from Feb.

---

## Webhooks

Procurement orgs and coordinator dashboards can register webhooks to receive push events. Way better than polling. Please use this instead of hammering `/organs` every 30 seconds. Yemi knows who you are.

### `POST /webhooks`

Register a new webhook endpoint.

```json
{
  "url": "https://your-endpoint.transplantcenter.org/graftwatch",
  "secret": "your_signing_secret_min_32_chars",
  "events": [
    "organ.status_changed",
    "organ.viability_critical",
    "match_run.started",
    "match_run.offer_made",
    "match_run.offer_declined",
    "coordinator.alert"
  ],
  "opo_filter": ["CADN", "NYRT"],
  "organ_types": ["heart", "lung"]
}
```

Returns a `webhook_id` you'll need to manage or delete the subscription.

### Webhook Payload Format

```json
{
  "event": "organ.viability_critical",
  "timestamp": "2026-05-20T06:44:17Z",
  "webhook_id": "wh_4Km9xP",
  "data": { ... }
}
```

Payloads are signed with HMAC-SHA256. Verify using the `X-GraftWatch-Signature` header. Code samples in the `/examples` directory of the SDK repo — currently only Python and Node, Selin said she'd do a Go version "soon" (это было в апреле, жду).

**Retry policy:** We retry up to 5 times on non-2xx, with exponential backoff starting at 30s. After 5 failures the webhook is auto-disabled and you'll get an email. Your endpoint should respond within 10 seconds or we'll treat it as a timeout. If you need more time, respond 200 immediately and process async.

---

## Match Runs

### `GET /match-runs`

Active match runs your center appears in (as potential recipient center).

### `POST /match-runs/{run_id}/respond`

Submit offer accept/decline. **Time-sensitive. Do not queue this call.** 

```json
{
  "decision": "accept" | "decline",
  "responding_coordinator_id": "coord_abc123",
  "notes": "string",
  "backup_center_notified": true
}
```

Declining an offer is permanent for that run. There is no undo. There is no `DELETE /decision`. I've been asked about this four times this month.

---

## Errors

We try to return sensible error codes. Sometimes we don't. Sorry.

| HTTP Code | Meaning |
|---|---|
| 400 | Malformed request, see `error.detail` |
| 401 | Bad/expired token |
| 403 | Token doesn't have permission for that OPO region or organ type |
| 404 | Organ not found or already expired out of system |
| 409 | Conflict — usually means someone else acted first on a match run |
| 422 | Validation error on organ status transition |
| 429 | Rate limited — max 300 req/min per token |
| 500 | Our fault. Please email ops@graftwatch.io with the `request_id` from the response |

```json
{
  "error": {
    "code": "VIABILITY_WINDOW_EXPIRED",
    "detail": "Organ org_7x9mKPQ2Rn viability window closed at 2026-05-20T08:12:00Z",
    "request_id": "req_9GhTkW2mN"
  }
}
```

---

## Rate Limits

300 requests/minute per token. 5000/hour hard cap. Webhooks are exempt from rate limits (obviously).

If you're building a dashboard that polls, please for the love of god just use webhooks. Or at least cache viability windows client-side between polls. The decay is smooth, not instant. You don't need to poll every 5 seconds. 아니면 진심으로 Yemi한테 연락 갈 거예요.

---

## SDK & Client Libraries

- **Python:** `pip install graftwatch-client` — v2.3 supports all endpoints here
- **Node.js:** `npm install @graftwatch/api-client` — v2.2.1, webhook helpers included
- **Go:** not yet, blocked since March 14, JIRA-8827

OpenAPI spec available at `GET /openapi.json`. Postman collection in the repo under `/docs/postman/`. May be slightly out of date on the webhook section, TODO update before NATCO.

---

*Questions: eng@graftwatch.io or ping #api-support in the shared Slack. Don't DM me directly, I have notifications off after 10pm except for critical pages.*