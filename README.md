# AI Meeting Assistant

AI-powered meeting summarization and action-item extraction workflow built using n8n and OpenAI.

---

# What It Does

This workflow automatically:
- receives meeting transcripts
- generates AI-powered summaries
- extracts action items
- identifies owners/tasks
- suggests next steps
- stores results inside Google Sheets

The goal was to simulate an internal AI productivity workflow for operational teams.

---

# Workflow Architecture

Webhook Intake
↓
OpenAI Meeting Analysis
↓
Google Sheets Storage

---

# Features

- AI-generated meeting summaries
- Action item extraction
- Owner identification
- Suggested next steps
- Automated Google Sheets logging
- Timestamp tracking

---

# Example Workflow

Input transcript:

```json
{
  "transcript": "Team discussed launching the new AI dashboard next Friday..."
}
```

AI automatically:
- summarizes the meeting
- extracts tasks
- identifies owners
- stores notes in Google Sheets

---

# Stack Used

- n8n
- OpenAI
- Google Sheets
- Webhooks

---

# Why I Built This

I wanted to explore AI-powered operational tooling beyond simple chat interfaces.

This project focuses on:
- workflow automation
- productivity tooling
- operational AI systems
- practical business workflows

---

# Future Improvements

- Structured JSON outputs
- Slack integration
- Email follow-up generation
- Google Docs integration
- Calendar integration
- Multi-meeting search dashboard

---

# Screenshots

## Workflow

(Add workflow screenshot here)

## Meeting Notes Sheet

(Add Google Sheets screenshot here)

---

# Author

Zainulla Shariff