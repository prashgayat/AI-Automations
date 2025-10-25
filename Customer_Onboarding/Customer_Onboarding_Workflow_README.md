# 🧑‍💼 Customer Onboarding Workflow — README (n8n Automation)

**Version:** v1.0  
**Workflow Name:** Customer Onboarding Workflow (n8n)

---

## 📌 Purpose
This workflow automates customer onboarding immediately after a new signup occurs. It captures user details, validates email input, stores the record in a database, sends onboarding emails, notifies internal teams, and schedules an automatic Day-1 follow-up email.

The goal is to eliminate manual onboarding work, ensure every customer is acknowledged instantly, and maintain internal visibility throughout the onboarding process.

---

## ⚙️ High-Level Flow (Bullet Format)
1. Receive signup via Webhook (name, email, company)
2. Validate email format (simple “@” check)
3. If email is valid:
   - 3a. Insert record into MySQL database
   - 3b. Send Welcome Email to the customer
   - 3c. Send Slack notification to internal team
   - 3d. Wait for 1 Day
   - 3e. Send Follow-up Email to customer
   - 3f. Send Slack confirmation for follow-up
4. If email is invalid:
   - Send Slack alert only (no DB entry, no email)

---

## 🪜 Step-by-Step Behavior

| Step | What Happens | Why It Matters |
|--------|--------------|----------------|
| **1. Webhook Trigger** | Receives `name`, `email`, `company` from frontend signup | Connects website → automation |
| **2. IF Email Validation** | Checks if email contains “@” | Rejects junk signups early |
| **3. MySQL Insert** | Saves customer record into DB | Creates onboarding history |
| **4. Welcome Email (Immediate)** | Sends personalized welcome message via Gmail | Positive start and quick engagement |
| **5. Slack: New Signup Alert** | Notifies team in `#alerts` channel | Real-time visibility |
| **6. Wait (1 Day)** | Pauses workflow for nurturing | Enables drip onboarding |
| **7. Follow-up Email** | Sends “How is it going so far?” email | Improves activation and trust |
| **8. Slack: Follow-up Confirmation** | Logs follow-up success | Team stays informed |
| **Else Path** | Slack alert only | Prevents polluting database with invalid entries |

---

## 🧩 Node Role Summary

| Node | Purpose |
|--------|---------|
| **Webhook** | Entry point for signup data |
| **If (Email Check)** | Blocks invalid input |
| **MySQL Insert** | Stores customer in database |
| **Gmail (Welcome Email)** | Sends immediate onboarding email |
| **Slack (Signup Alert)** | Notifies internal team |
| **Wait (1 Day)** | Controls drip timing |
| **Gmail (Follow-up Email)** | Sends Day-1 follow-up |
| **Slack (Follow-up Log)** | Logs internal confirmation |
| **Slack (Else Path)** | Alerts team for invalid signups |

---

## ✅ System Behavior (Pass vs Fail Paths)

| Condition | System Response |
|-----------|----------------|
| **Valid Email** | Full onboarding sequence runs |
| **Invalid Email** | Only Slack alert is sent (no DB write, no emails) |

---

## 📌 Real-World Use Cases
- SaaS signup onboarding
- Course/cohort onboarding
- Free-trial → activation sequence
- Agency lead → client onboarding flow

---

## 🚧 Current Limitations (Honest View)

| Limitation | Impact |
|------------|--------|
| No duplicate email check | Same user may be inserted twice |
| No webhook response body | API caller gets no JSON response |
| No CRM sync | Data lives only in DB |
| Only 1 follow-up | Short nurturing cycle |

---

## 🚀 Recommended Enhancements (Future Improvements)

| Enhancement | Benefit |
|------------|---------|
| Add duplicate check | Clean database |
| Add Webhook → `200 OK` JSON response | Better integration hygiene |
| Sync to CRM (HubSpot/Notion) | Centralized lifecycle view |
| Day-1, Day-3, Day-7 drip | Higher activation |
| Add error handler branch | Fewer silent failures |

---

## 🧾 TL;DR (1-Line Summary)
**This n8n workflow handles signup → validation → DB save → welcome email → internal alert → follow-up, ensuring fast onboarding with zero manual work.**

---
