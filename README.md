# SeedCo Farming AI Backend

SeedCo Farming AI is a production-ready, modular backend system designed to assist Zimbabwean farmers via WhatsApp. It integrates Meta's WhatsApp Cloud API for user interaction, the OpenAI API (`gpt-4o-mini`) for intelligent agricultural advice, and a local JSON knowledge base containing crop information and disease solutions tailored to Zimbabwe's agricultural context.

---

## Features

1. **WhatsApp Webhook Integration**:
   - Webhook validation GET endpoint to register with Meta.
   - Message processing POST endpoint that parses user queries, queries the AI service, and replies automatically.
2. **AI Farming Advisor**:
   - Leverages `gpt-4o-mini` with a focused agricultural context.
   - Intelligently scans user queries for crops/diseases, pulling local seed varieties and recommendations from the local database to inject into the AI's context.
3. **Local Knowledge Base**:
   - **Crops Database (`crops.json`)**: Details for Maize, Sorghum, and Tomatoes with optimal planting dates, soil requirements, fertilizer recommendations, and SeedCo-specific varieties (e.g., SC719, SC513, SC301, SC Sila).
   - **Diseases Database (`diseases.json`)**: Practical diagnostics and controls (chemical & organic/preventative) for common threats like Fall Armyworm (*Mupfunye*), Maize Streak Virus (MSV), and Tomato Late Blight (*Munyando*).
4. **REST API Endpoints**:
   - Direct endpoints for crop lookup, disease diagnosis, and a general AI chat interface.

---

## Folder Structure

```
seedCo ai/
├── app/
│   ├── main.py                # FastAPI app bootstrapper, CORS, and local database REST endpoints
│   ├── config.py              # Configuration manager using Pydantic Settings
│   ├── routes/
│   │   ├── whatsapp.py        # Webhook endpoints for WhatsApp integration
│   │   └── ai.py              # AI Chat endpoint
│   ├── services/
│   │   ├── openai_service.py  # Context scanner and OpenAI completions wrapper
│   │   └── whatsapp_service.py# Outgoing message sender to Meta Graph API
│   └── data/
│       ├── crops.json         # Crop database (maize, sorghum, tomatoes)
│       └── diseases.json      # Common Zimbabwean plant diseases
├── tests/
│   ├── test_endpoints.py      # Automated endpoint tester
│   └── mock_whatsapp_client.py# Interactive mock CLI client to simulate WhatsApp chats
├── .env.example               # Template environment configuration file
├── requirements.txt           # Package dependency list
└── README.md                  # This documentation file
```

---

## Requirements & Prerequisites

- Python 3.10+ (Recommended Python 3.12)
- OpenAI API Key (for live AI responses)
- Meta Developer Account (optional, for real WhatsApp integration)

---

## Quick Start Setup

Since your system has the `uv` tool installed, we recommend using it for fast package management.

### 1. Initialize Virtual Environment and Install Dependencies

```powershell
# Create virtual environment
uv venv --python 3.12

# Activate virtual environment
.venv\Scripts\activate

# Install dependencies
uv pip install -r requirements.txt
```

### 2. Configure Environment Variables

Copy the `.env.example` file to `.env`:

```powershell
copy .env.example .env
```

Open `.env` in a text editor and fill in your keys:
- Set `OPENAI_API_KEY` to your OpenAI API key.
- If you have a WhatsApp developer account, set `WHATSAPP_TOKEN` (User Access Token) and `WHATSAPP_PHONE_NUMBER_ID`.
- Define a secret `WHATSAPP_VERIFY_TOKEN` (e.g., `seedco_verify_secret`).

*Note: If API keys are left blank, the system will start in **Demonstration Mode** and return informative fallback messages.*

### 3. Run the Server

```powershell
uv run uvicorn app.main:app --reload
```

The server will start on `http://127.0.0.1:8000`. You can visit:
- **API Health Check**: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
- **Swagger Documentation**: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

---

## Testing locally

We have provided two test scripts to verify the application:

### A. Automated Endpoint Tests
Runs a sequential check against all endpoints. (Make sure the uvicorn server is running in another console first!)

```powershell
uv run python tests/test_endpoints.py
```

### B. Interactive WhatsApp Webhook Simulator
Launches an interactive prompt simulating a farmer messaging the chatbot. You can send predefined queries or write custom ones, then watch the server console to see the simulated outbound messages.

```powershell
uv run python tests/mock_whatsapp_client.py
```

---

## Deploying and Connecting to WhatsApp

To link this local backend with Meta Developer Account:

1. **Expose Local Server to Internet**:
   Use **ngrok** to create a public tunnel:
   ```bash
   ngrok http 8000
   ```
   Copy the public HTTPS forwarding URL (e.g., `https://xxxx-xx.ngrok-free.app`).

2. **Configure Meta Developer Dashboard**:
   - Go to your Meta Developer App -> **WhatsApp** -> **Configuration**.
   - Set **Callback URL** to: `https://xxxx-xx.ngrok-free.app/api/v1/whatsapp`.
   - Set **Verify Token** to match `WHATSAPP_VERIFY_TOKEN` from your `.env` file.
   - Click **Verify and Save**.
   - Under **Webhook Fields**, subscribe to `messages`.

3. **Start Chatting**:
   Send a WhatsApp message from your developer-registered phone number to your WhatsApp business test number. The webhook will intercept it, fetch AI-tailored SeedCo recommendations, and reply directly!
