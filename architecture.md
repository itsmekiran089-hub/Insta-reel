# Insta Growth Kit — System Architecture

> **Status:** Architectural Blueprint  
> **Scope:** One real product, one 15-second Instagram Reel, one compliant Comment-to-DM & Follow-Up Worker, one Google Sheets lead log, and one shop-owner handover kit.  
> **Primary Stack:** Gemini App & Canva (Creative) · Google AI Studio (Voiceover) · Instagram Edits (Reel) · Cloudflare Workers + KV + Cron Trigger (Backend) · Meta Instagram Graph / Messaging API · Gemini API (AI Classification & Grounded Follow-ups) · Google Sheets + Apps Script (Lead Capture).

---

## 1. Architectural Goals & Non-Goals

### 1.1 Goals
1. **End-to-End Business Flow:** Convert Instagram Reel engagement ("PRICE", "LINK", "kitne ka hai?", "link pls") into timely private replies, accurate fact-card-grounded follow-up answers, and structured leads in Google Sheets.
2. **Learner-Friendly Modularity:** Structure the codebase into small, single-purpose modules (`commentFetcher`, `commentClassifier`, `replyGuard`, `instagramClient`, `factCard` / `followUpHandler`, `leadLogger`, `tests`) that can be developed and tested locally with mocks before touching live APIs.
3. **Strict Truthfulness & Brand Safety:** Keep product photos, labels, prices, and offers 100% owner-approved. Never invent prices, discounts, or unverified product facts—hand off uncertain follow-ups to the shop owner.
4. **Platform Compliance & Resilience:** Enforce duplicate-reply prevention, abuse/blocklist filtering, the 7-day comment private-reply eligibility window, and the 24-hour DM customer-response window (subject to pre-deployment verification of current Meta API rules).
5. **Low Cost & Easy Handover:** Run on free/low-cost serverless tiers (Cloudflare Workers + Google Sheets) and package configuration, health checks, token refresh steps, and pricing updates into a one-page owner guide.

### 1.2 Explicit Boundaries (What We Are NOT Building)
- No full e-commerce storefront, cart, checkout, or payment gateway.
- No multi-tenant CRM dashboard, custom image editor, or custom video editor.
- No Instagram scraping, unsolicited bulk DMs, or permission/rate-limit bypasses.
- Support is scoped to **one product**, **one Reel**, and **one shop fact card** at a time.

---

## 2. High-Level System Context

The project consists of two connected tracks: a **Creative & Publishing Pipeline** (human + phone/web AI tools) and an **Automated Engagement & Lead Pipeline** (serverless backend).

```mermaid
flowchart TB
    subgraph Creative["Track 1: Creative & Publishing (Milestones 1 & 2)"]
        Photos["3-5 Original Phone Photos"] --> ImgGen["Gemini App + Canva (3 Ads: 9:16 & 1:1)"]
        OwnerFacts["Owner-Approved Price, Offer & Fact Card"] --> ImgGen
        OwnerFacts --> VO["Google AI Studio (15s AI Voiceover)"]
        ImgGen --> ReelEdit["Instagram Edits App (15s Watermark-Free Reel)"]
        VO --> ReelEdit
        ReelEdit --> IGPost["Instagram Professional Account (Public Reel + CTA)"]
        IGPost --> Insights["Instagram Insights (48h+ Review + 3 Improvements)"]
    end

    subgraph Automation["Track 2: Comment-to-DM & Lead Bot (Milestones 3 & 4)"]
        Customer["Instagram User"] -- "Comments: PRICE / kitne ka hai?" --> IGAPI["Meta / Instagram API"]
        Cron["Cloudflare 1-Min Cron Trigger"] --> Worker["Cloudflare Worker"]
        IGAPI <-- "Fetch Comments & Send Private Reply" --> Worker
        IGAPI -- "Webhook: Follow-up DM" --> Worker
        Worker <--> KV["Cloudflare KV (Dedup, Cursors, State)"]
        Worker <--> Gemini["Gemini API (Classify + Fact-Card Reply)"]
        Worker -- "Append / Update Lead" --> AppsScript["Google Apps Script Web App"]
        AppsScript --> Sheet["Google Sheets (Lead Log + Handoff Flag)"]
        Owner["Shop Owner"] -- "Reviews Leads & Answers Handoffs" --> Sheet
    end

    IGPost -. "Target Reel Media ID" .-> Worker
    OwnerFacts -. "factCard.json" .-> Worker
```

---

## 3. Track 1: Creative & Publishing Pipeline (No-Code / Phone-First)

Although Track 1 does not require custom software, its outputs are **strict inputs** to Track 2.

| Stage | Tooling | Inputs | Outputs | Quality & Truthfulness Gate |
| :--- | :--- | :--- | :--- | :--- |
| **1. Product Ad Assets** | Gemini app + Canva | 3–5 raw phone photos + owner-approved price/offer | 3 styled ad images in `9:16` (Reel/Story) and `1:1` (Feed) + price sticker + before/after comparison | Label, logo, colours, packaging, and claims must match the real product; zero hallucinated discounts. |
| **2. AI Voiceover** | Google AI Studio speech generation | ~35–40 word script (~15s) | Audio file (`.wav` / `.mp3`) | Select a currently supported voice model at build time (do not hard-code deprecated model IDs). Include clear `"Comment PRICE"` CTA. |
| **3. Reel Assembly** | Instagram Edits app | 3 ad images / clips + voiceover + captions | 15-second watermark-free video | Hook within first 2 seconds; visible product + approved offer; clear CTA to comment `PRICE` or `LINK`. |
| **4. Publish & Insights** | Instagram Professional Account | Final Reel + written owner permission | Public Reel URL + Insights snapshot (>= 48 hours post-publish) | Disclose paid/sponsored content if required. Capture views, watch time, shares, saves, and 3 concrete improvements. |

---

## 4. Track 2: Serverless Automation Architecture

### 4.1 Runtime & Infrastructure Choices
- **Compute:** **Cloudflare Workers** (TypeScript or ES Modules JavaScript).
  - Supports **Cron Triggers** (`* * * * *` — every 1 minute) for polling Reel comments (`commentFetcher`).
  - Supports **HTTP endpoints** (`POST /webhook` for inbound DM follow-ups, `GET /webhook` for Meta verification challenge, `GET /health` for owner/learner health checks).
- **State Store:** **Cloudflare KV** (key-value store bound as `STATE_KV`).
  - Persists processed comment IDs, user-per-reel reply locks, comment pagination cursors, and active DM conversation timestamps across stateless Worker invocations.
- **AI Engine:** **Gemini API** (via `fetch` to Google AI / Gemini REST endpoint).
  - Used in two constrained modes:
    1. **Intent Classifier:** Structured JSON output classifying English, Hindi, and Hinglish comments.
    2. **Fact-Card Responder:** Strictly grounded response generator limited to `factCard.json`.
- **Lead Database:** **Google Sheets** fronted by a lightweight **Google Apps Script Web App** (`POST` endpoint with shared secret token) so the Worker needs no heavy Google OAuth/JWT libraries inside the V8 isolate.

> [!IMPORTANT]
> **Platform Verification Gate (Before Live Deployment):**  
> Confirm current Meta Developer App requirements, Instagram Professional Account eligibility, required permissions (e.g., `instagram_basic`, `instagram_manage_comments`, `instagram_manage_messages`, or current equivalents), private-reply API endpoint behavior, rate limits, the **7-day comment-to-private-reply eligibility window**, and the **24-hour customer messaging window** against Meta's live documentation before switching from mock mode to production.

---

## 5. Core Workflows & Sequence Diagrams

### 5.1 Flow A: Scheduled Comment-to-DM Pipeline (1-Minute Cron)

```mermaid
sequenceDiagram
    autonumber
    participant Cron as Cloudflare Cron (1 min)
    participant Fetcher as commentFetcher
    participant IG as Instagram API
    participant Guard as replyGuard + KV
    participant Clf as commentClassifier + Gemini
    participant Logger as leadLogger + Sheets

    Cron->>Fetcher: Trigger scheduled()
    Fetcher->>IG: GET /{reel-media-id}/comments (since cursor)
    IG-->>Fetcher: List of recent comments (id, text, username, timestamp)

    loop For each unseen comment
        Fetcher->>Guard: preCheck(comment, reelPublishedAt)
        alt Blocked user/term OR >7 days old OR already processed
            Guard-->>Fetcher: Skip (no API call)
        else Eligible for classification
            Fetcher->>Clf: classify(comment.text)
            Clf-->>Fetcher: { intent, confidence, language, reason }
            alt intent in ["price_request", "link_request"]
                Fetcher->>Guard: acquireReplyLock(comment.id, userId, reelId)
                alt Lock acquired (no prior reply to this user/comment)
                    Guard-->>Fetcher: Approved
                    Fetcher->>IG: POST private reply (approved price/link)
                    IG-->>Fetcher: 200 OK (message_id)
                    Fetcher->>Guard: markReplied(comment.id, userId)
                    Fetcher->>Logger: logLead(comment, intent, "DM_SENT")
                else Duplicate detected
                    Guard-->>Fetcher: Skip reply
                end
            else intent in ["question", "praise", "spam_abuse", "other"]
                Fetcher->>Guard: markSeen(comment.id)
                Note over Fetcher: No private reply sent for praise/spam.<br/>Public questions can optionally be flagged for owner.
            end
        end
    end
```

### 5.2 Flow B: Follow-Up DM Handling & Human Handoff (Webhook / Messaging)

When a customer replies inside Instagram DMs after receiving the private reply:

```mermaid
sequenceDiagram
    autonumber
    participant User as Customer (IG DM)
    participant IG as Meta Webhook
    participant Handler as followUpHandler
    participant Guard as replyGuard + KV
    participant Fact as factCard + Gemini
    participant Logger as leadLogger + Sheets

    User->>IG: Sends follow-up DM ("COD available hai kya?")
    IG->>Handler: POST /webhook (X-Hub-Signature-256)
    Handler->>Handler: Verify Meta HMAC signature & ignore echo events
    Handler->>Guard: check24HourWindow(senderId, lastUserMsgTs)

    alt Outside 24h window or duplicate message_id
        Guard-->>Handler: Do not send automated DM (log warning)
    else Within 24h window
        Handler->>Fact: answerFromFactCard(messageText, factCard)
        Fact-->>Handler: { status: "ANSWERED" | "HANDOFF", replyText, matchedKeys }

        alt status == "ANSWERED"
            Handler->>IG: Send approved DM reply
            Handler->>Logger: logFollowUp(senderId, question, "ANSWERED", replyText)
        else status == "HANDOFF" (missing or uncertain info)
            Handler->>IG: Send safe fallback ("Thanks! Sharing this with the shop owner—they will reply shortly.")
            Handler->>Logger: logFollowUp(senderId, question, "NEEDS_OWNER_HANDOFF", "")
        end
    end
```

> [!NOTE]
> **Webhook vs. Polling Note:** Instagram private replies can be triggered via cron polling of Reel comments, whereas real-time inbound customer DM follow-ups are normally delivered by Meta Webhooks (`POST /webhook`). If Meta app review / webhook setup is still pending during early milestones, `followUpHandler` can also be exercised via unit tests and a secured `POST /test/followup` dev route (disabled in production).

---

## 6. Module Design & Contracts

Recommended repository layout aligning directly with the problem statement's suggested modules:

```text
insta-growth-kit/
├── wrangler.toml                 # Cloudflare Worker config, Cron (* * * * *), KV binding
├── package.json                  # Scripts: dev, test, deploy, typecheck
├── .dev.vars.example             # Template for local secrets (never commit real .dev.vars)
├── config/
│   ├── factCard.json             # Owner-approved product facts, price, offer, CTA link, hours
│   └── blocklist.json            # Blocked terms, abusive keywords, blocked usernames
├── src/
│   ├── index.ts                  # Worker entrypoint: scheduled() + fetch() router (/webhook, /health)
│   ├── types.ts                  # Shared TypeScript interfaces & adapter types
│   ├── modules/
│   │   ├── commentFetcher.ts     # Fetches new Reel comments + manages KV pagination cursor
│   │   ├── commentClassifier.ts  # Gemini + deterministic pre-filter for EN/HI/Hinglish intents
│   │   ├── replyGuard.ts         # Dedup, blocklist, 7-day comment rule, 24-hour DM window
│   │   ├── instagramClient.ts    # Meta API wrapper + MockInstagramClient for local testing
│   │   ├── factCard.ts           # Loads & validates shop-approved facts (fail-closed)
│   │   ├── followUpHandler.ts    # Grounded QA + deterministic owner handoff logic
│   │   └── leadLogger.ts         # Sends lead rows to Google Apps Script + retry/error handling
│   └── utils/
│       ├── kvStore.ts            # KV interface + InMemoryKVStore for unit tests
│       └── crypto.ts             # Meta X-Hub-Signature-256 verification
├── scripts/
│   └── googleAppsScript.gs       # Code pasted into Google Sheets Apps Script Web App
├── tests/
│   ├── fixtures/
│   │   └── comments-30.json      # 30 labelled test comments (EN, HI, Hinglish, spam, praise, QA)
│   ├── commentClassifier.test.ts # Asserts >= 25/30 accuracy
│   ├── replyGuard.test.ts        # Dedup, blocklist, 7-day & 24-hour window tests
│   ├── followUpHandler.test.ts   # Known fact vs. unknown question handoff tests
│   └── pipeline.test.ts          # End-to-end mock pipeline + failure resilience tests
└── docs/
    ├── architecture.md           # This document
    └── owner-handover.md         # 1-page shop-owner guide (Milestone 4)
```

### 6.1 Module Responsibilities & Interfaces

#### 1. `commentFetcher.ts`
- **Responsibility:** Retrieve comments posted on the configured `IG_REEL_MEDIA_ID` that have not yet been processed.
- **Logic:**
  1. Read `cursor:last_comment_ts` from KV (defaults to Reel publish time or `now - 7 days`).
  2. Call `instagramClient.listComments(mediaId, afterCursor)`.
  3. Sort chronologically (oldest first) so the cursor advances safely even if a run stops partway.
  4. Filter out comments authored by the shop's own Instagram account ID (`IG_ACCOUNT_ID`) to prevent self-reply loops.

#### 2. `commentClassifier.ts`
- **Responsibility:** Classify each comment into one of 5 canonical intents:
  - `price_request` — e.g., `"PRICE"`, `"rate?"`, `"kitne ka hai?"`, `"kya price hai bhai"`, `"pp"`, `"cost?"`
  - `link_request` — e.g., `"LINK"`, `"link pls"`, `"buy link bhejo"`, `"kaha se order kare"`
  - `question` — e.g., `"size M milega?"`, `"delivery kitne din me?"`, `"shop kaha hai?"`
  - `praise` — e.g., `"nice"`, `"mast lag raha"`, `"🔥🔥"`, `"awesome"`
  - `spam_abuse` — promotional links, slurs, harassment, scam replies, irrelevant bot spam
- **Two-Stage Hybrid Design (Cost & Reliability):**
  1. **Fast Deterministic Pre-Check:** Blocklisted words/URLs immediately return `spam_abuse` without spending a Gemini API call. Exact single-word triggers (`price`, `link`, `pp`) can optionally pass straight through or be verified cheaply.
  2. **Gemini Structured Classification:** Sends the comment text with few-shot English/Hindi/Hinglish examples and `responseMimeType: "application/json"`, enforcing schema `{ intent, language, confidence, reason }`.
  3. **Fail-Safe:** If Gemini errors or times out, return `uncertain` (never send a blind DM); leave comment unmarked so the next cron run can retry, or cap retries at 3 attempts.

#### 3. `replyGuard.ts`
- **Responsibility:** Enforce every safety, compliance, and deduplication rule before any outbound Instagram message is sent.
- **Checks:**
  1. **Comment Deduplication:** Has `comment:<commentId>` already been processed?
  2. **User-Per-Reel Deduplication:** Has `replied_user:<reelId>:<userId>` already received a price/link private reply? (Prevents spamming a user who comments `"price"` and `"link pls"` twice.)
  3. **Blocklist Check:** Is the username or comment text matched by `config/blocklist.json`?
  4. **7-Day Comment Window:** Is `now - comment.timestamp <= 7 days`? (Older comments are marked skipped per course safeguards and Meta private-reply rules.)
  5. **24-Hour DM Window (for follow-ups):** Is `now - lastCustomerMessageTs <= 24 hours`?
  6. **Rate/Burst Guard:** Cap maximum private replies per 1-minute cron tick (e.g., `MAX_REPLIES_PER_RUN = 10`) to stay well within Meta rate limits.

#### 4. `instagramClient.ts`
- **Responsibility:** Encapsulate all Meta / Instagram Graph & Messaging HTTP calls behind a clean interface (`IInstagramClient`), with two implementations:
  - `LiveInstagramClient`: Calls Meta Graph API endpoints using `IG_ACCESS_TOKEN`.
  - `MockInstagramClient`: Reads fixture comments and records outbound replies in memory for deterministic local testing.
- **Core Methods:**
  - `listComments(mediaId, cursor)`
  - `sendPrivateReply(commentId, messageText)`
  - `sendDirectMessage(recipientId, messageText)`
- **Error Handling:** Distinguish transient errors (`429`, `5xx`) for retry vs. auth/permission errors (`401`, `190` expired token) which trigger an alert row in Google Sheets / health status degradation.

#### 5. `factCard.ts` & `followUpHandler.ts`
- **Responsibility:** Answer customer follow-up questions **only** from `config/factCard.json`.
- **Sample `factCard.json` Schema:**
  ```json
  {
    "schemaVersion": "1.0",
    "productName": "Handcrafted Cotton Kurta Set",
    "approvedPriceInr": 899,
    "approvedOffer": "Flat ₹100 off for orders placed this week (Final price ₹899)",
    "orderLink": "https://example.shop/kurta-set",
    "sizesAvailable": ["S", "M", "L", "XL"],
    "colorsAvailable": ["Indigo Blue", "Mustard"],
    "deliveryInfo": "Pan-India shipping in 3-5 working days. Free shipping prepaid; ₹50 COD.",
    "shopLocation": "12 MG Road, Indiranagar, Bengaluru",
    "shopTimings": "10:30 AM to 8:30 PM, Tuesday to Sunday (Closed Mondays)",
    "returnPolicy": "7-day size exchange if tags are intact.",
    "handoffMessage": "Thanks for asking! Let me connect you with our shop owner so they can give you the exact details shortly."
  }
  ```
- **Grounding Rules:**
  - Gemini receives `factCard.json` and the customer's question, and must output JSON:
    `{ "canAnswer": boolean, "replyText": string, "usedFactKeys": string[], "confidence": number }`.
  - **Fail-Closed Gate:** If `canAnswer === false`, `confidence < 0.75`, `usedFactKeys.length === 0`, or the model attempts to quote any number/currency not present in `factCard.json`, `followUpHandler` **discards** the AI text, sends `factCard.handoffMessage`, and logs `NEEDS_OWNER_HANDOFF` in Google Sheets.

#### 6. `leadLogger.ts` & `googleAppsScript.gs`
- **Responsibility:** Append or update lead rows in Google Sheets reliably.
- **Privacy Minimization:** Store only what is needed for the shop owner to follow up—no phone numbers, emails, or sensitive data unless voluntarily provided in a DM enquiry.
- **Google Sheet Columns:**

| Column | Example Value | Description |
| :--- | :--- | :--- |
| `timestamp` | `2026-11-18T14:22:10Z` | ISO-8601 timestamp of interaction |
| `lead_id` | `ig_17984512345` | Comment ID or DM sender/message identifier |
| `customer_handle` | `@ananya_k` (or IG scoped ID) | Name/identifier as returned by API |
| `channel` | `REEL_COMMENT` / `IG_DM` | Source of interaction |
| `customer_message` | `kitne ka hai?` | Exact text the customer asked |
| `detected_intent` | `price_request` | Classifier or follow-up category |
| `bot_action` | `PRIVATE_REPLY_SENT` / `FACT_ANSWERED` / `NEEDS_OWNER_HANDOFF` / `ERROR` | Action taken |
| `bot_reply` | `Hi! The Kurta Set is ₹899...` | Reply sent to customer |
| `owner_status` | `NEW` / `FOLLOW_UP_REQUIRED` / `CLOSED` | Workflow state for the shop owner |

---

## 7. Security, Privacy & Configuration Management

### 7.1 Environment Variables & Secrets
All secrets are stored via `wrangler secret put <NAME>` in production and `.dev.vars` locally (git-ignored):

| Variable | Type | Purpose |
| :--- | :--- | :--- |
| `MODE` | Config (`mock` / `live`) | Switches `instagramClient` between local mock and live Meta API |
| `IG_ACCOUNT_ID` | Config | Professional Instagram account ID (prevents self-reply loops) |
| `IG_REEL_MEDIA_ID` | Config | Target Reel ID being monitored |
| `IG_ACCESS_TOKEN` | **Secret** | Meta long-lived Instagram access token (track expiry date!) |
| `META_APP_SECRET` | **Secret** | Used to verify `X-Hub-Signature-256` on `POST /webhook` |
| `META_WEBHOOK_VERIFY_TOKEN` | **Secret** | Used during Meta `GET /webhook` subscription challenge |
| `GEMINI_API_KEY` | **Secret** | Google Gemini API key for classification & grounded QA |
| `SHEETS_WEBHOOK_URL` | **Secret** | Deployed Google Apps Script Web App URL |
| `SHEETS_SHARED_SECRET` | **Secret** | Bearer/body token verified by `googleAppsScript.gs` before writing rows |

### 7.2 Safeguards & Compliance Checklist
- **No Unapproved Prices:** Price and offer strings are read exclusively from `config/factCard.json`—never generated freely by the LLM.
- **Token Expiry Monitoring:** Meta long-lived tokens expire periodically (typically ~60 days; confirm current Meta rules). `GET /health` reports `mode`, `lastCronRunAt`, `lastSuccessfulPollAt`, `tokenStatus`, and `kvConnected`. If Meta returns an auth error (`401` / `190`), `leadLogger` writes an `AUTH_ERROR` alert row so the owner/learner knows immediately.
- **Written Permission & Disclosure:** Before publishing for a real business, collect written owner consent and enable Instagram's paid partnership / sponsorship disclosure where applicable.

---

## 8. Testing & Verification Architecture

To satisfy the learner rule (*"test each feature before moving on; AI-generated code is a starting point, not proof"*), testing runs in three progressive layers:

### Layer 1: Offline Unit & Accuracy Tests (`npm test` via Vitest)
- **30-Comment Benchmark (`tests/fixtures/comments-30.json`):**
  - Covers English (`"Price please"`, `"Send link"`), Hindi (`"कितने का है"`, `"लिंक भेजो"`), Hinglish (`"kitne ka h bhai"`, `"rate btao pls"`, `"order kaise kru"`), product questions (`"XL size hai?"`), praise (`"so pretty!"`), and spam/abuse (`"follow my page for free crypto"`, abusive words).
  - **Acceptance Gate:** `>= 25 / 30` correct classifications (`>= 83.3%`).
- **Guard & Window Tests (`replyGuard.test.ts`):**
  - Duplicate comment ID is blocked.
  - Same user commenting twice on the same Reel receives **only 1** private reply.
  - Comment older than 7 days is rejected.
  - DM follow-up outside 24 hours is rejected.
  - Blocklisted term/user triggers `spam_abuse` and no reply.
- **Follow-up Grounding Tests (`followUpHandler.test.ts`):**
  - Known fact (`"Sunday ko shop khuli hai?"`) -> returns `shopTimings`.
  - Unknown fact (`"Do you offer international shipping to Dubai?"`) -> returns `HANDOFF` + `NEEDS_OWNER_HANDOFF`.
- **Failure Mode Tests (`pipeline.test.ts`):**
  - Gemini API timeout/500 -> no blind reply sent, error logged cleanly.
  - Google Sheets webhook failure -> retry once, log structured error without crashing the rest of the batch.

### Layer 2: Local Worker Simulation (`wrangler dev`)
- Run Worker locally with `MODE=mock` and curl the cron trigger (`/__scheduled`) and `/webhook` endpoint to verify KV state persistence and real Google Sheets row creation in a test spreadsheet.

### Layer 3: Live Controlled Proof (Milestones 3 & 4)
- Deploy to Cloudflare (`wrangler deploy`), connect a permitted test/shop Instagram Professional account, and verify:
  1. Screen recording of a real comment triggering **1** private reply (and a second comment from the same user triggering **0** extra replies).
  2. Follow-up DM answered from `factCard.json` + unknown follow-up routed to `NEEDS_OWNER_HANDOFF`.
  3. Google Sheet populated with **>= 10 lead rows** and a **60–90 second end-to-end demo video**.

---

## 9. Milestone-to-Architecture Execution Plan

| Milestone | Architectural Deliverables | Verification Proof |
| :--- | :--- | :--- |
| **M1: The Ad Image** | Product selection, `factCard.json` draft, 3 ad images (`9:16` & `1:1`), price sticker, 15s AI voiceover | 3 images, voiceover file, before/after comparison, owner sign-off |
| **M2: The Reel** | 15s watermark-free Reel published on IG Professional account, `IG_REEL_MEDIA_ID` captured | Public Reel URL, 48h+ Insights screenshot, 3 written improvement ideas |
| **M3: The DM Bot** | `commentFetcher`, `commentClassifier`, `replyGuard`, `instagramClient`, Cloudflare Worker + KV + 1-min Cron | `>= 25/30` test suite pass + screen recording of real comment -> private reply |
| **M4: The Complete Kit** | `followUpHandler`, `factCard.json`, `leadLogger` + `googleAppsScript.gs`, `/health`, `owner-handover.md` | 60–90s E2E demo, Google Sheet screenshot (`>= 10` rows), 1-page handover |
