# Customer Feedback Sentiment Analysis

A feedback form that sorts itself: sentiment analysis routes praise and complaints down different paths, logs both to Sheets, and emails the customer a reply written for their case.

---

## The problem

Feedback forms collect text. Someone still has to read every submission, decide whether the customer is happy or about to churn, log it somewhere, and reply. Happy customers get a slow generic thank-you; unhappy ones wait longest, which is exactly backwards.

---

## How it works

```
Form submission (name, email, feedback)
    ↓
Sentiment Analysis (OpenAI)
    ├── positive → log to Sheets → LLM writes thank-you → Gmail reply
    └── negative → LLM suggests improvements → log feedback + suggestion
                   → LLM writes apology → Gmail reply
```

---

## Design notes

### Routing on sentiment, not keywords

The branch is decided by a sentiment model, so "great, another two-hour wait" lands on the apology path, not the thank-you path. Keyword matching would get that wrong.

### Negative feedback produces an internal artefact too

The unhappy path doesn't just apologise. It generates a concrete improvement suggestion and stores it next to the feedback in Sheets, so complaints accumulate as a fix-list instead of evaporating after the apology email.

### Two different emails, written per case

Positive and negative replies are separate LLM chains with separate prompts and subjects. The customer gets a response that references what they actually said, sent while the experience is still fresh.

---

## Who this helps / business benefit

For a small business or agency, this closes the feedback loop the same day instead of whenever someone checks the form. Happy customers feel heard and are warmer for reviews and repeat work; unhappy customers get a fast, specific apology, which is often the difference between a fixed relationship and a public complaint. The Sheets log also turns scattered feedback into a trend you can actually review.

---

## Stack

n8n · n8n Form Trigger · OpenAI (gpt-4.1-mini) · Google Sheets · Gmail

## Files

- `workflow.json` — full export, credentials by reference, IDs and
  personal details removed

---

## Note

Prompts contain placeholder company/name fields to replace before use. Sentiment routing is only as good as the model on sarcasm and mixed feedback, so a human should still review the negative tab. Requires OpenAI, Google Sheets and Gmail credentials, plus your own sheet.
