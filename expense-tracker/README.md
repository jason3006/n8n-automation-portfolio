# Chat Expense & Income Tracker

Tell a chat agent what you spent or earned in plain language; it extracts the structured record and appends it to a Google Sheet.

---

## The problem

Expense tracking fails at the data-entry step. Opening a spreadsheet, finding the right row and typing amount, date and category is small friction, repeated daily, so people stop. The record is only useful if capturing it is easier than skipping it.

---

## How it works

```
Chat message ("spent 4500 on transport today")
    ↓
AI Agent (with short-term memory) decides it is a record to save
    ↓
Workflow tool → Information Extractor (structured JSON:
    description, cost, date, type)
    ↓
Append row to Google Sheets
```

---

## Design notes

### Conversation in, structure out

The agent handles the messy human phrasing; a separate Information Extractor converts it to typed fields. The sheet never receives free text in a numeric column.

### The save step is a tool, not the agent's job

The agent calls a sub-workflow as a tool to persist the record. That keeps the conversational layer and the storage layer separate, so the storage target can change without rewriting the agent.

### Memory for follow-ups

A window memory lets "add another 2000 for fuel" make sense in context instead of being treated as a brand-new, dateless record.

---

## Who this helps / business benefit

For an individual or freelancer, this removes the main reason expense records have gaps: capture takes one sentence. Over a month that produces a complete-enough ledger to see where money actually goes, price work properly, and hand clean numbers to an accountant instead of reconstructing from bank alerts.

---

## Stack

n8n · AI Agent · OpenAI (gpt-4o-mini) · Information Extractor · Google Sheets

## Files

- `workflow.json` — full export, credentials by reference, IDs and
  personal details removed

---

## Note

The workflow-tool node must be pointed at this workflow (or your copy of the save sub-workflow) after import. Amounts and dates extracted by a model should be spot-checked; this is a capture tool, not accounting software. Requires OpenAI and Google Sheets credentials and your own sheet.
