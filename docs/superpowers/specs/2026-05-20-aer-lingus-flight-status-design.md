# Aer Lingus flight-status workflow — design

**Status:** Approved 2026-05-20
**Author:** bazingapirate@proton.me

## Purpose

A single n8n workflow that, when triggered, looks up the current status of an Aer Lingus flight (by flight number + date), has Google Gemini format the response into a friendly message, and posts it to a Discord channel via webhook.

The workflow is **manually triggered** — by clicking "Execute Workflow" in the n8n UI, or by POSTing to a webhook URL. There is no schedule/cron. There is no state tracking; every trigger sends a message.

## Repo layout

```
endsys-n8n-workflows/
├── README.md                                # import + credential setup instructions
├── workflows/
│   └── aer-lingus-flight-status.json        # importable n8n workflow
└── docs/
    └── superpowers/
        └── specs/
            └── 2026-05-20-aer-lingus-flight-status-design.md
```

The `.json` is the n8n export format. It contains node definitions and references credentials by name. **It contains no secrets** — credentials live in the n8n instance's credential vault. The repo is therefore safe to push to a public GitHub repo.

## External services

| Service | Why | Tier |
| --- | --- | --- |
| **AeroDataBox** (via RapidAPI) | Flight status by IATA number + date. Aer Lingus has no public API; AeroDataBox explicitly permits automation traffic. | Free Basic (~500 req/month) |
| **Google Gemini API** | Formats the structured flight JSON into a readable Discord message. Model: `gemini-2.5-flash`. | Free tier sufficient |
| **Discord webhook** | Posts the message into a chosen channel. No bot, no permissions, one-way only. | Free |

## Trigger contract

**Method:** `POST`
**Path:** `/webhook/aer-lingus-flight` (n8n assigns the full URL)
**Auth:** Header Auth — request must include `X-Auth-Token: <secret>` matching the n8n Header Auth credential.

**Request body:**
```json
{
  "flight": "EI154",
  "date": "2026-05-21"
}
```

- `flight` — IATA flight number (string, regex `^EI[0-9]{1,4}$`)
- `date` — ISO date (string, `YYYY-MM-DD`), interpreted as the scheduled departure date in the flight's local timezone

The workflow also supports the n8n UI "Execute Workflow" button using pinned test data with the same shape.

## Node-by-node behavior

```
[Webhook Trigger]
        │
        ▼
[Validate Input]  ── Code node
        │  on validation failure → Error Branch
        ▼
[AeroDataBox: GET flight status]
        │  on HTTP 4xx/5xx → Error Branch
        ▼
[IF: response array non-empty?]
        │ no → Error Branch ("Flight {flight} on {date} not found")
        │ yes
        ▼
[Google Gemini: format message]
        │  on error → Error Branch
        ▼
[Discord Webhook: post message]
        │
        ▼
[Respond to Webhook 200]

────────────────────────────────────────────────────────────
[Error Trigger]  ── catches any failure above
        │
        ▼
[Discord Webhook: post "⚠️ Flight check failed: <reason>"]
```

### 1. Webhook Trigger
- HTTP Method: POST
- Path: `aer-lingus-flight`
- Authentication: Header Auth (credential `Webhook Auth`)
- Response Mode: "Last Node" (returns whatever the final node outputs)

### 2. Validate Input (Code node, JavaScript)
- Confirm `body.flight` matches `/^EI\d{1,4}$/i` (uppercase if lowercase received)
- Confirm `body.date` matches `/^\d{4}-\d{2}-\d{2}$/`
- On failure: throw an error with a descriptive message — n8n's Error Trigger catches it
- On success: pass `{ flight, date }` through

### 3. AeroDataBox HTTP Request
- Method: GET
- URL: `https://aerodatabox.p.rapidapi.com/flights/number/{{ $json.flight }}/{{ $json.date }}`
- Query: `withAircraftImage=false&withLocation=false`
- Headers:
  - `X-RapidAPI-Key`: from credential `RapidAPI - AeroDataBox`
  - `X-RapidAPI-Host`: `aerodatabox.p.rapidapi.com`
- Response Format: JSON
- Continue On Fail: false (failures bubble to Error Trigger)

### 4. IF: flight-found check + Set first element
- IF condition: `{{ $json.length > 0 }}` (AeroDataBox returns an array, often one element)
- False branch: throw "Flight {flight} on {date} not found"
- True branch: feeds a **Set** node that assigns `flight = {{ $json[0] }}` so downstream nodes get the single flight object as `$json.flight`

### 5. Google Gemini node
- Operation: Message a Model
- Model: `gemini-2.5-flash`
- Credential: `Google Gemini`
- Prompt:
  ```
  You are formatting a flight-status update for a Discord channel.
  Write a concise message (under 500 chars) using Discord markdown.
  Include in this order:
    1. ✈️ Flight number, airline (Aer Lingus), and route (origin → destination IATA + city names)
    2. Current status (e.g., On Time, Delayed, Boarding, Departed, Landed, Cancelled) in **bold**
    3. Scheduled vs actual (or estimated) departure time, in the departure airport's local timezone
    4. Scheduled vs actual (or estimated) arrival time, in the arrival airport's local timezone
    5. Terminal and gate if available
  Do NOT add commentary, disclaimers, or speculation.
  Flight data JSON:
  {{ $json.flight | jsonStringify }}
  ```
- Output passed forward as `{{ $json.text }}` (or whichever field the Gemini node uses).

### 6. Discord Webhook (HTTP Request node)
- Method: POST
- URL: from credential `Discord Flight Channel` (stored as full webhook URL)
- Body (JSON):
  ```json
  { "content": "{{ $json.text }}" }
  ```
- Headers: `Content-Type: application/json`

### 7. Respond to Webhook
- Status: 200
- Body: `{ "ok": true, "message_sent": true }`
- Only on the success path; the error branch does not respond (n8n returns 500 automatically)

### 8. Error Trigger + Error Discord Post
- Separate sub-workflow path rooted at an **Error Trigger** node
- Posts to the same Discord credential with:
  ```
  ⚠️ Flight check failed at {{ $execution.startedAt }}
  Step: {{ $json.execution.lastNodeExecuted }}
  Reason: {{ $json.execution.error.message }}
  ```
- Reuses the `Discord Flight Channel` credential

## Credentials (configured in n8n, referenced by name)

| Credential name (in n8n) | Type | Holds |
| --- | --- | --- |
| `Webhook Auth` | Header Auth | `X-Auth-Token: <user-chosen secret>` |
| `RapidAPI - AeroDataBox` | Header Auth | `X-RapidAPI-Key: <RapidAPI key>` |
| `Google Gemini` | Google Gemini (PaLM) API | Gemini API key from aistudio.google.com |
| `Discord Flight Channel` | HTTP Request (Generic) | Discord channel webhook URL |

Credential names in the exported workflow JSON must match the names the user creates in n8n exactly.

## README.md contents

The repo's `README.md` will cover:
1. What the workflow does (one paragraph)
2. Prerequisites (n8n instance, accounts at RapidAPI, Google AI Studio, Discord channel admin)
3. Step-by-step credential creation in n8n (with the four names above)
4. Import instructions (Workflows → Import from File)
5. How to trigger:
   - From n8n UI (Execute Workflow)
   - From curl with example payload and `X-Auth-Token` header
6. Example successful Discord output
7. Troubleshooting: where to find n8n execution logs; common AeroDataBox quota / 404 issues

## Non-goals (explicitly out of scope for v1)

- Scheduled/cron polling — manual or webhook-triggered only
- Multi-flight batching in one trigger — one flight per call
- State tracking / "only notify on change" — every trigger always posts
- Two-way Discord interaction (slash commands, bot replies)
- Persisting flight history to a database
- Notifications channels other than Discord (email, SMS, etc.)
- Airlines other than Aer Lingus (the validator regex enforces `EI` prefix)

## Open questions

None at design approval time.

## Success criteria

1. User imports `aer-lingus-flight-status.json` into a fresh n8n instance, creates the four credentials by name, activates the workflow.
2. POSTing a valid payload with the right `X-Auth-Token` results in a Discord message in the chosen channel within ~10 seconds.
3. POSTing with a missing token returns 401/403 from n8n.
4. POSTing a flight that doesn't exist results in a "Flight not found" message in Discord (not a silent failure).
5. The repo can be pushed to a public GitHub repository without leaking any credentials.
