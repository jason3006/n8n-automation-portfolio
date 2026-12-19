# AI Inbox Manager

Every incoming email is classified by an LLM into priority, business, administrative, personal, newsletter, notifications or spam, and labelled in Gmail automatically.

---

## The problem

A busy inbox mixes client money, admin, newsletters and noise in one list, sorted only by arrival time. The cost is not reading email; it is scanning everything to find the three messages that matter today.

---

## How it works

```
Gmail Trigger (new email)        Manual run (backfill existing mail)
    ↓                                     ↓
Label Checker (skip already-labelled)   Get emails → Filter
    ↓                                     ↓
AI Agent + Structured Output Parser → { "email_label": "..." }
    ↓
Switch → apply the matching Gmail label
```

---

## Design notes

### Structured output, then a deterministic Switch

The model must return a single label from a fixed set via a structured output parser. The Switch then applies labels mechanically. The model classifies; it never touches the mailbox directly.

### Live path and backfill path

A Gmail trigger labels new mail as it arrives, and a manual path classifies mail already sitting in the inbox. Without the backfill, the system only helps from today forward and the existing mess stays.

### Already-labelled mail is skipped

A label checker filter stops the workflow re-classifying (and re-paying to classify) emails it has already processed.

---

## Who this helps / business benefit

For a founder, freelancer or small team, the inbox becomes triageable at a glance: priority and business mail surface, newsletters and notifications stop competing for attention. That means faster replies to clients and fewer important emails buried under automated noise, with no change to how anyone sends mail.

---

## Stack

n8n · Gmail Trigger / Gmail labels · AI Agent · OpenAI (gpt-4o-mini) · Structured Output Parser

## Files

- `workflow.json` — full export, credentials by reference, IDs and
  personal details removed

---

## Note

Gmail label IDs in the export are placeholders; create the seven labels in your account and map them after import. Classification will occasionally be wrong, so labels are applied rather than mail being deleted or archived away. Requires Gmail and OpenAI credentials.
