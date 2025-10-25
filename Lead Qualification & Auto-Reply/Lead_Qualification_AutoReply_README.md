# 🧲 Lead Qualification & Auto-Reply — README (n8n Automation)

**Version:** v1.0  
**Workflow Name:** Lead qualification and reply (n8n)

---

## 📌 Purpose
This workflow captures inbound leads from a website form, performs a quick qualification, generates a polished HTML email using an LLM, and sends an automatic reply to the lead. It ensures fast acknowledgment, professional communication, and a lightweight signal of lead intent.

Outcomes:
- Faster response time
- Consistent email quality
- Basic qualification score (e.g., “pricing” keyword = 90)

---

## ⚙️ High-Level Flow (Bullet Format)
1. Webhook receives lead details (`name`, `email`, `message`)
2. Normalize fields and set `status="new-lead"`
3. Score the lead (simple rule: message contains “pricing” → score = 90, else 60)
4. Send details to LLM to generate HTML email response
5. Extract the AI reply and attach it to workflow data
6. Merge score + AI reply into a single payload
7. Send HTML email to the lead via Gmail

---

## 🪜 Step-by-Step Behavior

| Step | What Happens | Why It Matters |
|--------|--------------|----------------|
| **1. Webhook Trigger** | Receives lead JSON payload | Entry point from frontend form |
| **2. Normalize Fields (Set node)** | Enforces clean internal shape | Prevents inconsistent data |
| **3. Score Lead (Code)** | `score=90` if message mentions “pricing”, else `score=60` | First-level qualification |
| **4. LLM Draft Email (OpenAI)** | Generates polished HTML reply | Professional communication |
| **5. Extract AI Reply (Set node)** | Map LLM output → `AI_reply` | Prepares result for email send |
| **6. Merge Branches** | Combine score + reply | One payload for final email |
| **7. Gmail Send** | Sends HTML email to the lead | Finishes auto-response |

---

## 🧪 Data Contract (Payload Shapes)

**Webhook Input**
```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "message": "Could you share pricing and scope?"
}
