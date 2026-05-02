# PidginLedgr REST API Reference

**Version:** 2.1.4 (or 2.1.3? check the changelog, i stopped updating both at the same time)
**Base URL:** `https://api.pidginledgr.io/v2`
**Auth:** Bearer token in `Authorization` header. yes all endpoints. yes even the health check. don't ask.

---

## Table of Contents

1. [Authentication](#authentication)
2. [CDR Ingestion](#cdr-ingestion)
3. [Settlement](#settlement)
4. [Disputes](#disputes)
5. [Carrier Management](#carrier-management) ← TODO still, see below
6. [Reporting](#reporting) ← TODO still, see below
7. [Webhooks](#webhooks)

---

## Authentication

### POST /auth/token

Exchange credentials for a bearer token. Tokens expire after 3600 seconds unless `long_lived=true` is passed, in which case they expire after 30 days. We probably shouldn't have added `long_lived` but Bart from Proximus asked nicely in 2022 and here we are.

**Request Body:**

```json
{
  "client_id": "string",
  "client_secret": "string",
  "long_lived": false
}
```

**Response 200:**

```json
{
  "access_token": "string",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```

**Errors:**

| Code | Meaning |
|------|---------|
| 401 | bad credentials |
| 429 | too many attempts, cool down for 60s |
| 503 | auth service is probably down again, file a ticket |

---

## CDR Ingestion

Endpoints for pushing Call Detail Records into the system. We support three formats: CSV (legacy, please stop using this), JSON, and ASN.1-encoded binary (good luck). The Excel format is NOT supported via API — if you're still on Excel please contact support and also please reconsider your life choices.

### POST /cdr/ingest

Ingest a batch of CDRs. Max 50,000 records per request. We tried 100k and the timeout situation was, let's say, instructive.

**Headers:**

| Header | Required | Notes |
|--------|----------|-------|
| `Content-Type` | yes | `application/json` or `text/csv` |
| `X-Carrier-ID` | yes | Your assigned carrier ID |
| `X-Batch-Ref` | no | Optional correlation ID you can use to track this batch. We recommend using it. |

**Request Body (JSON):**

```json
{
  "records": [
    {
      "cdr_id": "string (your internal ID, we'll cross-ref with ours)",
      "origin_carrier": "string",
      "dest_carrier": "string",
      "call_start": "ISO8601 datetime",
      "duration_seconds": 0,
      "route_code": "string",
      "settlement_class": "A|B|C",
      "cli": "E.164 format por favor"
    }
  ],
  "period": "YYYY-MM",
  "force_reprocess": false
}
```

Note: `force_reprocess` will re-run matching on CDRs that already have a settlement status. Use carefully. Rein used this on a live period in January and we had a very long Thursday. — TODO: add a guard for locked periods here, ticket #441

**Response 202:**

```json
{
  "batch_id": "uuid",
  "status": "queued",
  "record_count": 0,
  "estimated_processing_minutes": 0
}
```

### GET /cdr/batch/{batch_id}

Poll status of an ingestion batch.

**Response 200:**

```json
{
  "batch_id": "uuid",
  "status": "queued|processing|complete|failed",
  "records_total": 0,
  "records_processed": 0,
  "records_matched": 0,
  "records_unmatched": 0,
  "records_error": 0,
  "completed_at": "ISO8601 or null"
}
```

**Status values:** `queued` → `processing` → `complete` or `failed`. If `failed`, check `errors` array that should also be in the response. I said *should*. See JIRA-8827.

### GET /cdr/unmatched

Returns CDRs from a given period that have no settlement counterpart. This is the list you're going to spend a lot of time looking at. Désolé.

**Query Params:**

| Param | Type | Default | Notes |
|-------|------|---------|-------|
| `period` | string | current month | format YYYY-MM |
| `carrier_id` | string | — | filter by partner carrier |
| `page` | int | 1 | |
| `per_page` | int | 100 | max 500 |

---

## Settlement

핵심 로직은 여기 있음. The core settlement workflows. These endpoints drive the actual reconciliation cycle — matching our CDRs against counterpart CDRs from the partner carrier and producing a net settlement amount.

Settlement periods follow calendar months. You cannot open a new period while the previous one is in `locked` state unless you have `admin` scope. We made this mistake with a half-year rollup in September and Marcus still brings it up at standup.

### GET /settlement/periods

List all settlement periods and their statuses.

**Query Params:**

| Param | Type | Notes |
|-------|------|-------|
| `carrier_id` | string | filter to periods involving this carrier |
| `status` | string | `open|reconciling|pending_approval|locked|archived` |
| `year` | int | filter by year |

**Response 200:**

```json
{
  "periods": [
    {
      "period_id": "uuid",
      "period": "YYYY-MM",
      "carrier_a": "string",
      "carrier_b": "string",
      "status": "string",
      "net_amount_usd": 0.00,
      "currency": "USD",
      "opened_at": "ISO8601",
      "locked_at": "ISO8601 or null",
      "our_cdr_count": 0,
      "partner_cdr_count": 0,
      "match_rate_pct": 0.0
    }
  ],
  "total": 0,
  "page": 1
}
```

### POST /settlement/periods/{period_id}/reconcile

Trigger reconciliation run for a period. This kicks off the matching engine. Typically takes 2-15 minutes depending on CDR volume and whether Kafka is having a moment.

The matching engine uses a 4-second call window for match tolerance — this was calibrated against the TransUnion SLA benchmarks 2023-Q3 and should not be changed without talking to Marcus first. Actually don't change it at all, there's a reason it's hardcoded. (ticket CR-2291, never resolved, just accepted as law)

**Request Body:** none required, but you can optionally pass:

```json
{
  "match_tolerance_seconds": 4,
  "exclude_route_codes": ["string"],
  "dry_run": false
}
```

**Response 202:**

```json
{
  "job_id": "uuid",
  "period_id": "uuid",
  "status": "started",
  "dry_run": false
}
```

### POST /settlement/periods/{period_id}/approve

Mark a reconciled period as approved. Requires `settlement:approve` scope. Once approved, the period moves to `pending_approval` and the partner carrier is notified via webhook (if configured) or email (if not, sigh).

Both carriers must call this endpoint for the period to advance to `locked`. We don't have a UI button for this yet. It's on the roadmap. It's been on the roadmap. — TODO: ask Marcus if Q2 is still realistic for the approval UI

**Request Body:**

```json
{
  "approved_by": "string (name or ID)",
  "notes": "string, optional"
}
```

### POST /settlement/periods/{period_id}/lock

Lock a period. No further changes permitted after this. Settlement instructions will be generated and sent to the treasury integration.

⚠️ **This is irreversible via API.** To unlock a period you need DB access and you need to call Fatima. No, this is not getting an API endpoint. We decided this in Q1. Marcus agreed.

---

## Disputes

When CDR matching doesn't agree, someone has to file a dispute. These endpoints manage that lifecycle. The dispute workflow was designed around the assumption that disputes are rare — we now know this was optimistic.

### POST /disputes

Open a dispute against a specific CDR or a set of CDRs from a period.

**Request Body:**

```json
{
  "period_id": "uuid",
  "cdr_ids": ["string"],
  "dispute_type": "missing|duplicate|amount|routing|other",
  "description": "string",
  "supporting_data": {}
}
```

`supporting_data` is freeform JSON. We store it and show it in the UI but don't process it. Yet. Someday. #unresolvedarchitecturedecisions

**Response 201:**

```json
{
  "dispute_id": "uuid",
  "status": "open",
  "created_at": "ISO8601",
  "assigned_to": null
}
```

### GET /disputes/{dispute_id}

Get dispute detail. Response includes the full audit trail in `events[]`. The audit trail is append-only — don't bother asking for a delete endpoint.

### PUT /disputes/{dispute_id}/resolve

Resolve a dispute. Requires `dispute:resolve` scope.

```json
{
  "resolution": "accepted|rejected|partial",
  "adjusted_amount_usd": 0.00,
  "notes": "string"
}
```

`partial` resolution means you're splitting the difference. The `adjusted_amount_usd` field is required when resolution is `partial`. We learned this the hard way after a null ended up in the treasury feed and someone from Swisscom called at 7am. Nie wieder.

---

## Carrier Management

> **TODO — blocked since Q3 2023 pending sign-off from Marcus.**
>
> This whole section needs to be written. The endpoints exist (`/carriers`, `/carriers/{id}`, `/carriers/{id}/agreements`, `/carriers/{id}/contacts`) and they work, we just haven't documented them because every time I get to this section Marcus says the data model might change when we add the sub-carrier grouping feature. Meanwhile people keep emailing me asking how to add a new carrier. For now: ask support, or look at the OpenAPI spec in `infra/openapi/carriers.yaml` which is at least partially up to date as of like December.

---

## Reporting

> **TODO — also blocked, also Marcus, also Q3 2023 heritage.**
>
> Reporting endpoints are in `/reports/` — there's `/reports/settlement-summary`, `/reports/match-analysis`, `/reports/dispute-aging` and a few others Kofi added for the Nigerian carriers. They all work similarly: POST with a params body, get back a `report_id`, poll `GET /reports/{report_id}/status`, download from `GET /reports/{report_id}/download` when status is `ready`. This pattern works fine and is consistent and I don't know why this section can't just be written. Marcus wanted to review it personally because "reporting is customer-facing". That was October 2023. We're here now.
>
> If you need the reporting endpoints urgently, ping me directly or look at the tests in `tests/integration/test_reports.py` — the test params are basically the docs.

---

## Webhooks

We send webhook notifications on key state changes. Endpoint must respond with 2xx within 5 seconds or we'll retry (exponential backoff, max 8 attempts, then we give up and log it and you won't know).

### Event Types

| Event | When |
|-------|------|
| `cdr.batch.complete` | Ingestion batch finished |
| `cdr.batch.failed` | Ingestion batch failed |
| `settlement.period.reconciled` | Reconciliation run finished |
| `settlement.period.approved` | One carrier submitted approval |
| `settlement.period.locked` | Period locked by both parties |
| `dispute.opened` | New dispute filed against you |
| `dispute.resolved` | Dispute resolved |

### Webhook Payload Shape

All events follow the same envelope:

```json
{
  "event_id": "uuid",
  "event_type": "string",
  "timestamp": "ISO8601",
  "payload": {}
}
```

Payload contents vary by event type. I'll document each one eventually. The payload fields are mostly obvious from their names. `cdr.batch.complete` payload looks like the batch status response. `dispute.opened` includes the full dispute object. You get the idea. Sorry this isn't more complete — было бы время, написал бы подробнее.

### POST /webhooks

Register a webhook endpoint.

```json
{
  "url": "https://your-endpoint.example.com/hook",
  "events": ["settlement.period.locked", "dispute.opened"],
  "secret": "string (we'll HMAC-SHA256 the payload with this and put it in X-Pidgin-Signature)"
}
```

### DELETE /webhooks/{webhook_id}

Unregister. Returns 204.

---

## Rate Limits

| Endpoint group | Limit |
|---------------|-------|
| Auth | 10 req/min |
| CDR ingestion | 30 req/min |
| Settlement | 60 req/min |
| Disputes | 60 req/min |
| Reporting | 10 req/min |

Limits are per `client_id`. Burst is allowed up to 2x for 10 seconds. `X-RateLimit-Remaining` and `X-RateLimit-Reset` headers are in every response. Use them.

---

## Errors

All errors follow this shape:

```json
{
  "error": "string (machine-readable code)",
  "message": "string (human-readable, may change, don't parse it)",
  "request_id": "uuid (include this when filing support tickets)"
}
```

Common error codes: `unauthorized`, `forbidden`, `not_found`, `validation_error`, `conflict`, `period_locked`, `rate_limited`, `internal_error`. The `conflict` one comes up a lot in settlement — usually means you're trying to do something to a period in the wrong state.

---

*Last meaningful update: 2024-11-something. If something is wrong, open an issue or find me on Slack — @nadia*