# Restaurant Booking & Support Agent (Bella Vista)

A chat agent for a restaurant that answers questions from a vector knowledge base, takes bookings by email, and escalates to a human when it should.

---

## The problem

Restaurant enquiries arrive at exactly the hours staff are busiest: menu questions, opening times, "can I book for six on Friday?" Answering each one manually is slow; answering none loses bookings. A generic chatbot that invents menu items is worse than both.

---

## How it works

```
Chat message
    ↓
"Rachel" AI Agent (Postgres chat memory)
    ├── PGVector knowledge base → menu / policy answers (RAG)
    ├── Make booking tool → booking email to the restaurant
    └── Human Support tool → escalation email
    ↓
Reply in chat
```

---

## Design notes

### Answers come from retrieval, not the model's imagination

Menu and policy answers are fetched from a Postgres PGVector store with OpenAI embeddings. If it is not in the knowledge base, the agent has nothing to quote, which is the correct failure mode for prices and allergens.

### Booking and escalation are tools with side effects

The agent doesn't just chat about bookings; it calls a Gmail tool to send the booking, and a separate tool to hand over to a human. Keeping those as distinct tools makes the agent's actions auditable in the inbox.

### Memory lives in Postgres

Chat memory is stored in Postgres rather than in-process, so a returning guest's conversation survives restarts.

---

## Who this helps / business benefit

For a restaurant or similar hospitality business, this answers routine questions instantly at peak hours and converts booking intent into an email the team can act on, without paying someone to watch a chat window. Human escalation keeps complaints and edge cases with staff, where they belong.

---

## Stack

n8n · AI Agent · OpenAI (gpt-4.1-mini + embeddings) · Postgres / PGVector · Gmail

## Files

- `workflow.json` — full export, credentials by reference, IDs and
  personal details removed

---

## Note

Needs a populated knowledge base (menu, hours, policies), a Postgres database with pgvector, and the restaurant inbox addresses replaced with your own. Booking emails still need a human to confirm availability; the agent takes the request, it does not hold a table.
