# Content Automation Bot (n8n + Google Gemini + Telegram)

An automated n8n workflow that monitors an RSS feed for new blog posts, uses Google Gemini to draft 3 platform-specific social media captions, and sends them to a Telegram channel for human review and approval.

## Workflow Overview
1. **RSS Feed Trigger** — Polls an RSS feed (`https://blog.google/rss/`) every hour to fetch new articles (`title`, `link`, and summary).
2. **Google Gemini (`Message a model`)** — Summarizes the post and generates 3 distinct captions formatted for **LinkedIn**, **X / Twitter**, and **Instagram / Threads**.
3. **Telegram (`Send a text message`)** — Posts the article title, link, and all 3 AI-generated captions into a dedicated approval channel with an approve/revise prompt.

## Prerequisites
- An **n8n** workspace (n8n Cloud or self-hosted)
- A **Google Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey)
- A **Telegram Bot Token** from `@BotFather` and a target channel **Chat ID** (with the bot added as an admin)

## Setup Instructions
1. Download `workflow.json` from this repository.
2. In n8n, create a new workflow, open the **`...`** menu (top right), and click **Import from File** to load `workflow.json`.
3. Open the **Message a model** node and attach your **Google Gemini API** credential.
4. Open the **Send a text message** node, attach your **Telegram Bot** credential, and replace `YOUR_TELEGRAM_CHAT_ID` with your channel's `-100...` Chat ID.
5. Click **Execute** to verify a test post arrives in Telegram, then click **Publish** to run automatically.
