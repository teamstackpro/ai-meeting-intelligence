# AI Meeting Intelligence

An n8n-based meeting follow-up system that turns recordings or transcripts into structured summaries, decisions, action items, participant emails, and organizer notifications.

The workflow supports English, Modern Standard Arabic, and Egyptian Arabic. It is provided as a portfolio reference and requires your own service accounts, credentials, database structure, testing, and production hardening before deployment.

## What it does

- Accepts supported meeting recordings or text transcripts
- Transcribes with Groq Whisper-large-v3
- Extracts structured summaries, decisions, open questions, and action items with owners and deadlines
- Creates linked Notion tasks and a searchable meeting record per session
- Emails each mapped participant their assigned tasks in the detected meeting language
- Notifies the organizer on Telegram with task and owner information
- Sends follow-up reminders for open action items after 48 hours

## Workflows

| File | Role |
|---|---|
| `01-meeting-pipeline.json` | Main pipeline: intake, transcription, extraction, Notion tasks, personalized emails |
| `02-reminder-cron.json` | Scheduled reminders for open action items |
| `03-fathom-webhook-pipeline.json` | Fathom webhook intake: meetings flow in automatically as they end |

## Stack

n8n, Groq Whisper-large-v3, GPT-4o-mini via OpenRouter, Notion API, Gmail, Telegram, Fathom webhooks.

## Architecture

1. A Google Drive trigger receives a recording or transcript.
2. Audio is transcribed with Groq Whisper.
3. OpenRouter produces structured meeting data.
4. Notion stores the summary and linked action items.
5. Gmail sends each mapped owner their tasks.
6. Telegram sends an organizer notification.
7. A separate scheduled workflow checks for overdue open tasks.

## Import and setup

1. Import the JSONs into n8n.
2. Create your own Google Drive, Groq, OpenRouter, Notion, Gmail, Telegram, and Fathom credentials as required.
3. Replace every `YOUR_*` placeholder with your own non-public configuration.
4. Create Notion databases with properties matching the workflow expressions.
5. Update the sample owner-to-email mapping with your own authorized recipients.
6. Test each workflow in a non-production n8n environment before activation.

## Security

- No live API keys, OAuth tokens, webhook secrets, personal contact details, or workspace IDs are included.
- Keep credentials in n8n credentials or protected environment variables.
- Never commit production secrets or private meeting data.
- Validate webhook signatures and restrict service-account access before production use.

## Attribution

Designed and built by Moamen Elsharkawy, AI Automation Engineer at TeamStack Pro.

Published by TeamStack Pro with the creator's permission.

## License

Copyright © 2026 TeamStack Pro. All rights reserved.

This repository is shared for portfolio review and learning. Copying, redistribution, resale, or production use is not permitted without written permission from TeamStack Pro and the creator.
