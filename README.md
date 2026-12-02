# Unread Email Summariser (n8n AI Agent Workflow)

An automated **n8n** workflow that connects to Gmail, fetches the latest 5 unread emails, summarizes each email into a single concise line using an AI Agent, and sends a consolidated digest back to your inbox.

---

## Overview

Unread emails can pile up quickly. Instead of opening each message individually, this workflow runs on demand to fetch your 5 most recent unread emails, extract key context (`From`, `Subject`, and `Preview`), generate a one-line summary (20 words max) per message, combine them into a single list, and deliver the digest to your Gmail inbox.

---

## Workflow Architecture

```text
[Manual Trigger] ──▶ [Gmail: Get Many (Unread, Limit 5)] ──▶ [AI Agent + Chat Model] ──▶ [Aggregate] ──▶ [Gmail: Send Summary]
```

### Node Breakdown

1. **Manual Trigger (`When clicking ‘Execute workflow’`)**
   - Starts the workflow on demand.
2. **Gmail (`Get Many` Messages)**
   - **Resource:** `Message`
   - **Operation:** `Get Many`
   - **Limit:** `5` (`Return All`: Off, `Simplify`: On)
   - **Filter:** `Read Status` = `Unread`
3. **AI Agent (`Tools Agent` + Chat Model)**
   - Summarizes each incoming email item into a single line (maximum 20 words) with no greeting or heading using the sender, subject, and snippet.
4. **Aggregate**
   - Combines the 5 separate AI summary outputs (`output` field) into a single array item.
5. **Gmail (`Send` Message)**
   - Joins the aggregated summaries using `{{ $json.output.join('\n\n') }}` and sends them as a plain-text digest under the subject **`Your 5 unread emails`**.

---

## Prerequisites

- **n8n** (n8n Cloud or self-hosted via `npx n8n`)
- **Google Cloud Project** with the **Gmail API** enabled and OAuth 2.0 Web Application credentials configured
- **LLM API Key** (e.g., OpenAI, OpenRouter, or Gemini) stored securely in n8n Credentials

---

## Setup & Usage

1. **Import the Workflow**
   - Open your n8n instance and create a new workflow.
   - Click the menu (`...`) in the top-right corner and select **Import from File**, then choose the exported workflow `.json` file from this repository.
2. **Configure Credentials**
   - **Gmail OAuth2:** Connect your Google Cloud OAuth Client ID and Client Secret, add n8n's OAuth Redirect URL to Google Cloud Console, and authenticate your Gmail account.
   - **Chat Model:** Attach your preferred LLM credentials to the Chat Model sub-node.
3. **Update Recipient Email**
   - Open the final **Gmail (Send)** node and set the **To** field to your own email address.
4. **Run the Workflow**
   - Click **Execute Workflow** to fetch your latest 5 unread emails and receive the summary digest in your inbox.

---

## Sample Output

**Subject:** `Your 5 unread emails`

```text
Viswanathan Anand reveals the pivotal decision that transformed his strategy for the 2008 World Championship match.

Google Play payment declined; subscription will be cancelled unless you update your payment method.

Groww daily market digest 02 Dec 2026 summarizing Sensex and Nifty movements and key market highlights.

Limited-time promotional email urging immediate action to claim an offer that ends today.

Sender shares a personal anecdote about someone who sat in one of their classes.
```

---

## Repository Contents

- `Unread_Email_Summariser.json` — Exported n8n workflow JSON file
- `README.md` — Project overview and setup instructions