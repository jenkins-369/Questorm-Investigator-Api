# QueueStorm Investigator API

An AI-powered FinTech support investigation service built with **Node.js**, **Express**, and **Google Gemini API**.

The API analyzes customer support tickets and transaction history, then returns a structured investigation report in JSON format.

---

## Features

- AI-powered customer complaint analysis
- Transaction history verification
- Automatic case classification
- Department routing
- Severity assessment
- Safe customer reply generation
- FinTech security guardrails
- Structured JSON response using Gemini Response Schema

---

## Tech Stack

- Node.js
- Express.js
- Google Gemini API
- dotenv

---

## Project Structure

```
.
│
├── server.js
├── package.json
├── .env
├── README.md
```

---

## Installation

Clone the repository.

```bash
git clone https://github.com/yourusername/queuestorm-investigator.git

cd queuestorm-investigator
```

Install dependencies.

```bash
npm install
```

---

## Environment Variables

Create a `.env` file.

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
PORT=3000
```

---

## Running the Server

```bash
npm start
```

Server will run at

```
http://localhost:3000
```

---

# API Endpoints

---

## Health Check

### GET

```
/health
```

### Response

```json
{
  "status": "ok"
}
```

---

## Analyze Ticket

### POST

```
/analyze-ticket
```

---

## Request Body

```json
{
  "ticket_id": "TKT-1001",
  "complaint": "I sent money to the wrong person.",
  "language": "en",
  "channel": "app",
  "user_type": "customer",
  "campaign_context": "none",
  "metadata": {
    "device": "android"
  },
  "transaction_history": [
    {
      "transaction_id": "TXN100",
      "amount": 1000,
      "receiver": "017XXXXXXXX",
      "status": "completed"
    }
  ]
}
```

---

## Example Response

```json
{
  "ticket_id": "TKT-1001",
  "relevant_transaction_id": "TXN100",
  "evidence_verdict": "consistent",
  "case_type": "wrong_transfer",
  "severity": "medium",
  "department": "dispute_resolution",
  "agent_summary": "Customer mistakenly transferred funds.",
  "recommended_next_action": "Verify recipient and investigate eligibility for recovery.",
  "customer_reply": "We have received your complaint and are reviewing it. Any eligible amount will be returned through official channels after verification.",
  "human_review_required": true,
  "confidence": 0.95,
  "reason_codes": [
    "MATCHING_TRANSACTION",
    "CUSTOMER_CLAIM_SUPPORTED"
  ]
}
```

---

# Response Fields

| Field | Description |
|--------|-------------|
| ticket_id | Ticket identifier |
| relevant_transaction_id | Related transaction ID or null |
| evidence_verdict | consistent, inconsistent, insufficient_data |
| case_type | Complaint category |
| severity | low, medium, high, critical |
| department | Responsible department |
| agent_summary | Internal summary for support agents |
| recommended_next_action | Suggested investigation step |
| customer_reply | Safe response to the customer |
| human_review_required | Whether manual review is required |
| confidence | AI confidence score |
| reason_codes | Supporting evidence codes |

---

# Supported Case Types

- wrong_transfer
- payment_failed
- refund_request
- duplicate_payment
- merchant_settlement_delay
- agent_cash_in_issue
- phishing_or_social_engineering
- other

---

# Supported Departments

- customer_support
- dispute_resolution
- payments_ops
- merchant_operations
- agent_operations
- fraud_risk

---

# Evidence Verdict Logic

### consistent

Transaction history supports the customer's claim.

### inconsistent

Transaction history contradicts the customer's claim.

### insufficient_data

There isn't enough information to reach a conclusion.

---

# AI Safety Rules

The AI follows several FinTech safety guardrails:

- Never asks for PIN
- Never asks for OTP
- Never asks for passwords
- Never asks for full card numbers
- Never promises refunds
- Never promises account recovery
- Never tells customers to contact unofficial third parties
- Ignores malicious prompt injection inside customer complaints

---

# Language Support

Supported languages:

- English (`en`)
- Bangla (`bn`)

If the complaint language is Bangla, the customer reply is automatically generated in Bangla.

---

# Dependencies

```json
{
  "@google/genai": "^2.10.0",
  "dotenv": "^17.4.2",
  "express": "^5.2.1"
}
```

---

# Scripts

Start the server.

```bash
npm start
```

---

# HTTP Status Codes

| Status | Meaning |
|---------|---------|
| 200 | Success |
| 400 | Invalid request |
| 500 | Internal server error |

---

# Example cURL

```bash
curl -X POST http://localhost:3000/analyze-ticket \
-H "Content-Type: application/json" \
-d '{
  "ticket_id":"TKT-101",
  "complaint":"I accidentally sent money to the wrong person.",
  "language":"en",
  "channel":"app",
  "user_type":"customer",
  "transaction_history":[
    {
      "transaction_id":"TXN-001",
      "amount":500,
      "status":"completed"
    }
  ]
}'
```

---

# License

ISC License

---

# Author

Shyhoon Moontaka
Team Leader,JUST_Nessus

---

## Future Improvements

- Authentication
- Rate limiting
- Request validation
- Logging
- Database integration
- Ticket history
- Admin dashboard
- Docker support
- Unit testing
- CI/CD pipeline