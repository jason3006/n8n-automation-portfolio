# YouTube Video Creator

A scheduled pipeline that takes video ideas from a sheet, generates scene prompts, renders the video via an API, uploads it to YouTube, and tracks production status.

---

## The problem

Short-form video channels live or die on consistency, but each video is a chain of small production steps: script beats, image prompts, voice, music, render, upload, metadata. Done manually, the chain breaks whenever the creator is busy, and status tracking lives in someone's head.

---

## How it works

```
Schedule Trigger → read next idea from Google Sheets
    ↓
LLM chain + structured parser → scenes
    (voiceText + image_prompt per scene)
    ↓
Get music/intro from sheet → JSON2Video render request
    ↓
Wait → poll render status ── not done → wait and poll again
    ├── error → log status in sheet
    └── done → download video → upload to YouTube
               → mark sheet rows: final output, publishing status
```

---

## Design notes

### The sheet is the production board

Ideas, captions, music, render output and publishing status all live as columns. The workflow updates status at each stage, so a failed render is a visible row, not a silently missing video.

### Scenes are structured data

The LLM must return voice text and image prompt pairs through a structured parser. The render API receives clean variables instead of parsing prose.

### Polling with a wait loop

Rendering is asynchronous, so the workflow waits and re-checks status, with an explicit error branch that logs to the sheet instead of dying quietly.

---

## Who this helps / business benefit

For a creator or content business, this turns a sheet of ideas into published videos on a schedule, keeping a channel active between bigger productions. The status tracking means one person can oversee a pipeline that would otherwise need constant manual checking.

---

## Stack

n8n · Schedule Trigger · OpenAI (gpt-4o) · JSON2Video API · Google Sheets · YouTube upload

## Files

- `workflow.json` — full export, credentials by reference, IDs and
  personal details removed

---

## Note

Requires JSON2Video and YouTube credentials, your own template/voice IDs, and a content sheet in the expected columns. Render and model costs apply per video, and output quality depends on the ideas and prompts fed in; review before publishing publicly. Respect platform rules on automated/AI content disclosure.
