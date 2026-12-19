# Personal Assistant Agent That Makes Phone Calls

A Telegram assistant that routes requests to specialist sub-agents for calendar, email and outbound phone calls, with a contacts sheet and a company knowledge base.

---

## The problem

A personal assistant's work is mostly routing: check the calendar, send that email, call this person and ask one question. Each task is small, but each needs context, contacts and follow-through. A single do-everything prompt handles this badly; delegation handles it well.

---

## How it works

```
Telegram message (text or voice → transcribed)
    ↓
Personal Assistant agent (buffer memory)
    ├── Knowledge Base tool (Pinecone vector store)
    ├── Contacts Data tool (Google Sheets)
    ├── Calendar Agent sub-workflow
    ├── Email Agent sub-workflow
    └── Phone Call Agent sub-workflow
          (name, number, purpose, instructions, tone)
    ↓
Reply on Telegram (with typing indicator)
```

---

## Design notes

### The assistant delegates; it does not execute

The system prompt makes the main agent a router that passes complete instructions to specialist sub-workflows. Calendar logic, email logic and call logic stay in their own workflows, testable in isolation.

### Calls are structured briefs

The phone-call tool takes first name, number, purpose, instructions, tone and a fallback response. A call placed by an agent needs a brief, not a vibe.

### Contacts and knowledge are tools, not prompt stuffing

Contact lookup hits a Sheets database and company questions hit a Pinecone knowledge base, so both can grow without bloating the system prompt.

---

## Who this helps / business benefit

For a busy founder or professional, this puts calendar, email and routine outbound calls behind one chat thread, including voice notes. The time saved is not any single task; it is the context-switching between apps for dozens of small ones.

---

## Stack

n8n · Telegram · OpenAI (chat, transcription, embeddings) · Pinecone · Google Sheets · sub-workflows

## Files

- `workflow.json` — full export, credentials by reference, IDs and
  personal details removed

---

## Note

The calendar, email and phone-call sub-workflows are separate workflows and are not included in this export; they must be built/imported and linked. Outbound AI calls must follow local consent and disclosure rules. Requires Telegram, OpenAI, Pinecone and Sheets credentials.
