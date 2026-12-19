# AI LinkedIn Post Machine

Send a topic or voice note on Telegram; a research agent gathers current material, a strategist chain writes the post, and it publishes to LinkedIn.

---

## The problem

Most professionals know LinkedIn visibility brings clients, and most stop posting because each post needs research, a hook, structure and editing. The idea usually exists; the hour to turn it into a post does not.

---

## How it works

```
Telegram Trigger
    ├── text topic ──────────────┐
    └── voice note → transcribe ─┤
                                 ↓
Research agent (search model): statistics, trends,
expert views, angles for the topic
    ↓
LinkedIn strategist chain: hook, structure, post copy
    ↓
Create post on LinkedIn
```

---

## Design notes

### Research and writing are separate agents

One agent gathers current material with a search-enabled model; a second chain turns research into a post. Mixing both in one prompt produces confident posts with invented statistics.

### Voice notes as input

A spoken idea on Telegram is transcribed and treated the same as a typed topic, so capturing an idea takes seconds wherever it occurs.

### A strategist prompt, not a generic writer

The writing chain is prompted as a LinkedIn content strategist with structure and engagement principles, so output follows a repeatable format instead of whatever the model feels like.

---

## Who this helps / business benefit

For a freelancer, founder or consultant, this converts stray ideas into researched, structured posts with almost no desk time, keeping a profile active enough to generate inbound enquiries. Consistency is the asset; this removes the production excuse.

---

## Stack

n8n · Telegram · OpenAI transcription + search model + chat model · LinkedIn

## Files

- `workflow.json` — full export, credentials by reference, IDs and
  personal details removed

---

## Note

Posts publish directly, so add a human approval step before using it on a real profile, and fact-check statistics the research agent returns. Requires Telegram, OpenAI and LinkedIn credentials.
