# GHL Workflows Documentation - Garage Door Voice Assistant

## Overview
This document describes the GoHighLevel (GHL) workflows that process incoming calls from Retell AI voice assistant for a garage door service business.

---

## Webhook URL
```
https://services.leadconnectorhq.com/hooks/<YOUR_LOCATION_ID>/webhook-trigger/<YOUR_WEBHOOK_ID>
```

---

## Retell AI Webhook Payload Format
```json
{
  "event": "call_ended",
  "call": {
    "call_id": "call_xxx",
    "call_type": "web_call",
    "agent_id": "agent_xxx",
    "agent_version": 2,
    "agent_name": "AUTOMANTICS",
    "collected_dynamic_variables": {
      "previous_node": "Extract Variables",
      "current_node": "End Call",
      "first_name": "string",
      "last_name": "string",
      "phone": "string (e.g., +19389919084)",
      "email": "string",
      "address": "string (full address with postal code)",
      "service_type": "string (e.g., Emergency Repair, Spring Replacement, Panel Replacement, Opener Installation)",
      "issue_description": "string",
      "is_emergency": "string ('true' or 'false')"
    },
    "call_status": "ended",
    "start_timestamp": 1770221651260,
    "end_timestamp": 1770221809315,
    "duration_ms": 158055,
    "recording_url": "string (URL to call recording)",
    "transcript": "string (full call transcript)",
    "transcript_object": [...]
  }
}
```

---

## Workflow 1: Retell Webhook Receiver

**Purpose:** Receives call data from Retell AI, creates/updates contact, assigns to user, and adds tag.

### Trigger
- **Type:** Inbound Webhook
- **Name:** Inbound Webhook

### Actions

#### 1. Create Contact
Creates a new contact or updates existing one.

| GHL Field | Mapping |
|-----------|---------|
| First Name | `{{inboundWebhookRequest.call.collected_dynamic_variables.first_name}}` |
| Last Name | `{{inboundWebhookRequest.call.collected_dynamic_variables.last_name}}` |
| Phone | `{{inboundWebhookRequest.call.collected_dynamic_variables.phone}}` |
| Email | `{{inboundWebhookRequest.call.collected_dynamic_variables.email}}` |
| Street Address | `{{inboundWebhookRequest.call.collected_dynamic_variables.address}}` |
| Service Type | `{{inboundWebhookRequest.call.collected_dynamic_variables.service_type}}` |
| Issue Description | `{{inboundWebhookRequest.call.collected_dynamic_variables.issue_description}}` |
| Is Emergency | `{{inboundWebhookRequest.call.collected_dynamic_variables.is_emergency}}` |
| Call Recording URL | `{{inboundWebhookRequest.call.recording_url}}` |
| Call Duration | `{{inboundWebhookRequest.call.duration_ms}}` |

#### 2. Assign to User
- **User:** Ghl Automantics
- **Only apply to unassigned contacts:** OFF

#### 3. Remove Tag
- **Tag:** `retell-call`
- **Purpose:** Removes existing tag so re-adding it triggers Workflow 2 even for existing/duplicate contacts

#### 4. Add Tag
- **Tag:** `retell-call`

### Flow Diagram
```
[Inbound Webhook] â†’ [Create Contact] â†’ [Assign to User] â†’ [Remove Tag: retell-call] â†’ [Add Tag: retell-call] â†’ END
```

---

## Workflow 2: New Retell Lead Alert

**Purpose:** Triggered when `retell-call` tag is added. Sends notification, creates opportunity, and sends emergency alerts if needed.

### Trigger
- **Type:** Contact Tag
- **Filter:** Tag Added = `retell-call`

### Actions

#### 1. Internal Notification (New Lead Alert)
Sends email notification to assigned user about new lead.

| Setting | Value |
|---------|-------|
| Type | Email |
| To User Type | Assigned User |
| Subject | `ðŸ”” New Call from {{contact.name}} - {{contact.service_type}}` |
| Message | See below |

**Message Content:**
```
New call received!

Name: {{contact.name}}
Phone: {{contact.phone}}
Email: {{contact.email}}
Address: {{contact.address}}
Service: {{contact.service_type}}
Issue: {{contact.issue_description}}
Emergency: {{contact.is_emergency}}
```

#### 2. Create Or Update Opportunity
Creates a sales opportunity in the pipeline.

| Setting | Value |
|---------|-------|
| Pipeline | Voice Lead Pipeline |
| Pipeline Stage | New Call |
| Opportunity Name | `{{contact.name}} {{contact.service_type}}` |
| Opportunity Source | (empty) |
| Opportunity Value | (empty) |
| Status | open |
| Allow move to previous stage | OFF |
| Allow duplicate opportunities | ON |

#### 3. Contact Custom Field (Branch Condition)
Checks if the call is an emergency.

| Setting | Value |
|---------|-------|
| Action Name | Contact Custom Field |
| Scenario Recipe | Build Your Own |
| Branch Condition | Is Emergency â†’ Includes â†’ `true` |
| None Branch | When no condition is met |

#### 4. Internal Notification (Emergency Alert) - Only if Emergency
Sends urgent email notification if `is_emergency = "true"`.

| Setting | Value |
|---------|-------|
| Type | Email |
| To User Type | Assigned User |
| Subject | `ðŸš¨ðŸš¨ EMERGENCY - {{contact.first_name}} {{contact.last_name}}` |
| Message | See below |

**Message Content:**
```
URGENT - Emergency service request!

Name: {{contact.first_name}} {{contact.last_name}}
Phone: {{contact.phone}}
Address: {{contact.address}}
Service: {{contact.service_type}}
Issue: {{contact.issue_description}}

Immediate attention required.
```

### Flow Diagram
```
[Contact Tag Trigger: retell-call added]
                â†“
[Internal Notification: ðŸ”” New Call from {{contact.name}} - {{contact.service_type}}]
                â†“
[Create Or Update Opportunity: Voice Lead Pipeline â†’ New Call]
                â†“
[Contact Custom Field / Branch Condition]
                â†“
        â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
        â”‚ Is Emergency      â”‚
        â”‚ includes "true"?  â”‚
        â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
           /           \
         YES            NO
          â†“              â†“
[Internal Notification  END
 ðŸš¨ðŸš¨ EMERGENCY]
          â†“
         END
```

---

## Workflow 3: Auto Review Request

**Purpose:** Triggered when pipeline stage changes to "Job Completed". Sends review request emails and follow-up reminders.

### Trigger
- **Type:** Pipeline Stage Changed
- **Filter:** In pipeline = Voice Lead Pipeline

### Actions

#### 1. Condition: Check Pipeline Stage
Checks if the job is completed.

| Setting | Value |
|---------|-------|
| Action Name | Condition |
| Scenario Recipe | Build Your Own |
| Branch Condition | Pipeline Stage â†’ Is â†’ [Voice Lead Pipeline] - Job Completed |
| None Branch | When no condition is met â†’ END |

#### 2. Wait (First)
Waits before sending review request.

| Setting | Value |
|---------|-------|
| Wait For | Time Delay |
| Duration | 1 minute |
| Advance Window | OFF |

#### 3. Email (Review Request)
Sends initial review request to the customer.

| Setting | Value |
|---------|-------|
| Action Name | Email |
| From Name | From Name (default) |
| From Email | From Email (default) |
| Subject | `Thanks for choosing us! â­ Quick review request` |
| Create Email | Quick Compose |

**Message Content:**
```
Hi there!
Thanks for choosing us for your garage door service today!
We'd love to hear about your experience. Could you take 30 seconds to leave us a review?
â­ Leave a review here:
https://g.page/r/YOUR_BUSINESS_LINK
Your feedback helps us improve and helps other homeowners find great service.
```

#### 4. Add Tag
Marks that review request was sent.

| Setting | Value |
|---------|-------|
| Action Name | Add Tag |
| Tag | `review-requested` |

#### 5. Wait (Second)
Waits before checking for review and sending reminder.

| Setting | Value |
|---------|-------|
| Wait For | Time Delay |
| Duration | 2 days |
| Advance Window | OFF |

#### 6. Condition: Check Reviewed Tag
Checks if customer has already left a review.

| Setting | Value |
|---------|-------|
| Action Name | Condition |
| Scenario Recipe | Build Your Own |
| Branch Condition | Tags â†’ Includes â†’ `reviewed` â†’ **END** (already reviewed, no reminder needed) |
| None Branch | When no condition is met â†’ Send reminder email |

#### 7. Email (Reminder) - Only if "reviewed" tag does NOT exist
Sends follow-up reminder email to customers who haven't reviewed yet.

| Setting | Value |
|---------|-------|
| Action Name | Email |
| Subject | `Quick reminder - we'd love your feedback! ðŸ™` |
| Create Email | Quick Compose |

**Message Content:**
```
Hi {{contact.name}}, Just a quick reminder - we'd really appreciate your feedback!
Your review helps us improve and helps other homeowners find great service. â­
Leave a review here:
https://g.page/r/YOUR_BUSINESS_LINK
Thanks so much!
- The Team
```

### Flow Diagram
```
[Pipeline Stage Changed Trigger: Voice Lead Pipeline]
                    â†“
    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚ Condition: Pipeline Stage       â”‚
    â”‚ Is [Voice Lead Pipeline] -      â”‚
    â”‚ Job Completed?                  â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
              /           \
            YES            NO
             â†“              â†“
    [Wait: 1 minute]       END
             â†“
    [Email: â­ Review Request]
             â†“
    [Add Tag: review-requested]
             â†“
    [Wait: 2 days]
             â†“
    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚ Condition: Tags includes        â”‚
    â”‚ "reviewed"?                     â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
              /           \
            YES            NO
             â†“              â†“
            END     [Email: ðŸ™ Reminder]
    (already reviewed,      â†“
     no action needed)     END
```

---

## Test Webhook Commands

### PowerShell (Single Line)
```powershell
Invoke-RestMethod -Uri "https://services.leadconnectorhq.com/hooks/<YOUR_LOCATION_ID>/webhook-trigger/<YOUR_WEBHOOK_ID>" -Method POST -ContentType "application/json" -Body '{"event":"call_ended","call":{"call_id":"test_001","agent_name":"AUTOMANTICS","collected_dynamic_variables":{"first_name":"Test","last_name":"User","phone":"+15551234567","email":"test@example.com","address":"123 Main St, City, State, 12345","service_type":"Emergency Repair","issue_description":"Test issue description","is_emergency":"true"},"call_status":"ended","duration_ms":120000}}'
```

### Curl
```bash
curl -X POST "https://services.leadconnectorhq.com/hooks/<YOUR_LOCATION_ID>/webhook-trigger/<YOUR_WEBHOOK_ID>" -H "Content-Type: application/json" -d '{"event":"call_ended","call":{"call_id":"test_001","agent_name":"AUTOMANTICS","collected_dynamic_variables":{"first_name":"Test","last_name":"User","phone":"+15551234567","email":"test@example.com","address":"123 Main St, City, State, 12345","service_type":"Emergency Repair","issue_description":"Test issue description","is_emergency":"true"},"call_status":"ended","duration_ms":120000}}'
```

---

## Service Types
- Emergency Repair
- Spring Replacement
- Panel Replacement
- Opener Installation
- Maintenance
- Other

---

## Custom Fields Used
- Service Type
- Issue Description
- Is Emergency
- Call Recording URL
- Call Duration

---

## Tags Used
| Tag | Added By | Purpose |
|-----|----------|---------|
| `retell-call` | Workflow 1 | Marks contact as created from Retell AI call, triggers Workflow 2 |
| `review-requested` | Workflow 3 | Marks that initial review request email was sent |
| `reviewed` | Manual/External | Added when customer leaves a review, triggers reminder email in Workflow 3 |

---

## Pipeline Configuration
| Pipeline | Stage | Description |
|----------|-------|-------------|
| Voice Lead Pipeline | New Call | Initial stage when opportunity is created (Workflow 2) |
| Voice Lead Pipeline | Job Completed | Triggers review request workflow (Workflow 3) |

---

## Workflow Chain Summary
```
[Retell AI Call Ends]
        â†“
[Webhook POST to GHL]
        â†“
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚ WORKFLOW 1: Retell Webhook Receiver                         â”‚
â”‚ â€¢ Creates/updates contact with call data                    â”‚
â”‚ â€¢ Assigns to "Ghl Automantics"                              â”‚
â”‚ â€¢ Removes tag: retell-call (ensures re-trigger for dupes)   â”‚
â”‚ â€¢ Adds tag: retell-call                                     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
        â†“ (tag triggers)
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚ WORKFLOW 2: New Retell Lead Alert                           â”‚
â”‚ â€¢ Sends notification: "ðŸ”” New Call from {{contact.name}} - {{contact.service_type}}" â”‚
â”‚ â€¢ Creates opportunity in Voice Lead Pipeline â†’ New Call     â”‚
â”‚ â€¢ If emergency â†’ Sends "ðŸš¨ðŸš¨ EMERGENCY" alert              â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
        â†“ (pipeline stage change to Job Completed)
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚ WORKFLOW 3: Auto Review Request                             â”‚
â”‚ â€¢ Waits 1 minute                                            â”‚
â”‚ â€¢ Sends review request email                                â”‚
â”‚ â€¢ Adds tag: review-requested                                â”‚
â”‚ â€¢ Waits 2 days                                              â”‚
â”‚ â€¢ If "reviewed" tag â†’ END (already reviewed)                â”‚
â”‚ â€¢ If NO "reviewed" tag â†’ Sends reminder email               â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

---

## Notes
- Workflow 1 triggers Workflow 2 via the `retell-call` tag
- Workflow 1 removes the `retell-call` tag before re-adding it to ensure Workflow 2 fires even for existing/duplicate contacts
- Emergency calls (`is_emergency: "true"`) get an extra internal notification with subject "ðŸš¨ðŸš¨ EMERGENCY"
- When pipeline stage changes to "Job Completed", Workflow 3 sends automated review request emails
- Reminder emails are sent 2 days later only if the `reviewed` tag is NOT present (customer hasn't reviewed yet)
- Duplicate opportunities are allowed so repeat customers get separate pipeline tracking per call
- **TODO:** Replace review link placeholder `https://g.page/r/YOUR_BUSINESS_LINK` with actual Google Business review link

