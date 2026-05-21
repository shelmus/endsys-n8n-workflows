# Manual verification — aer-lingus-flight-status

Run this once after first import, then again any time the workflow JSON is updated.

## 1. Import

1. n8n → Workflows → Import from File → `workflows/aer-lingus-flight-status.json`
2. Confirm 11 nodes appear on the canvas, in two disconnected groups:
   - Main chain: Webhook → Validate Input → AeroDataBox → Flight Found? → (Extract First Flight | Throw Not Found) → Gemini → Discord: Post Message → Respond OK
   - Error sub-flow: On Error → Discord: Post Error

## 2. Bind credentials

Open each node n8n flags with a red triangle and select the credential from the dropdown:
- **Webhook** → `Webhook Auth`
- **AeroDataBox: Flight Status** → `RapidAPI - AeroDataBox`
- **Gemini: Format Message** → `Google Gemini`

Then paste your Discord channel webhook URL into both:
- **Discord: Post Message** → `url` field
- **Discord: Post Error** → `url` field

## 3. Save and activate

Click Save, then toggle the workflow to Active.

## 4. Happy-path test

Run from a terminal:

```bash
curl -X POST https://<your-n8n-host>/webhook/aer-lingus-flight \
  -H "Content-Type: application/json" \
  -H "X-Auth-Token: <your secret>" \
  -d '{"flight":"EI154","date":"<a real upcoming EI flight date>"}'
```

**Pass criteria:**
- HTTP 200 response with body `{"ok":true,"message_sent":true}`
- Discord channel receives a formatted flight-status message within ~10 seconds

## 5. Auth failure test

Same curl but omit `X-Auth-Token`. Pass: HTTP 401 or 403 from n8n; nothing posted to Discord.

## 6. Validation failure test

```bash
curl -X POST https://<your-n8n-host>/webhook/aer-lingus-flight \
  -H "Content-Type: application/json" \
  -H "X-Auth-Token: <your secret>" \
  -d '{"flight":"BA999","date":"2026-05-21"}'
```

Pass: Discord channel receives a "⚠️ Flight check failed" message naming the validation step; n8n executions log shows the workflow errored on `Validate Input`.

## 7. Flight-not-found test

```bash
curl -X POST https://<your-n8n-host>/webhook/aer-lingus-flight \
  -H "Content-Type: application/json" \
  -H "X-Auth-Token: <your secret>" \
  -d '{"flight":"EI9999","date":"2026-05-21"}'
```

Pass: Discord channel receives a "⚠️ Flight check failed: Flight EI9999 on 2026-05-21 not found in AeroDataBox." message.

If all four tests pass, the workflow is verified.
