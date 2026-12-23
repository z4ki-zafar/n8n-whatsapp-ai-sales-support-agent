# n8n-whatsapp-ai-sales-support-agent
White label n8n AI Sales &amp; Support Agent with Supabase RAG, Google Sheets CRM, Lead Qualification &amp; Bot Pause Human Handoff.

WhatsApp AI Sales & Support Agent (n8n)
An AI agent that answers customer questions from your own documents, qualifies leads, and hands the chat to a human when it doesn’t know the answer.
What it does
Answers from a knowledge base (Supabase `pgvector` RAG) instead of guessing prices or policies
Replies in English, Urdu or Roman Urdu
Tags leads as Hot, Warm, Cold or Support in a Google Sheets CRM
Human handoff: emails the owner and pauses the bot for that customer
Easy to customize: business name, hours and tone are edited in a Google Sheet
How it works
```mermaid
flowchart LR
    A[Message] --> B{Bot paused?}
    B -- Yes --> C[Human replies]
    B -- No --> D[AI Agent + Knowledge Base]
    D --> E[Update CRM]
    E --> F{Needs human?}
    F -- Yes --> G[Log + email owner]
    G --> H[Reply]
    F -- No --> H
```
Stack: n8n, Google Gemini, Supabase, Google Sheets, Gmail. Channels: WhatsApp Cloud API, Telegram or n8n chat.
Setup
Import `wa-ai-sales-support-agent.json` into n8n.
Connect Gemini, Supabase, Google Sheets and Gmail credentials. Supabase needs a `documents` table and a `match_documents` function using `vector(3072)`.
Create a sheet named `WA AI Sales System` with these tabs:
`Config`: Business Name, Owner Email, Business Hours, Tone
`Contacts`: Phone, Name, Bot_Status, Last_Message, Last_Seen, Lead_Tier
`Escalations`: Timestamp, Phone, Name, Message, Status
Turn on Always Output Data in the `Lookup Contact` node.
For a live channel, replace the simulator trigger and reply nodes with WhatsApp or Telegram nodes, then publish.
To turn the bot back on for a customer, set `Bot_Status` to `ACTIVE`.
---
Built by Zaki Zafar, AI Automation & n8n Workflows
