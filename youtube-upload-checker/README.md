# YouTube Upload Checker

Polls a channel every 30 minutes, tracks each video's privacy status in Sheets, and posts to Slack when a video is ready to set up or newly published.

---

## The problem

On a channel with uploads, scheduling and publishing handled by different people or tools, "is it live yet?" becomes a recurring manual check. Videos sit unlisted waiting for setup, or go public with nobody told to promote them.

---

## How it works

```
Schedule Trigger (every 30 minutes)
    ↓
YouTube API: channel → uploads playlist → playlist items
    ↓
Split out videos → uploaded in the last 30 minutes?
    ↓
Compare with tracking sheet → update status row
    ↓
Slack: "ready to set up" or "published, ready to promote"
       with a Studio edit link
```

---

## Design notes

### State lives in the sheet

The workflow compares what YouTube reports now against what the tracking sheet recorded before, and only alerts on change. Without stored state, a 30-minute poll would spam Slack with the same video all day.

### Two different alerts for two different moments

A fresh upload needs setup; a newly public video needs promotion. Separate Slack messages with the Studio link mean the right person gets the right prompt.

### API polling instead of scraping

It uses the YouTube Data API playlist endpoints, so status comes from the source of truth rather than a page scrape that breaks on redesign.

---

## Who this helps / business benefit

For a creator or a small media team, nothing sits unpublished by accident and promotion starts when the video actually goes live, not when someone remembers to check. The sheet doubles as a simple publishing log across the channel.

---

## Stack

n8n · Schedule Trigger · YouTube Data API v3 · Google Sheets · Slack

## Files

- `workflow.json` — full export, credentials by reference, IDs and
  personal details removed

---

## Note

Needs YouTube/Google OAuth, a tracking sheet and a Slack channel mapped after import. Polling every 30 minutes uses API quota; very large channels may need a longer interval or pagination.
