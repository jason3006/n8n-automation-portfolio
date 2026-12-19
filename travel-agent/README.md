# Travel Planning Agent

A webhook takes origin, destination and dates; the workflow resolves airport codes, searches flights, stays and activities, and emails a formatted travel plan.

---

## The problem

Planning a trip means the same searches across flights, hotels and activities, then copying options into an email or doc to compare. The information exists; assembling it into one readable plan is the tedious part, especially for someone doing it for clients repeatedly.

---

## How it works

```
Webhook (origin, destination, dates, email)
    ↓
LLM chain + structured parser → airport codes,
validated future dates
    ↓
Activities search (Tavily) → resorts search (SerpApi)
→ flights search (SerpApi / Google Flights)
    ↓
Email agent → subject + HTML plan (structured output)
    ↓
Gmail sends the plan → webhook responds
```

---

## Design notes

### Free text becomes codes before any search runs

Origin and destination are converted to airport codes and dates validated as future dates by a structured LLM step. The flight API gets parameters it can actually use, instead of city names and hopeful date formats.

### Searches are chained, not parallel chaos

Activities, resorts and flights run in sequence into one email agent, which receives all three result sets and writes a single plan with links.

### Subject and body are structured fields

The email agent returns subject and HTML body as separate parsed fields, so the Gmail node never has to guess where the subject ends.

---

## Who this helps / business benefit

For a travel agent or concierge, this produces a first-draft itinerary email in minutes instead of an hour of tab-hopping, ready to personalise before sending. For an individual, it collapses trip research into one form submission and one readable plan.

---

## Stack

n8n · Webhook · OpenAI (gpt-4o) · SerpApi (flights/hotels) · Tavily search · Gmail

## Files

- `workflow.json` — full export, credentials by reference, IDs and
  personal details removed

---

## Note

Prices and availability come from search APIs and change; always verify before booking. Requires SerpApi, Tavily, OpenAI and Gmail credentials, and the webhook path should be set to your own value on import.
