# AI-Powered Customer Support Automation for n8n

An intelligent customer support workflow built with n8n, Telegram, and AI that automatically classifies tickets, calculates SLA deadlines, generates customer replies, and routes issues to the correct support team in real-time.

Unlike traditional bots that rely on keyword matching or static FAQ menus, this workflow uses AI to understand customer intent, urgency, sentiment, and context before taking action.

---

# Features

- AI ticket classification
- Automatic SLA calculation
- Smart priority scoring
- Team-based ticket routing
- AI-generated customer replies
- Telegram support bot integration
- Internal support team notifications
- Sentiment analysis
- Language detection
- Entity extraction
- Feedback handling
- Command support
- Retry and fallback handling

---

# How It Works

The workflow listens for incoming Telegram messages and automatically decides how each message should be processed.

Supported message types:

- Support requests
- Feedback messages
- Telegram bot commands

---

# Workflow Pipeline

```text
Telegram Trigger
      ↓
Message Processing
      ↓
Route by Message Type
  ├── Commands
  ├── Feedback
  └── Support Ticket
            ↓
      AI Classification
            ↓
      SLA & Priority Engine
            ↓
      Team Assignment
            ↓
      AI Response Generator
            ↓
   ├── Customer Reply
   ├── Internal Team Alert
   └── Ticket Logging
```

---

# AI Ticket Classification

The workflow uses AI to analyze customer messages instead of relying on keyword-based routing.

The classifier detects:

- Category
- Urgency
- Sentiment
- Human escalation requirement
- Product mentions
- Error details
- Message language

---

# Classification Output Example

```json
{
  "category": "billing",
  "urgency": "high",
  "sentiment": "angry",
  "requires_human": true,
  "summary": "Customer reports duplicate payment issue",
  "extracted_product": "Premium Subscription",
  "extracted_error": "Double charge",
  "language": "en"
}
```

---

# Supported Ticket Categories

| Category | Description |
|----------|-------------|
| billing | Payment and refund issues |
| technical | Technical support problems |
| bug_report | Software bugs and crashes |
| complaint | Customer complaints |
| account | Login or account issues |
| feature_request | Product suggestions |
| general_inquiry | General support questions |

---

# SLA Matrix

Each ticket receives a dynamic SLA deadline based on category and urgency level.

| Category | Critical | High | Medium | Low |
|----------|----------|------|--------|-----|
| Billing | 30 min | 1 hr | 4 hr | 8 hr |
| Technical | 15 min | 30 min | 2 hr | 8 hr |
| Bug Report | 15 min | 30 min | 2 hr | 8 hr |
| Complaint | 30 min | 1 hr | 4 hr | 8 hr |
| Account | 30 min | 1 hr | 4 hr | 8 hr |
| Feature Request | 2 hr | 4 hr | 8 hr | 24 hr |
| General Inquiry | 1 hr | 2 hr | 8 hr | 24 hr |

---

# Priority Scoring System

The workflow calculates a numeric priority score between 0–100.

### Base Scores

- Critical → 100
- High → 75
- Medium → 50
- Low → 25

### Sentiment Modifiers

- Angry → +20
- Frustrated → +10

Example:

A high-urgency angry customer ticket receives a score of 95.

---

# Team Assignment Logic

| Ticket Type | Assigned Team |
|-------------|---------------|
| billing | finance_team |
| technical | tech_support_l2 |
| bug_report | engineering |
| complaint | customer_success |
| account | account_management |
| feature_request | product_team |
| general_inquiry | support_l1 |

---

# Telegram Commands

Supported commands:

```text
/start
/help
/status
/feedback
```

Commands bypass the AI pipeline and receive instant system responses.

---

# Tech Stack

- n8n
- Telegram Bot API
- Groq API
- JavaScript
- HTTP Request Nodes
- Switch Nodes
- Regex Parsing
- AI Prompt Engineering

---

# AI Architecture

This workflow uses two separate AI stages.

## 1. Ticket Classification

Purpose:
- Detect intent
- Analyze urgency
- Extract structured information

Settings:
- Temperature: 0.1
- Structured JSON output

---

## 2. Response Generation

Purpose:
- Generate natural customer replies
- Match customer tone and language
- Provide empathetic responses

Settings:
- Temperature: 0.6

---

# Included Automation Logic

## Message Parser

Extracts:

- URLs
- Emails
- Phone numbers
- Message length
- Command type

---

## Internal Team Notifications

When a support ticket is processed, the workflow automatically sends an internal Telegram alert containing:

- Ticket category
- Priority score
- SLA deadline
- Customer message
- AI-generated response
- Sentiment analysis

---

# Setup Guide

## Step 1 — Configure API Keys

Open the workflow JSON file and replace:

```text
YOUR_GROQ_KEY_HERE
```

with your Groq API key.

Replace:

```text
YOUR_CHAT_ID_HERE
```

with your Telegram chat ID for internal alerts.

---

## Step 2 — Import Workflow

Import `workflow.json` into n8n.

---

## Step 3 — Configure Telegram Credentials

Open all Telegram nodes and attach your Telegram bot credentials.

Required nodes:
- Customer Reply Node
- Internal Alert Node
- Command Response Node

---

## Step 4 — Execute Workflow

Run the workflow and send a Telegram message such as:

```text
My payment was charged twice and I need help immediately.
```

The system will:

1. Analyze the ticket
2. Detect urgency
3. Assign support team
4. Generate AI response
5. Calculate SLA deadline
6. Send internal notification
7. Reply to the customer

---

# Example Use Cases

## Billing Support

Automatically handles:
- Refund requests
- Duplicate charges
- Payment failures

---

## Technical Support

Detects:
- Errors
- Bugs
- Crashes
- Performance issues

---

## Customer Complaints

Identifies frustrated or angry users and increases ticket priority automatically.

---

## Feature Requests

Separates product feedback from operational support issues.

---

# Reliability Features

- AI retry handling
- Fallback responses
- continueOnFail support
- Error-safe routing
- Structured processing

---

# Future Improvements

Planned upgrades:

- PostgreSQL ticket database
- Conversation memory
- Multi-language support
- SLA breach escalation
- Dashboard analytics
- Zendesk integration
- Freshdesk integration
- Voice message transcription
- Chat history tracking

---

# Files Included

```text
workflow.json
README.md
```

---

# Why This Project?

Most support automations simply collect tickets.

This workflow actively understands, prioritizes, routes, and responds to customer issues automatically using AI.

The architecture can easily be adapted for:

- Slack bots
- Website chat widgets
- Discord bots
- Email support systems
- Internal operations workflows

---

# Built With

- n8n automation
- AI classification
- Telegram Bot API
- JavaScript logic
- Workflow orchestration
- Prompt engineering