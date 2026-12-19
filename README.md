# n8n Automation Portfolio

**Jason Emefiele** — Computer Engineering graduate building workflow
automation in n8n.

I build systems that connect APIs, move data between services, and run
without supervision. Most of what I've learned has come from things
breaking in ways that didn't throw an error.

Each project below includes what it does, how it's built, who it helps,
and, the part I think matters most, the design decisions behind it.

📍 Calabar, Nigeria · Open to remote (WAT / UTC+1)
📧 jasonemefiele22@gmail.com · [LinkedIn](https://linkedin.com/in/jason-emefiele)

---

## Business operations

### [AI Invoice Processing Pipeline](./invoice-processing)
Watches an inbox for PDF attachments, classifies whether each is actually
an invoice before extracting anything, pulls structured data, and files it
in Notion with a link back to the stored document.

**Stack:** n8n · Gmail · Google Drive · OpenAI · Notion

**Design decision worth naming:** a cheap classifier gate runs before the
expensive extraction, because a model asked to extract invoice fields from
a newsletter will invent plausible ones.

---

### [AI Inbox Manager](./inbox-manager)
Classifies incoming Gmail into seven categories with a structured-output LLM and applies labels automatically, with a backfill path for existing mail.

**Stack:** n8n · Gmail Trigger / Gmail labels · AI Agent · OpenAI (gpt-4o-mini) · Structured Output Parser

**Who it helps:** founders and small teams whose important client mail drowns in newsletters and notifications.

---

### [Resume AI Analyzer](./resume-ai-analyzer)
Files emailed CVs to Drive, extracts contact details with a schema, scores fit 1–10 with justification, and builds a candidate sheet.

**Stack:** n8n · Gmail · Google Drive · PDF extraction · OpenAI (gpt-4o) · JavaScript · Google Sheets

**Who it helps:** small companies and recruiters screening CVs by hand from an inbox.

---

## Customer experience

### [Customer Feedback Sentiment Analysis](./customer-feedback-sentiment-analysis)
Routes form feedback by sentiment: praise gets logged and thanked, complaints get an improvement suggestion, a log entry and an apology email.

**Stack:** n8n · n8n Form Trigger · OpenAI (gpt-4.1-mini) · Google Sheets · Gmail

**Who it helps:** small businesses that collect feedback but reply too slowly, especially to unhappy customers.

---

### [Restaurant Booking & Support Agent (Bella Vista)](./restaurant-booking-support-agent)
Chat agent that answers restaurant questions from a PGVector knowledge base, emails bookings to the team, and escalates to a human when needed.

**Stack:** n8n · AI Agent · OpenAI (gpt-4.1-mini + embeddings) · Postgres / PGVector · Gmail

**Who it helps:** restaurants and hospitality businesses losing bookings to unanswered messages at peak hours.

---

## Content & marketing

### [Business Ideas Research Agent](./business-ideas-agent)
Mines Reddit for recurring problems and turns them into structured
business ideas. Runs scheduled across fixed communities, and on demand
against any subreddit and keyword.

**Stack:** n8n · Reddit API · OpenAI · Google Sheets · Gmail

**Design decision worth naming:** posts are normalised down to title and
body before merging, then sent as one batched LLM call rather than one per
post, cheaper, and the model can see repetition across communities.

---

### [YouTube Upload Checker](./youtube-upload-checker)
Polls YouTube every 30 minutes, tracks video status in Sheets, and alerts Slack when a video needs setup or has just published.

**Stack:** n8n · Schedule Trigger · YouTube Data API v3 · Google Sheets · Slack

**Who it helps:** creators and media teams who lose time checking whether uploads are live.

---

### [Lead Generation Using Google Maps](./lead-generation-google-maps)
Chat-driven Google Maps lead search that returns structured business contacts and appends them to a prospect sheet.

**Stack:** n8n · AI Agent · OpenAI (GPT-5) · Serper Google Maps API · JavaScript · Google Sheets

**Who it helps:** agencies and sales teams building local prospect lists by hand.

---

### [YouTube Video Creator](./youtube-video-creator)
Scheduled pipeline from sheet idea to rendered, uploaded YouTube video, with production status tracked at every stage.

**Stack:** n8n · Schedule Trigger · OpenAI (gpt-4o) · JSON2Video API · Google Sheets · YouTube upload

**Who it helps:** creators and content teams who need consistent output without manual production steps.

---

### [AI LinkedIn Post Machine](./ai-linkedin-post-machine)
Telegram topic or voice note in, researched and structured LinkedIn post out, published automatically.

**Stack:** n8n · Telegram · OpenAI transcription + search model + chat model · LinkedIn

**Who it helps:** professionals who know they should post but never find the hour.

---

## Finance & analysis

### [Multi-Timeframe Trading Workflow](./trading-workflow)
Pulls market data across four timeframes from a REST API, routes it
through an AI agent for analysis, and executes via a broker API with
OAuth session handling, duplicate-position checks and risk-based
position sizing written in JavaScript.

**Stack:** n8n · Twelve Data API · Capital.com REST API · Anthropic
Claude via OpenRouter · JavaScript

**What it taught me:** four separate bugs that produced wrong results
without ever throwing an error. Write-up in the project README.

---

### [Real Estate Investment Analyst](./real-estate-analyst)
Pulls property listings matching search criteria, runs full investment
maths on each, mortgage, tax, insurance, maintenance, cap rate,
cash-on-cash ROI, and emails a ranked report.

**Stack:** n8n · Zillow API · OpenAI · Google Sheets · Gmail · JavaScript

**Design decision worth naming:** every number is calculated in code, not
by the model. The model ranks and writes; it never computes anything
load-bearing.

---

## Personal productivity

### [Chat Expense & Income Tracker](./expense-tracker)
Log expenses and income by chatting in plain language; an agent extracts description, cost, date and type into Google Sheets.

**Stack:** n8n · AI Agent · OpenAI (gpt-4o-mini) · Information Extractor · Google Sheets

**Who it helps:** freelancers and individuals whose expense tracking dies at the data-entry step.

---

### [Telegram Nutritionist AI Agent](./telegram-nutritionist-agent)
Telegram agent that estimates calories/macros from food photos, logs meals to Sheets, and coaches against a goal using meal history.

**Stack:** n8n · Telegram · OpenAI vision + transcription + agents (gpt-4o, o3-mini) · Cloudinary · Google Drive · Google Sheets

**Who it helps:** individuals who quit calorie tracking because manual entry is too slow.

---

### [Travel Planning Agent](./travel-agent)
Webhook-to-email travel planner: airport codes, flights, stays and activities assembled into one HTML itinerary.

**Stack:** n8n · Webhook · OpenAI (gpt-4o) · SerpApi (flights/hotels) · Tavily search · Gmail

**Who it helps:** travel agents and busy individuals who assemble itineraries by hand.

---

### [Personal Assistant Agent That Makes Phone Calls](./personal-assistant-phone-calls)
Telegram assistant that delegates to calendar, email and phone-call sub-agents, with contacts and a vector knowledge base as tools.

**Stack:** n8n · Telegram · OpenAI (chat, transcription, embeddings) · Pinecone · Google Sheets · sub-workflows

**Who it helps:** busy professionals drowning in small routing tasks across apps.

---

## Background

Completed 100+ guided builds in n8n covering AI agents, RAG pipelines,
voice agents, document processing, API integration and workflow
orchestration.

Certified in n8n AI Agents & Automations, and in Prompt Engineering for
Large Language Models.

Two industrial internships in IT infrastructure and cybersecurity —
security alert triage across a 200+ endpoint network at Lafarge Africa,
and IT support for 100+ staff at Flour Mills of Nigeria.

---

## A note on the workflow files

Every exported JSON in this repository has been stripped of credentials.
Where a workflow needs an API key, the node references a credential by
name rather than value. Sheet, document, channel and label IDs are
placeholders to replace with your own after import.
