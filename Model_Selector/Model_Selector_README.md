# 🧠 Model Selector — README (n8n Multi-Model AI Routing Workflow)

**Workflow Name:** model selector  
**Brand:** Prash Academy AI  
**Purpose:** Dynamically select the most appropriate LLM at runtime and generate a response, with optional Slack output and short-term conversational memory.

---

## 📌 Overview
This workflow allows Prash Academy AI to intelligently respond to incoming chat messages by choosing from multiple LLMs (OpenAI, Anthropic, Google Gemini, Cohere, or OpenRouter/Mistral). It ensures:

- Best model selected per message
- Cost vs reasoning balance
- Short chat memory preservation
- Slack posting only when explicitly commanded by user

This provides control, safety, and flexibility for AI responses.

---

## ⚙️ High-Level Flow (Bullet Format)

1. Receive inbound chat message
2. Run model-selection logic
3. Route request to selected LLM
4. Generate the response via AI Agent
5. (Optional) Post the response to Slack **only if user explicitly requests**
6. Maintain short-term memory for continuity

---

## 🧠 Components & Roles

| Component | Role |
|-----------|------|
| **Chat Trigger** | Entry point for inbound message |
| **Model Selector Node** | Chooses LLM (based on rules or message type) |
| **AI Agent (n8n-native)** | Generates final response |
| **Simple Memory** | Retains last few messages for context |
| **Slack Tool (optional)** | Posts response only if user explicitly says "send / post / slack" |

---

## 🤖 Available Models (Selector Options)

| Provider | Model | Known Strength |
|----------|--------|----------------|
| OpenRouter | mistral-tiny | Fast + cheap |
| Anthropic | Claude (Sonnet) | Deep reasoning |
| Google | Gemini | Google-ecosystem tasks |
| OpenAI | gpt-4.1-mini | Balanced accuracy/speed |
| Cohere | Command/Chat | Structured and safe output |

---

## 🛡️ Slack Safety Policy
**Workflow Rule:**

> Only call Slack if the user explicitly uses words like:  
> **“send”, “post”, “publish”, “Slack”**

Otherwise → the workflow **must NOT** post to Slack.

### Expected Behavior Examples

| User Says | Slack Action |
|-----------|-------------|
| “Post this to Slack: Team update…” | ✅ Slack message sent |
| “Send to Slack: Reminder at 10am” | ✅ Slack message sent |
| “Notify the team” | ❌ No Slack (not explicit) |
| “Summarize this text” | ❌ No Slack |

---

## ✅ Workflow Validity Check

| Category | Status |
|----------|--------|
| Trigger → Selector → AI path | ✅ Correct |
| Slack safeguards | ✅ Correct |
| Memory logic | ✅ Correct |
| Branding | ✅ Updated (Prash Academy AI) |
| LangChain refs removed | ✅ Fully removed |

---

## 🚧 Limitations (Current)

| Limitation | Note |
|------------|------|
| No fallback if model fails | Single-point retry possible |
| No cost ceiling | Could be added later |
| No usage logs | Lacks analytics |

---

## 🚀 Recommended Improvements

| Upgrade | Benefit |
|---------|---------|
| Model fallback chain | Higher reliability |
| Logging (model_used, tokens, latency) | Observability |
| Regex-based Slack detection | Fewer false negatives |
| Token budget limits | Cost control |

---

## 📌 TL;DR (Summary)
The Model Selector workflow dynamically chooses the best AI model, responds with contextual memory, and only posts to Slack if explicitly instructed — giving **safety, flexibility, and cost-control** in an n8n-based chat automation.

---
