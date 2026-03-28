# 🔐 Modern Auth-to-Sheet: Lovable + n8n + Gemini AI

[![n8n](https://img.shields.io/badge/Workflow-n8n-FF6D5A?logo=n8n&logoColor=white)](https://n8n.io)
[![Lovable](https://img.shields.io/badge/Frontend-Lovable-7b2cbf)](https://lovable.dev)
[![Google Sheets](https://img.shields.io/badge/Database-Google%20Sheets-34A853?logo=googlesheets&logoColor=white)](https://google.com/sheets)
[![AI](https://img.shields.io/badge/AI-Gemini%20Pro-4285F4?logo=googlegemini&logoColor=white)](https://ai.google.dev)

A professional demonstration of a **low-code authentication pipeline** that bridges a modern frontend with an automated backend. This project showcases how to securely handle login data, validate it using AI, and store it in a standard spreadsheet database.

---

## 🌟 Key Features

- **🚀 Lovable Frontend Integration**: A sleek, responsive login interface built with Lovable.
- **⚡ n8n Webhook Backend**: A robust serverless-style backend handling requests via webhooks.
- **🛡️ Security-First Hashing**: Passwords are never stored in plaintext—SHA-256 hashing is applied before persistence.
- **🤖 AI-Driven Validation**: Utilizes **Google Gemini AI** to intelligently validate email formatting and risk assessment.
- **📊 Spreadsheet Database**: Real-time data logging into Google Sheets for easy monitoring and export.
- **🔄 Event-Driven Architecture**: Fully asynchronous workflow from submission to response.

---

## 🏗️ Architecture Overview

The system follows a modern event-driven flow:

```mermaid
graph LR
    A[Lovable Frontend] -- POST /webhook --> B[n8n Workflow]
    B --> C{Process Data}
    C --> D[SHA-256 Hashing]
    C --> E[Gemini AI Validation]
    D & E --> F[Google Sheets Log]
    F --> G[JSON Success Response]
    G -- 200 OK --> A
```

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | Lovable / React | User Interface & Request Dispatching |
| **Logic Engine** | n8n | Workflow Automation & API Routing |
| **AI Layer** | Google Gemini | Email Synthesis & Validation |
| **Storage** | Google Sheets | Non-relational Data Persistence |
| **Security** | Crypto-JS / SHA-256 | Data Integrity & Confidentiality |

---

## 📸 System Visuals

### User Experience (Lovable)
![Login Page](./images/Screenshot%202025-12-23%20104433.png)
*A modern, responsive login interface.*

### Automated Workflow (n8n)
![n8n Workflow](./images/Screenshot%202025-12-23%20105211.png)
*The backend orchestration logic.*

---

## ⚙️ Setup & Installation

Follow these steps to deploy the system:

1.  **Import Workflow**: Download the `Login Database using Webhook.json` and import it into your n8n instance.
2.  **Configure Credentials**:
    *   **Google Sheets API**: Connect your Google account via OAuth2.
    *   **Google Gemini API**: Provide your API key from [Google AI Studio](https://aistudio.google.com/).
3.  **Sheet Preparation**: Create a Google Sheet with headers: `Login ID`, `Password Hash`, `Date & Time`, and `Valid_Email`.
4.  **Webhook Activation**: Activate the n8n workflow and copy the **Production Webhook URL**.
5.  **Frontend Connection**: In your Lovable project, update the API endpoint to point to your n8n webhook.

---

## 📑 API Documentation

### Authentication Endpoint
`POST https://your-n8n-instance.com/webhook/login-data`

**Request Headers:**
`Content-Type: application/json`

**Request Body:**
```json
{
  "login_id": "user@pro-auth.com",
  "password": "secure_password_123"
}
```

**Response (Success):**
```json
{
  "status": "success",
  "message": "Data processed and stored successfully",
  "validation": {
    "is_valid": true,
    "ai_score": 0.95
  }
}
```

---

## 🔒 Security Best Practices

While this is a demonstration project, several production-level concepts are implemented:

- **Salt-free Hashing**: (Demo only) In production, always use `bcrypt` or `argon2` with per-user salts.
- **Environment Variables**: API keys and Webhook URLs should be managed through n8n's environment settings.
- **CORS Handling**: Ensure your n8n instance only accepts requests from your Lovable domain.
- **Sanitization**: AI-generated responses are validated before being inserted into the database.

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
*Created for educational purposes by [Your Name/Github Handle]*
