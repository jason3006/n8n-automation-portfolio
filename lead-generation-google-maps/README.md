# Lead Generation Using Google Maps

Ask a chat agent for businesses in a place and niche; it searches Google Maps data, structures the contacts, and appends them to a lead sheet.

---

## The problem

Building a local prospect list by hand means searching Maps, opening each listing, and copying name, phone, address, website and hours into a sheet. It is slow enough that outreach lists stay small, and copy errors creep into phone numbers.

---

## How it works

```
Chat request ("dentists in Ikeja")
    ↓
AI Agent → Map Checker tool (Serper Google Maps API:
           query, coordinates, page)
    ↓
Agent returns structured JSON contacts
    ↓
Code node extracts and parses the JSON array
    ↓
Append rows to Google Sheets (name, phone, website,
address, opening hours)
```

---

## Design notes

### The agent drives the search, code cleans the output

The model decides queries and pagination through a tool, but a JavaScript node extracts the JSON array from its reply before anything reaches the sheet. Model prose never lands in a phone column.

### Pagination is a parameter, not an afterthought

The Maps tool takes a page index, so a search can go past the first screen of results instead of only ever returning the same top listings.

### Memory for refining a search

Chat memory lets follow-ups like "same, but only ones with websites" build on the previous request.

---

## Who this helps / business benefit

For an agency, freelancer or local sales team, this turns an afternoon of manual list-building into a conversation, producing a call-ready sheet of businesses with phone numbers and hours. It is the top of an outreach pipeline: more, cleaner prospects for the same effort.

---

## Stack

n8n · AI Agent · OpenAI (GPT-5) · Serper Google Maps API · JavaScript · Google Sheets

## Files

- `workflow.json` — full export, credentials by reference, IDs and
  personal details removed

---

## Note

Requires a Serper API key (entered as a header credential, never hardcode it) plus OpenAI and Sheets credentials. Respect the data provider's terms and local rules on cold outreach; verify numbers before calling, and honour opt-outs.
