# Resume AI Analyzer

CVs arriving by email are filed to Drive, parsed, scored against a role, and written to a candidate sheet with contact details, skills, history and justification.

---

## The problem

Hiring inboxes fill with PDF CVs. Opening each one, extracting contact details, judging fit and typing a summary into a tracker is hours of screening before a single interview. The judgement still needs a human; the extraction and first-pass sorting do not.

---

## How it works

```
Gmail Trigger (CV email)
    ↓
Upload attachment to Google Drive → download → extract PDF text
    ↓
Information Extractor → name, email, phone (schema-validated)
    ↓
AI Agent → skills, qualifications, job history,
           relevance score 1–10 + justification
    ↓
Code node parses sections → append candidate row to Google Sheets
```

---

## Design notes

### Extraction and evaluation are separate steps

Contact details come from a schema-bound extractor, not from the scoring agent. A phone number should be copied exactly, not summarised; the architecture keeps copying and judging apart.

### A score with a justification, not just a score

The agent must explain its 1–10 relevance score. A bare number invites blind trust; a justification can be disagreed with, which is what a screener actually needs.

### Code parses the agent's sections

A JavaScript node splits the structured evaluation into sheet columns deterministically, instead of asking the model to also be the formatter.

---

## Who this helps / business benefit

For a small company or recruiter, this turns a CV inbox into a sortable candidate table: contact details, skills, score and reasoning per applicant, with the original filed in Drive. Screening time drops from reading every CV to reviewing the top of a ranked list, and no applicant is lost in an inbox thread.

---

## Stack

n8n · Gmail · Google Drive · PDF extraction · OpenAI (gpt-4o) · JavaScript · Google Sheets

## Files

- `workflow.json` — full export, credentials by reference, IDs and
  personal details removed

---

## Note

Scores are a first pass, not a hiring decision, and can carry model bias; review justifications before rejecting anyone. The role criteria in the prompt must be set for your vacancy. Candidate data is personal data, so sheet and Drive access should be restricted. Requires Gmail, Drive, Sheets and OpenAI credentials.
