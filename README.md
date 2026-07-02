# 🎙️ AI Voice Agent for Garage Door Services

> A production-style **AI voice receptionist** that answers customer calls 24/7, extracts structured lead data through natural conversation, and drives an automated CRM pipeline — from first ring to review request — with **zero manual data entry**.

**Stack:** Retell AI (voice agent) · GoHighLevel (CRM + automation) · Webhooks (integration layer)

---

## 📌 Problem

Garage door service businesses lose **$50,000+ a year** to missed calls. After-hours emergencies go straight to competitors, and follow-up tasks like review requests are forgotten, leaving review response rates at 1–2%.

## ✅ Solution

An AI voice agent (**AUTOMANTICS**) that:

- Answers **every** call instantly, 24/7 — no hold music, no voicemail.
- Holds a natural conversation and extracts 8 structured data points.
- Classifies the service type and **auto-detects emergencies**.
- Pushes a fully-populated lead into the CRM the moment the call ends.
- Notifies the business owner, opens a pipeline opportunity, and fires **urgent alerts** for emergencies.
- Automatically requests a customer review after the job is completed, with a smart follow-up reminder.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    Caller([📞 Customer Call]) --> Agent

    subgraph Retell["🤖 Retell AI — Voice Layer"]
        Agent[Voice Agent<br/>AUTOMANTICS]
        Agent --> Convo[Conversation Flow<br/>Welcome → Extract → End]
        Convo --> Vars[Structured Variables<br/>name · phone · email<br/>address · service · emergency]
    end

    Vars -->|call_ended webhook<br/>JSON payload| GHL

    subgraph GHL["🗂️ GoHighLevel — CRM + Automation Layer"]
        W1[Workflow 1<br/>Webhook Receiver]
        W2[Workflow 2<br/>Lead Alert]
        W3[Workflow 3<br/>Auto Review Request]
        Pipe[(Voice Lead<br/>Pipeline)]

        W1 -->|adds retell-call tag| W2
        W2 --> Pipe
        Pipe -->|stage = Job Completed| W3
    end

    W2 -->|📧 email / 🚨 emergency alert| Owner([👷 Business Owner])
    W3 -->|⭐ review request| Customer([🙂 Customer Inbox])
```

### Why this design

| Decision | Rationale |
|----------|-----------|
| **Webhook-based integration** | Decouples the voice layer from the CRM — either side can evolve independently. |
| **Tag as an event bus** | `retell-call` tag added by Workflow 1 *triggers* Workflow 2, so lead creation and lead processing stay separate and testable. |
| **Remove-then-re-add tag** | Guarantees the alert workflow re-fires even for repeat/duplicate customers. |
| **String-based emergency flag** | Retell sends `is_emergency` as the string `"true"` — branch conditions match on the string to avoid boolean-casting bugs. |
| **Pipeline-stage trigger for reviews** | Review automation keys off the owner dragging a card to *Job Completed*, so no extra manual step is needed. |

---

## 🔄 End-to-End Call Sequence

```mermaid
sequenceDiagram
    participant C as 📞 Customer
    participant R as 🤖 Retell AI
    participant G as 🗂️ GoHighLevel
    participant O as 👷 Owner

    C->>R: Calls the business number
    R->>C: "Hi! Garage door assistant here — how can I help?"
    loop Extract Variables
        R->>C: Ask name / phone / email / address / issue
        C->>R: Answers
        R->>C: Reads phone number back to confirm
    end
    R->>R: Classify service type + detect emergency
    R->>C: "Someone will call you back in ~10 min / 1 hour"
    R-->>G: POST call_ended webhook (collected variables)
    G->>G: Create contact + assign owner + tag retell-call
    G->>O: 📧 "New Call from {name} — {service_type}"
    alt is_emergency == "true"
        G->>O: 🚨🚨 URGENT emergency alert
    end
    G->>G: Create opportunity → Voice Lead Pipeline / New Call
    Note over O,G: Owner works the lead through the pipeline
    O->>G: Drag card to "Job Completed"
    G->>C: ⭐ Review request email (after 1 min)
    G->>G: Wait 2 days
    alt no "reviewed" tag yet
        G->>C: 🙏 Friendly review reminder
    end
```

---

## 🧩 Components

### 1. Retell AI — Voice Agent

| Setting | Value |
|---------|-------|
| Agent name | **AUTOMANTICS** |
| Agent type | Conversation Flow Agent |
| Execution mode | Rigid |
| LLM | GPT-4.1 |
| Trigger event | `call_ended` |

**Conversation flow:** `Welcome Node → Extract Variables Node → End Call Node` (the End node fires the webhook automatically).

**Variables extracted from natural speech:**

```
first_name · last_name · phone · email · address
service_type · issue_description · is_emergency
```

The global prompt handles greeting, ordered info collection, mandatory phone-readback confirmation, service classification, emergency keyword detection, callback-time expectations, and edge cases (confused / rushed / angry callers).

### 2. GoHighLevel — CRM & Automation

Three chained workflows turn a raw webhook into a managed lead:

| # | Workflow | Trigger | Does |
|---|----------|---------|------|
| 1 | **Retell Webhook Receiver** | Inbound webhook | Creates/updates contact, assigns owner, re-adds `retell-call` tag |
| 2 | **New Retell Lead Alert** | `retell-call` tag added | Emails owner, creates opportunity, sends emergency alert if flagged |
| 3 | **Auto Review Request** | Pipeline stage → *Job Completed* | Sends review email, waits 2 days, sends reminder unless already `reviewed` |

**Voice Lead Pipeline:**

```
New Call → Qualified → Quote Sent → Job Scheduled → Job Completed → Review Requested
```

> 📄 Full workflow logic, field mappings, and branch conditions live in **[docs/GHL_WORKFLOWS.md](docs/GHL_WORKFLOWS.md)**.

---

## 📦 Webhook Contract

When a call ends, Retell AI `POST`s the following to the GHL inbound-webhook URL:

```json
{
  "event": "call_ended",
  "call": {
    "call_id": "call_xxx",
    "agent_name": "AUTOMANTICS",
    "collected_dynamic_variables": {
      "first_name": "Mark",
      "last_name": "Henry",
      "phone": "+19389919083",
      "email": "mark@example.com",
      "address": "127 Major Way, Toronto",
      "service_type": "Emergency Repair",
      "issue_description": "Garage door stuck, not opening",
      "is_emergency": "true"
    },
    "duration_ms": 155240,
    "recording_url": "https://.../recording.mp3"
  }
}
```

### Field mapping (Retell → GHL contact)

| GHL field | Webhook path |
|-----------|--------------|
| First / Last name | `call.collected_dynamic_variables.first_name` / `last_name` |
| Phone / Email | `...phone` / `...email` |
| Street Address | `...address` |
| Service Type | `...service_type` |
| Issue Description | `...issue_description` |
| Is Emergency | `...is_emergency` |
| Call Duration | `call.duration_ms` |
| Call Recording URL | `call.recording_url` |

---

## 🧪 Testing the Webhook

Send a synthetic `call_ended` event to the GHL inbound-webhook URL:

**PowerShell**
```powershell
Invoke-RestMethod -Uri "$WEBHOOK_URL" -Method POST -ContentType "application/json" -Body '{"event":"call_ended","call":{"call_id":"test_001","agent_name":"AUTOMANTICS","collected_dynamic_variables":{"first_name":"Test","last_name":"User","phone":"+15551234567","email":"test@example.com","address":"123 Main St, City, 12345","service_type":"Emergency Repair","issue_description":"Test issue","is_emergency":"true"},"call_status":"ended","duration_ms":120000}}'
```

**curl**
```bash
curl -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"event":"call_ended","call":{"call_id":"test_001","agent_name":"AUTOMANTICS","collected_dynamic_variables":{"first_name":"Test","last_name":"User","phone":"+15551234567","email":"test@example.com","address":"123 Main St, City, 12345","service_type":"Emergency Repair","issue_description":"Test issue","is_emergency":"true"}}}'
```

> `$WEBHOOK_URL` is your private GoHighLevel inbound-webhook URL. It is **not** committed to this repo — keep it as a secret / environment variable.

---

## 📸 Real Build Screenshots

Custom fields and tags configured inside GoHighLevel for this project:

| GHL Custom Fields | GHL Tags |
|-------------------|----------|
| ![Custom fields](docs/images/ghl-custom-fields.png) | ![Tags](docs/images/ghl-tags.png) |

---

## 🎯 Key Outcomes

| Benefit | Impact |
|---------|--------|
| 24/7 availability | Never miss a call — even at 3 AM |
| Instant lead capture | Every caller saved to CRM automatically |
| Real-time owner alerts | Emergency callbacks within 10 minutes |
| Pipeline visibility | All leads tracked on one board |
| Automated reviews | Targets a 10× lift in review response rate |
| Zero manual entry | The AI does the data work |

---

## 🗺️ Roadmap

- [ ] SMS notifications for faster emergency response
- [ ] French / multilingual agents for Canadian market
- [ ] Direct calendar booking during the call
- [ ] After-hours time-based routing
- [ ] Analytics dashboard (call volume, conversion, review rate)

---

## 📂 Repository Structure

```
.
├── README.md                 # System design + full project overview (this file)
├── docs/
│   ├── GHL_WORKFLOWS.md       # Detailed workflow / automation documentation
│   └── images/                # GoHighLevel configuration screenshots
└── .gitignore
```

---

## 🛠️ Skills Demonstrated

`Conversational AI` · `Voice Agent Design` · `Webhook / API Integration` · `CRM Automation` ·
`Event-Driven Workflows` · `System Architecture` · `Lead-to-Review Lifecycle Automation`

---

<sub>Built as an end-to-end AI voice automation for a garage door service business. Secrets and account-specific URLs are intentionally excluded.</sub>
