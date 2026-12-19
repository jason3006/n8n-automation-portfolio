# Telegram Nutritionist AI Agent

Send a food photo or voice note on Telegram; the agent estimates calories and macros, logs the meal, tracks it against your goal, and coaches from your history.

---

## The problem

Calorie tracking usually means searching a food database and typing portions, which is why most people quit within a week. The information is in the photo of the meal; the friction is transcribing it.

---

## How it works

```
Telegram Trigger
    ├── photo → download → Cloudinary URL → vision model
    │           estimates items, calories (low–high), macros
    │           → save meal to Sheets → check goal → coach reply
    ├── voice → transcribe → nutrition agent answers using
    │           last 7 days of meal history + calorie goal
    └── text  → nutrition agent with history and goal context
```

---

## Design notes

### Estimates are ranges, then averaged for the log

The vision prompt returns low/high calorie estimates per meal. The sheet stores the midpoint, but the range acknowledges what photo-based estimation actually is: an approximation, not a measurement.

### History is part of the answer

Text and voice questions are answered with the last seven days of logged meals and the user's goal in context, so "can I have this?" gets an answer about their week, not generic nutrition advice.

### Three input modes, one log

Photo, voice and text all converge on the same Sheets record, so the habit survives whichever input is easiest at that meal.

---

## Who this helps / business benefit

For an individual, this makes food logging a photo instead of a form, which is the difference between tracking for a week and tracking for months. For a coach or wellness business, the same pattern gives clients a low-friction logging channel with structured data behind it.

---

## Stack

n8n · Telegram · OpenAI vision + transcription + agents (gpt-4o, o3-mini) · Cloudinary · Google Drive · Google Sheets

## Files

- `workflow.json` — full export, credentials by reference, IDs and
  personal details removed

---

## Note

Calorie and macro figures are model estimates from photos and will be wrong in detail; not medical or dietetic advice. The export ships without credentials attached, so Telegram, OpenAI, Drive and Sheets must be connected after import, and the Cloudinary cloud name/preset replaced with your own.
