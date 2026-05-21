# endsys-n8n-workflows

A collection of n8n workflows managed in source control.

## Workflows

| File | Purpose |
| --- | --- |
| [`workflows/aer-lingus-flight-status.json`](workflows/aer-lingus-flight-status.json) | On manual or webhook trigger, fetches Aer Lingus flight status from AeroDataBox, has Google Gemini format the result, and posts to a Discord channel. |

## Importing a workflow into n8n

1. In n8n: **Workflows → Add workflow → Import from File** and select the `.json`.
2. Create the credentials it needs (see per-workflow section below). Credential **names must match exactly** — n8n binds them by name on import.
3. Activate the workflow.

## `aer-lingus-flight-status`

### Prerequisites

- An n8n instance you can reach (self-hosted or cloud).
- A [RapidAPI](https://rapidapi.com/) account subscribed to **AeroDataBox** (free Basic tier is enough — ~500 requests/month).
- A Google AI Studio API key from <https://aistudio.google.com/app/apikey>.
- A Discord channel where you have permission to create webhooks.

### Credentials to create in n8n

Create these with the **exact names** below (Settings → Credentials → New):

| Name | Type | Value |
| --- | --- | --- |
| `Webhook Auth` | Header Auth | Name: `X-Auth-Token`, Value: a long random string of your choosing |
| `RapidAPI - AeroDataBox` | Header Auth | Name: `X-RapidAPI-Key`, Value: your RapidAPI key |
| `Google Gemini` | Header Auth | Name: `x-goog-api-key`, Value: your Gemini API key |

The Discord webhook URL is not stored as an n8n credential — instead, paste it directly into the **`url`** field of both Discord HTTP Request nodes (`Discord: Post Message` and `Discord: Post Error`) in the workflow editor after import. Discord webhook URLs are themselves the secret, and the workflow JSON ships with a clearly-marked placeholder (`https://discord.com/api/webhooks/REPLACE_WITH_YOUR_WEBHOOK_ID/REPLACE_WITH_YOUR_WEBHOOK_TOKEN`) that n8n will reject until you replace it.

### Triggering the workflow

**From the n8n UI:** open the workflow and click **Execute Workflow**. Pinned test data on the Webhook node provides the input.

**Via webhook:**

```bash
curl -X POST https://<your-n8n-host>/webhook/aer-lingus-flight \
  -H "Content-Type: application/json" \
  -H "X-Auth-Token: <your secret from the Webhook Auth credential>" \
  -d '{"flight":"EI154","date":"2026-05-21"}'
```

Expected response: HTTP 200 with `{"ok":true,"message_sent":true}` and a Discord message in the chosen channel within ~10 seconds.

### Troubleshooting

- **401/403 from the webhook** — the `X-Auth-Token` header is missing or doesn't match the `Webhook Auth` credential.
- **No Discord message and no error** — check **Executions** in n8n; the most recent run shows which node failed.
- **"Flight not found" message in Discord** — AeroDataBox returns an empty array when the flight/date combo is unknown. Double-check the flight number (`EI` + digits) and date (`YYYY-MM-DD`, departure-airport local date).
- **AeroDataBox 429** — you hit the RapidAPI Basic-tier quota. Wait or upgrade.

## Repository conventions

- Workflow JSONs in `workflows/` are exported from n8n; they reference credentials by **name only** and contain no secrets.
- Design documents live in `docs/superpowers/specs/`.
- Implementation plans live in `docs/superpowers/plans/`.
