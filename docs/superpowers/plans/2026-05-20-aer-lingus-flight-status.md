# Aer Lingus Flight Status Workflow — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Produce a single, importable n8n workflow file (`workflows/aer-lingus-flight-status.json`) that, when triggered manually or via webhook, looks up Aer Lingus flight status from AeroDataBox, has Google Gemini format the result, and posts it to a Discord channel.

**Architecture:** Pure configuration — one n8n workflow JSON built incrementally, plus a README explaining setup. No application code. All external calls (AeroDataBox, Gemini, Discord) go through n8n's built-in **HTTP Request** node so the workflow doesn't depend on optional/community n8n nodes that may not be present on every n8n instance. A separate Error Trigger sub-flow catches any failure and posts to the same Discord channel.

**Tech Stack:** n8n workflow JSON (v1 execution order); `jq` for local JSON validation; git for source control. No language runtime, no test framework.

**Spec reference:** `docs/superpowers/specs/2026-05-20-aer-lingus-flight-status-design.md`

---

## File Structure

```
endsys-n8n-workflows/
├── .gitignore
├── README.md
├── workflows/
│   └── aer-lingus-flight-status.json
└── docs/
    └── superpowers/
        ├── specs/
        │   └── 2026-05-20-aer-lingus-flight-status-design.md   (already exists)
        └── plans/
            └── 2026-05-20-aer-lingus-flight-status.md          (this file)
```

**Responsibilities:**
- `workflows/aer-lingus-flight-status.json` — the importable artefact; node graph + connections only, no secrets
- `README.md` — operator-facing setup instructions (credentials, import, trigger examples)
- `.gitignore` — keep editor/OS junk and any accidental secret files out of git

---

## Decisions locked in from the spec

- **Single repo, single workflow** — one JSON file, not a multi-workflow project.
- **Gemini called via HTTP Request node**, not the community Gemini node. The REST endpoint is stable across n8n versions; the community node identifier is not. Spec is unchanged in intent.
- **Discord called via HTTP Request node** (POST to channel webhook URL). Same reason.
- **AeroDataBox called via HTTP Request node** (only option — there is no dedicated n8n AeroDataBox node).
- **Credentials referenced by name only.** The JSON contains no key material; n8n re-binds credentials on import by matching names the operator creates manually.
- **Node IDs are deterministic placeholders** in the JSON (n8n preserves them on import).
- **No automated end-to-end test.** The verification gate is a manual import + execute in n8n — documented in the final task.

---

## Task 1: Initialize repository, gitignore, and initial commit

**Files:**
- Create: `/home/coder/endsys-n8n-workflows/.gitignore`

**Steps:**

- [ ] **Step 1: Initialize git repo**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git init -b main
  ```

  Expected: `Initialized empty Git repository in /home/coder/endsys-n8n-workflows/.git/`.

- [ ] **Step 2: Write `.gitignore`**

  Create `/home/coder/endsys-n8n-workflows/.gitignore` with:

  ```gitignore
  # Editors / OS
  .vscode/
  .idea/
  .DS_Store
  *.swp
  *~

  # Secrets (defensive — workflow JSON should never contain these,
  # but block any accidental local env/credentials file)
  .env
  .env.*
  *credentials*.json
  !workflows/*credentials*.json.example
  secrets/

  # n8n local dev artefacts (in case the user runs n8n locally in this dir)
  .n8n/
  ```

- [ ] **Step 3: Verify git sees only the spec and the new files**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git status --short
  ```

  Expected output (order may vary):
  ```
  ?? .gitignore
  ?? docs/
  ```

- [ ] **Step 4: Stage and commit**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git add .gitignore docs/ && git commit -m "chore: initialize repo with design spec and gitignore"
  ```

  Expected: one commit created, two files tracked.

---

## Task 2: Write README.md

**Files:**
- Create: `/home/coder/endsys-n8n-workflows/README.md`

**Steps:**

- [ ] **Step 1: Write README.md**

  Exact content:

  ````markdown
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
  | `Discord Flight Channel` | HTTP Header Auth | Name: `Authorization`, Value: `` (leave blank; Discord webhooks need no auth — this credential is used only so the URL stays out of the JSON; paste the full webhook URL into the credential's notes and into the node's URL field after import) |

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
  ````

- [ ] **Step 2: Verify the file is well-formed Markdown**

  ```bash
  cd /home/coder/endsys-n8n-workflows && wc -l README.md
  ```

  Expected: ~55+ lines (not zero, not truncated).

- [ ] **Step 3: Commit**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git add README.md && git commit -m "docs: add README with import and credential setup instructions"
  ```

---

## Task 3: Create workflow JSON skeleton

**Files:**
- Create: `/home/coder/endsys-n8n-workflows/workflows/aer-lingus-flight-status.json`

**Steps:**

- [ ] **Step 1: Write the skeleton**

  Exact content (note: nodes/connections will be filled in by subsequent tasks):

  ```json
  {
    "name": "Aer Lingus Flight Status",
    "nodes": [],
    "connections": {},
    "settings": {
      "executionOrder": "v1",
      "saveManualExecutions": true,
      "callerPolicy": "workflowsFromSameOwner"
    },
    "staticData": null,
    "meta": {
      "templateCredsSetupCompleted": false
    },
    "pinData": {},
    "active": false,
    "tags": [
      { "name": "flight-status" },
      { "name": "aer-lingus" }
    ]
  }
  ```

- [ ] **Step 2: Validate JSON parses**

  ```bash
  cd /home/coder/endsys-n8n-workflows && jq '.name, (.nodes|length), (.connections|length)' workflows/aer-lingus-flight-status.json
  ```

  Expected output:
  ```
  "Aer Lingus Flight Status"
  0
  0
  ```

- [ ] **Step 3: Commit**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git add workflows/aer-lingus-flight-status.json && git commit -m "feat(workflow): scaffold aer-lingus-flight-status workflow"
  ```

---

## Task 4: Add Webhook Trigger node

**Files:**
- Modify: `workflows/aer-lingus-flight-status.json` (append to `nodes[]`)

**Context:** This is the entry point. It listens for POST on path `aer-lingus-flight`, requires header auth, and uses Respond mode "Using 'Respond to Webhook' Node" so the workflow controls the response.

**Steps:**

- [ ] **Step 1: Add the Webhook node to `nodes[]`**

  After this task, `nodes[]` must equal exactly:

  ```json
  [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "aer-lingus-flight",
        "authentication": "headerAuth",
        "responseMode": "responseNode",
        "options": {}
      },
      "id": "11111111-1111-1111-1111-111111111111",
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2,
      "position": [240, 300],
      "webhookId": "aer-lingus-flight-webhook",
      "credentials": {
        "httpHeaderAuth": {
          "id": "PLACEHOLDER",
          "name": "Webhook Auth"
        }
      }
    }
  ]
  ```

  The `"id": "PLACEHOLDER"` inside `credentials.httpHeaderAuth` is what n8n binds when the operator creates the credential — n8n matches by `name` on import. The literal string `PLACEHOLDER` is fine; n8n will report an unbound credential and the user just selects "Webhook Auth" from a dropdown once.

- [ ] **Step 2: Validate**

  ```bash
  cd /home/coder/endsys-n8n-workflows && jq '.nodes | length, .nodes[0].type, .nodes[0].parameters.path' workflows/aer-lingus-flight-status.json
  ```

  Expected:
  ```
  1
  "n8n-nodes-base.webhook"
  "aer-lingus-flight"
  ```

- [ ] **Step 3: Commit**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git add workflows/aer-lingus-flight-status.json && git commit -m "feat(workflow): add Webhook trigger node"
  ```

---

## Task 5: Add Validate Input (Code) node

**Files:**
- Modify: `workflows/aer-lingus-flight-status.json` (append to `nodes[]`; add `Webhook → Validate Input` connection)

**Context:** Code node validates `flight` (regex `^EI\d{1,4}$`, uppercased) and `date` (`YYYY-MM-DD`). Throws on validation failure so the Error Trigger sub-flow catches it.

**Steps:**

- [ ] **Step 1: Append the Validate Input node**

  Append this object to `nodes[]`:

  ```json
  {
    "parameters": {
      "language": "javaScript",
      "jsCode": "const body = $input.first().json.body ?? $input.first().json;\nconst flight = String(body.flight ?? '').toUpperCase();\nconst date = String(body.date ?? '');\nif (!/^EI\\d{1,4}$/.test(flight)) {\n  throw new Error(`Invalid flight number: '${flight}'. Expected format EI followed by 1-4 digits.`);\n}\nif (!/^\\d{4}-\\d{2}-\\d{2}$/.test(date)) {\n  throw new Error(`Invalid date: '${date}'. Expected YYYY-MM-DD.`);\n}\nreturn [{ json: { flight, date } }];"
    },
    "id": "22222222-2222-2222-2222-222222222222",
    "name": "Validate Input",
    "type": "n8n-nodes-base.code",
    "typeVersion": 2,
    "position": [460, 300]
  }
  ```

- [ ] **Step 2: Add the connection `Webhook → Validate Input`**

  Set the top-level `connections` object to:

  ```json
  {
    "Webhook": {
      "main": [
        [
          { "node": "Validate Input", "type": "main", "index": 0 }
        ]
      ]
    }
  }
  ```

- [ ] **Step 3: Validate**

  ```bash
  cd /home/coder/endsys-n8n-workflows && jq '.nodes | length, [.nodes[].name], .connections.Webhook.main[0][0].node' workflows/aer-lingus-flight-status.json
  ```

  Expected:
  ```
  2
  [
    "Webhook",
    "Validate Input"
  ]
  "Validate Input"
  ```

- [ ] **Step 4: Commit**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git add workflows/aer-lingus-flight-status.json && git commit -m "feat(workflow): add Validate Input code node with regex checks"
  ```

---

## Task 6: Add AeroDataBox HTTP Request node

**Files:**
- Modify: `workflows/aer-lingus-flight-status.json`

**Context:** GET `https://aerodatabox.p.rapidapi.com/flights/number/{flight}/{date}` with two RapidAPI headers. `X-RapidAPI-Key` comes from the credential; `X-RapidAPI-Host` is a static header on the node.

**Steps:**

- [ ] **Step 1: Append the AeroDataBox node**

  Append to `nodes[]`:

  ```json
  {
    "parameters": {
      "method": "GET",
      "url": "=https://aerodatabox.p.rapidapi.com/flights/number/{{ $json.flight }}/{{ $json.date }}",
      "authentication": "predefinedCredentialType",
      "nodeCredentialType": "httpHeaderAuth",
      "sendQuery": true,
      "queryParameters": {
        "parameters": [
          { "name": "withAircraftImage", "value": "false" },
          { "name": "withLocation", "value": "false" }
        ]
      },
      "sendHeaders": true,
      "headerParameters": {
        "parameters": [
          { "name": "X-RapidAPI-Host", "value": "aerodatabox.p.rapidapi.com" }
        ]
      },
      "options": {
        "response": {
          "response": { "responseFormat": "json" }
        }
      }
    },
    "id": "33333333-3333-3333-3333-333333333333",
    "name": "AeroDataBox: Flight Status",
    "type": "n8n-nodes-base.httpRequest",
    "typeVersion": 4.2,
    "position": [680, 300],
    "credentials": {
      "httpHeaderAuth": {
        "id": "PLACEHOLDER",
        "name": "RapidAPI - AeroDataBox"
      }
    }
  }
  ```

- [ ] **Step 2: Extend `connections` with `Validate Input → AeroDataBox: Flight Status`**

  After this step, `connections` must equal:

  ```json
  {
    "Webhook": {
      "main": [[{ "node": "Validate Input", "type": "main", "index": 0 }]]
    },
    "Validate Input": {
      "main": [[{ "node": "AeroDataBox: Flight Status", "type": "main", "index": 0 }]]
    }
  }
  ```

- [ ] **Step 3: Validate**

  ```bash
  cd /home/coder/endsys-n8n-workflows && jq '.nodes | length, [.nodes[].name]' workflows/aer-lingus-flight-status.json
  ```

  Expected:
  ```
  3
  [
    "Webhook",
    "Validate Input",
    "AeroDataBox: Flight Status"
  ]
  ```

- [ ] **Step 4: Commit**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git add workflows/aer-lingus-flight-status.json && git commit -m "feat(workflow): add AeroDataBox HTTP Request node"
  ```

---

## Task 7: Add IF (flight-found) and Set (first element) nodes

**Files:**
- Modify: `workflows/aer-lingus-flight-status.json`

**Context:** AeroDataBox returns an array. IF checks it's non-empty; the True branch goes to a Set node that exposes `$json.flight` as the first element for downstream nodes. False branch throws — caught by Error Trigger sub-flow.

**Steps:**

- [ ] **Step 1: Append the IF node**

  Append to `nodes[]`:

  ```json
  {
    "parameters": {
      "conditions": {
        "options": { "caseSensitive": true, "leftValue": "", "typeValidation": "strict" },
        "conditions": [
          {
            "id": "flight-found-check",
            "leftValue": "={{ $json.length }}",
            "rightValue": 0,
            "operator": { "type": "number", "operation": "gt" }
          }
        ],
        "combinator": "and"
      },
      "options": {}
    },
    "id": "44444444-4444-4444-4444-444444444444",
    "name": "Flight Found?",
    "type": "n8n-nodes-base.if",
    "typeVersion": 2.2,
    "position": [900, 300]
  }
  ```

- [ ] **Step 2: Append the Set node (True branch — extracts first element)**

  Append to `nodes[]`:

  ```json
  {
    "parameters": {
      "assignments": {
        "assignments": [
          {
            "id": "set-flight-object",
            "name": "flight",
            "value": "={{ $json[0] }}",
            "type": "object"
          }
        ]
      },
      "options": {}
    },
    "id": "55555555-5555-5555-5555-555555555555",
    "name": "Extract First Flight",
    "type": "n8n-nodes-base.set",
    "typeVersion": 3.4,
    "position": [1120, 220]
  }
  ```

- [ ] **Step 3: Append the "Not Found" Code node (False branch — throws)**

  Append to `nodes[]`:

  ```json
  {
    "parameters": {
      "language": "javaScript",
      "jsCode": "throw new Error(`Flight ${$('Validate Input').first().json.flight} on ${$('Validate Input').first().json.date} not found in AeroDataBox.`);"
    },
    "id": "66666666-6666-6666-6666-666666666666",
    "name": "Throw Not Found",
    "type": "n8n-nodes-base.code",
    "typeVersion": 2,
    "position": [1120, 400]
  }
  ```

- [ ] **Step 4: Extend `connections`**

  After this step, `connections` must equal:

  ```json
  {
    "Webhook": {
      "main": [[{ "node": "Validate Input", "type": "main", "index": 0 }]]
    },
    "Validate Input": {
      "main": [[{ "node": "AeroDataBox: Flight Status", "type": "main", "index": 0 }]]
    },
    "AeroDataBox: Flight Status": {
      "main": [[{ "node": "Flight Found?", "type": "main", "index": 0 }]]
    },
    "Flight Found?": {
      "main": [
        [{ "node": "Extract First Flight", "type": "main", "index": 0 }],
        [{ "node": "Throw Not Found", "type": "main", "index": 0 }]
      ]
    }
  }
  ```

  Note: `Flight Found?` has two output arrays — index 0 is the True branch, index 1 is the False branch.

- [ ] **Step 5: Validate**

  ```bash
  cd /home/coder/endsys-n8n-workflows && jq '.nodes | length, (.connections."Flight Found?".main | length)' workflows/aer-lingus-flight-status.json
  ```

  Expected:
  ```
  6
  2
  ```

- [ ] **Step 6: Commit**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git add workflows/aer-lingus-flight-status.json && git commit -m "feat(workflow): add flight-found IF, extract, and not-found nodes"
  ```

---

## Task 8: Add Google Gemini HTTP Request node

**Files:**
- Modify: `workflows/aer-lingus-flight-status.json`

**Context:** Calls Gemini's REST API directly: `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent`. The API key goes in the `x-goog-api-key` header (the `Google Gemini` credential supplies it). The request body holds the prompt, into which we splice the flight JSON.

**Steps:**

- [ ] **Step 1: Append the Gemini node**

  Append to `nodes[]`:

  ```json
  {
    "parameters": {
      "method": "POST",
      "url": "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent",
      "authentication": "predefinedCredentialType",
      "nodeCredentialType": "httpHeaderAuth",
      "sendHeaders": true,
      "headerParameters": {
        "parameters": [
          { "name": "Content-Type", "value": "application/json" }
        ]
      },
      "sendBody": true,
      "specifyBody": "json",
      "jsonBody": "={\n  \"contents\": [{\n    \"parts\": [{\n      \"text\": \"You are formatting a flight-status update for a Discord channel. Write a concise message (under 500 chars) using Discord markdown.\\n\\nInclude in this order:\\n1. ✈️ Flight number, airline (Aer Lingus), and route (origin → destination IATA + city names)\\n2. Current status (e.g., On Time, Delayed, Boarding, Departed, Landed, Cancelled) in **bold**\\n3. Scheduled vs actual (or estimated) departure time, in the departure airport's local timezone\\n4. Scheduled vs actual (or estimated) arrival time, in the arrival airport's local timezone\\n5. Terminal and gate if available\\n\\nDo NOT add commentary, disclaimers, or speculation.\\n\\nFlight data JSON:\\n\" + JSON.stringify($json.flight)\n    }]\n  }],\n  \"generationConfig\": {\n    \"temperature\": 0.2,\n    \"maxOutputTokens\": 400\n  }\n}",
      "options": {
        "response": {
          "response": { "responseFormat": "json" }
        }
      }
    },
    "id": "77777777-7777-7777-7777-777777777777",
    "name": "Gemini: Format Message",
    "type": "n8n-nodes-base.httpRequest",
    "typeVersion": 4.2,
    "position": [1340, 220],
    "credentials": {
      "httpHeaderAuth": {
        "id": "PLACEHOLDER",
        "name": "Google Gemini"
      }
    }
  }
  ```

  **Note on the body field:** n8n's HTTP Request node `jsonBody` accepts an n8n expression when prefixed with `=`. The body above is a string expression that concatenates a fixed prompt with `JSON.stringify($json.flight)` and parses to JSON at send time. On import, double-check the body renders correctly in the node UI — if not, paste the inner JSON (without the leading `=`) and let n8n's expression editor wrap it.

- [ ] **Step 2: Extend `connections` with `Extract First Flight → Gemini: Format Message`**

  Add this key to `connections`:

  ```json
  "Extract First Flight": {
    "main": [[{ "node": "Gemini: Format Message", "type": "main", "index": 0 }]]
  }
  ```

- [ ] **Step 3: Validate**

  ```bash
  cd /home/coder/endsys-n8n-workflows && jq '.nodes | length, .connections."Extract First Flight".main[0][0].node' workflows/aer-lingus-flight-status.json
  ```

  Expected:
  ```
  7
  "Gemini: Format Message"
  ```

- [ ] **Step 4: Commit**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git add workflows/aer-lingus-flight-status.json && git commit -m "feat(workflow): add Gemini HTTP node for message formatting"
  ```

---

## Task 9: Add Discord HTTP Request node (success path)

**Files:**
- Modify: `workflows/aer-lingus-flight-status.json`

**Context:** POSTs `{"content": "<gemini text>"}` to the Discord channel webhook URL. The webhook URL must be pasted into the node's `url` parameter by the operator after import — it cannot be stored in a credential cleanly because Discord webhook URLs themselves contain the secret. The operator sees a clearly-named placeholder.

**Steps:**

- [ ] **Step 1: Append the Discord node**

  Append to `nodes[]`:

  ```json
  {
    "parameters": {
      "method": "POST",
      "url": "https://discord.com/api/webhooks/REPLACE_WITH_YOUR_WEBHOOK_ID/REPLACE_WITH_YOUR_WEBHOOK_TOKEN",
      "sendHeaders": true,
      "headerParameters": {
        "parameters": [
          { "name": "Content-Type", "value": "application/json" }
        ]
      },
      "sendBody": true,
      "specifyBody": "json",
      "jsonBody": "={\n  \"content\": {{ JSON.stringify($json.candidates[0].content.parts[0].text) }}\n}",
      "options": {}
    },
    "id": "88888888-8888-8888-8888-888888888888",
    "name": "Discord: Post Message",
    "type": "n8n-nodes-base.httpRequest",
    "typeVersion": 4.2,
    "position": [1560, 220]
  }
  ```

- [ ] **Step 2: Extend `connections` with `Gemini: Format Message → Discord: Post Message`**

  Add to `connections`:

  ```json
  "Gemini: Format Message": {
    "main": [[{ "node": "Discord: Post Message", "type": "main", "index": 0 }]]
  }
  ```

- [ ] **Step 3: Validate**

  ```bash
  cd /home/coder/endsys-n8n-workflows && jq '.nodes | length, .nodes[-1].name' workflows/aer-lingus-flight-status.json
  ```

  Expected:
  ```
  8
  "Discord: Post Message"
  ```

- [ ] **Step 4: Commit**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git add workflows/aer-lingus-flight-status.json && git commit -m "feat(workflow): add Discord HTTP Request node for success path"
  ```

---

## Task 10: Add Respond to Webhook node

**Files:**
- Modify: `workflows/aer-lingus-flight-status.json`

**Context:** Returns `{"ok": true, "message_sent": true}` with HTTP 200 to the webhook caller after Discord posts.

**Steps:**

- [ ] **Step 1: Append the Respond node**

  Append to `nodes[]`:

  ```json
  {
    "parameters": {
      "respondWith": "json",
      "responseBody": "={ \"ok\": true, \"message_sent\": true }",
      "options": {
        "responseCode": 200
      }
    },
    "id": "99999999-9999-9999-9999-999999999999",
    "name": "Respond OK",
    "type": "n8n-nodes-base.respondToWebhook",
    "typeVersion": 1.1,
    "position": [1780, 220]
  }
  ```

- [ ] **Step 2: Extend `connections` with `Discord: Post Message → Respond OK`**

  Add to `connections`:

  ```json
  "Discord: Post Message": {
    "main": [[{ "node": "Respond OK", "type": "main", "index": 0 }]]
  }
  ```

- [ ] **Step 3: Validate the entire chain (no dangling node names in connections)**

  ```bash
  cd /home/coder/endsys-n8n-workflows && jq '
    .nodes | map(.name) as $n
    | .connections as $c
    | reduce ($c | keys[]) as $k ({"missing":[]};
        if ($n | index($k)) == null then .missing += [$k] else . end)
  ' workflows/aer-lingus-flight-status.json
  ```

  Expected: `{"missing": []}`

- [ ] **Step 4: Commit**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git add workflows/aer-lingus-flight-status.json && git commit -m "feat(workflow): add Respond to Webhook node"
  ```

---

## Task 11: Add Error Trigger sub-flow that posts to Discord

**Files:**
- Modify: `workflows/aer-lingus-flight-status.json`

**Context:** The Error Trigger node is a separate entry point that fires whenever the main workflow errors. It connects to a second Discord HTTP Request node with an error-shaped body. This sub-flow is disconnected from the main chain by design.

**Steps:**

- [ ] **Step 1: Append the Error Trigger node**

  Append to `nodes[]`:

  ```json
  {
    "parameters": {},
    "id": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
    "name": "On Error",
    "type": "n8n-nodes-base.errorTrigger",
    "typeVersion": 1,
    "position": [240, 600]
  }
  ```

- [ ] **Step 2: Append the Discord error-post node**

  Append to `nodes[]`:

  ```json
  {
    "parameters": {
      "method": "POST",
      "url": "https://discord.com/api/webhooks/REPLACE_WITH_YOUR_WEBHOOK_ID/REPLACE_WITH_YOUR_WEBHOOK_TOKEN",
      "sendHeaders": true,
      "headerParameters": {
        "parameters": [
          { "name": "Content-Type", "value": "application/json" }
        ]
      },
      "sendBody": true,
      "specifyBody": "json",
      "jsonBody": "={\n  \"content\": {{ JSON.stringify(\"⚠️ Flight check failed at \" + ($json.execution.startedAt ?? \"unknown time\") + \"\\nNode: \" + ($json.execution.lastNodeExecuted ?? \"?\") + \"\\nReason: \" + ($json.execution.error.message ?? \"unknown error\")) }}\n}",
      "options": {}
    },
    "id": "bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb",
    "name": "Discord: Post Error",
    "type": "n8n-nodes-base.httpRequest",
    "typeVersion": 4.2,
    "position": [460, 600]
  }
  ```

  Note: The error-post node has the same URL placeholder as the success-path Discord node. The operator pastes the same webhook URL into both after import. (Splitting them keeps the option open later to route errors to a different channel.)

- [ ] **Step 3: Extend `connections` with `On Error → Discord: Post Error`**

  Add to `connections`:

  ```json
  "On Error": {
    "main": [[{ "node": "Discord: Post Error", "type": "main", "index": 0 }]]
  }
  ```

- [ ] **Step 4: Validate final node and connection counts**

  ```bash
  cd /home/coder/endsys-n8n-workflows && jq '.nodes | length, (.connections | keys)' workflows/aer-lingus-flight-status.json
  ```

  Expected:
  ```
  11
  [
    "AeroDataBox: Flight Status",
    "Discord: Post Message",
    "Extract First Flight",
    "Flight Found?",
    "Gemini: Format Message",
    "On Error",
    "Validate Input",
    "Webhook"
  ]
  ```

  (11 nodes total: Webhook, Validate Input, AeroDataBox, Flight Found?, Extract First Flight, Throw Not Found, Gemini, Discord: Post Message, Respond OK, On Error, Discord: Post Error. Only 8 of them appear as **connection-source** keys because three nodes — Throw Not Found, Respond OK, Discord: Post Error — are terminal/sink nodes with no outgoing connections.)

- [ ] **Step 5: Commit**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git add workflows/aer-lingus-flight-status.json && git commit -m "feat(workflow): add Error Trigger sub-flow posting to Discord"
  ```

---

## Task 12: Final structural sanity checks

**Files:**
- Modify: none (validation only)

**Steps:**

- [ ] **Step 1: Confirm JSON is well-formed**

  ```bash
  cd /home/coder/endsys-n8n-workflows && jq empty workflows/aer-lingus-flight-status.json && echo "JSON OK"
  ```

  Expected: `JSON OK`

- [ ] **Step 2: Confirm all 11 expected nodes are present**

  ```bash
  cd /home/coder/endsys-n8n-workflows && jq -r '.nodes[].name' workflows/aer-lingus-flight-status.json | sort
  ```

  Expected (exact set, sorted):
  ```
  AeroDataBox: Flight Status
  Discord: Post Error
  Discord: Post Message
  Extract First Flight
  Flight Found?
  Gemini: Format Message
  On Error
  Respond OK
  Throw Not Found
  Validate Input
  Webhook
  ```

  Confirm the count:

  ```bash
  cd /home/coder/endsys-n8n-workflows && jq '.nodes | length' workflows/aer-lingus-flight-status.json
  ```

  Expected: `11`

- [ ] **Step 3: Confirm every connection target points at an existing node**

  ```bash
  cd /home/coder/endsys-n8n-workflows && jq '
    .nodes | map(.name) as $names
    | [
        .connections
        | to_entries[]
        | .value.main[]?[]?
        | select(.node as $n | ($names | index($n)) == null)
        | .node
      ]
  ' workflows/aer-lingus-flight-status.json
  ```

  Expected: `[]`

- [ ] **Step 4: Confirm no secrets leaked into the JSON**

  ```bash
  cd /home/coder/endsys-n8n-workflows && grep -E "(AIza|sk_|Bearer [A-Za-z0-9]{10,}|discord\.com/api/webhooks/[0-9]{15,})" workflows/aer-lingus-flight-status.json && echo "LEAK" || echo "clean"
  ```

  Expected: `clean`

  (The literal placeholder `REPLACE_WITH_YOUR_WEBHOOK_ID` is fine — it's clearly a placeholder, not a real ID.)

- [ ] **Step 5: Confirm git working tree is clean**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git status --short
  ```

  Expected: empty output.

- [ ] **Step 6: (No new commit needed — this task is validation only.)**

---

## Task 13: Document the manual import-and-execute verification

**Files:**
- Create: `/home/coder/endsys-n8n-workflows/docs/superpowers/VERIFICATION.md`

**Context:** Since we have no automated end-to-end test, this is the runbook the user follows once to confirm the workflow works.

**Steps:**

- [ ] **Step 1: Write the verification doc**

  Create `/home/coder/endsys-n8n-workflows/docs/superpowers/VERIFICATION.md` with:

  ````markdown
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
  ````

- [ ] **Step 2: Commit**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git add docs/superpowers/VERIFICATION.md && git commit -m "docs: add manual verification runbook"
  ```

- [ ] **Step 3: Final git log check**

  ```bash
  cd /home/coder/endsys-n8n-workflows && git log --oneline
  ```

  Expected: roughly these commits in this order (oldest at bottom):
  ```
  docs: add manual verification runbook
  feat(workflow): add Error Trigger sub-flow posting to Discord
  feat(workflow): add Respond to Webhook node
  feat(workflow): add Discord HTTP Request node for success path
  feat(workflow): add Gemini HTTP node for message formatting
  feat(workflow): add flight-found IF, extract, and not-found nodes
  feat(workflow): add AeroDataBox HTTP Request node
  feat(workflow): add Validate Input code node with regex checks
  feat(workflow): add Webhook trigger node
  feat(workflow): scaffold aer-lingus-flight-status workflow
  docs: add README with import and credential setup instructions
  chore: initialize repo with design spec and gitignore
  ```

---

## Done

After Task 13, the repository contains:
- The importable workflow file
- A README explaining setup
- A verification runbook
- The design spec and this plan
- Twelve atomic commits, one per logical change

The user can `git remote add origin …` and `git push -u origin main` to publish to GitHub when ready.
