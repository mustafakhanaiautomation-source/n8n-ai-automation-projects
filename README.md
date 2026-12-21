# AI Automation Projects by Mustafa Khan

Hands on AI agents and automations built with n8n. Each file is an n8n workflow export. Credentials, sheet IDs and folder IDs have been removed. Import a file in n8n, then connect your own accounts.

## Workflows

| File | What it does |
|---|---|
| ai-client-acquisition-gmail.json | Qualifies business leads from a Google Sheet, writes personalised emails with AI, sends with safe limits and keeps a suppression list |
| website-ai-chatbot-agent.json | Website chat agent that answers visitor questions and captures leads |
| youtube-upload-agent.json | Scheduled YouTube uploads from Google Drive folders with a daily limit |
| ai-clip-namer-groq-vision.json | Reads a frame from each video clip with a vision model and writes an honest title |
| restaurant-ai-whatsapp-and-calls.json | Restaurant order agent for WhatsApp text and voice messages plus phone calls through Vapi, saving orders to Google Sheets |
| error-alert-workflow.json | Sends an email when another workflow fails |

## Setup and security
- Connect your own accounts and replace every placeholder before activating
- Website chatbot: set Allowed Origins to your website address
- Vapi webhook: create a Header Auth credential and send the same header from Vapi
- Error alerts: import error-alert-workflow.json, then select it as the Error Workflow in the settings of each workflow

## Security
See [SECURITY.md](SECURITY.md) for production hardening steps covering n8n credentials, website chat, Vapi webhooks, WhatsApp, data retention, and repository hygiene. Workflow exports do not configure live account secrets or infrastructure settings.

## Tools
n8n, Groq, Gmail, Google Sheets, Google Drive, YouTube API, WhatsApp Cloud API, Vapi, ElevenLabs

## Contact
mustafakhan.aiautomation@gmail.com
