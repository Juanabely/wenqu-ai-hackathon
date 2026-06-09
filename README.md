<div align="center">
  <img src="docs/images/logo.png" alt="Wenqu AI Logo" width="200" />
  <h1>Wenqu AI</h1>
  <p><strong>The Autonomous AI Sales Agent for Kenyan Small Businesses</strong></p>
</div>

## 🌍 Overview

**Wenqu AI** bridges the gap between modern conversational AI and local African commerce. Built for the modern Kenyan merchant, it equips any small business with a fully autonomous, voice-capable AI sales agent that can showcase products, "see" via the camera, answer questions, and finalize orders directly via **M-PESA**.

No technical expertise required. Merchants just upload their products, and Wenqu handles the sales.

---

## 📸 Platform Previews

### Storefront & Chat Interfaces
<div style="display: flex; gap: 10px;">
  <img src="docs/images/desktop-chat.png" alt="Desktop Store Interface" width="60%" />
  <img src="docs/images/mobile-chat.png" alt="Mobile Voice Interface" width="35%" />
</div>

### Merchant Dashboard
<img src="docs/images/dashboard.png" alt="Merchant Dashboard" width="100%" />

---

## ✨ Key Features

- 🎙️ **Sub-Second Voice Shopping**: Powered by **Google's Gemini Multimodal Live API**, users can naturally talk to the storefront as if they were speaking to a human shopkeeper.
- 👁️ **Wenqu Eye (Vision AI)**: Customers can turn on their camera or upload an image to ask *"Do you have this exact shoe?"* The AI "sees" the product and performs a semantic search across the store's inventory.
- 💳 **M-PESA & Paystack Integration**: Seamless STK Push checkouts. Subaccount routing instantly splits payments between the platform (SaaS fee) and the merchant.
- ✉️ **Automated Brevo Emails**: Transactional receipts, abandoned cart reminders, and merchant lifecycle notifications sent automatically via BullMQ background workers.
- 📱 **Telegram Bot Storefronts**: Every store gets an automated Telegram bot interface, allowing users to query products and checkout directly from their chat app.
- ☁️ **Robust Edge Infrastructure**: Protected and accelerated by Cloudflare CDN, with dynamic Traefik reverse-proxying.

---

## 🏗️ System Architecture

Wenqu AI leverages a highly scalable Node.js + Next.js architecture, heavily utilizing WebSockets for real-time AI audio streaming.

```mermaid
flowchart TB
    %% Styling
    classDef user fill:#0f172a,stroke:#334155,color:#fff,stroke-width:2px
    classDef edge fill:#f97316,stroke:#c2410c,color:#fff,stroke-width:2px
    classDef frontend fill:#3b82f6,stroke:#1d4ed8,color:#fff,stroke-width:2px
    classDef backend fill:#10b981,stroke:#047857,color:#fff,stroke-width:2px
    classDef database fill:#f59e0b,stroke:#b45309,color:#fff,stroke-width:2px
    classDef external fill:#8b5cf6,stroke:#6d28d9,color:#fff,stroke-width:2px

    U([Customer]):::user
    M([Merchant]):::user
    
    subgraph Edge ["Edge & Infrastructure"]
        CF[Cloudflare CDN / DNS]:::edge
        TR[Traefik Reverse Proxy]:::edge
    end

    subgraph Frontend ["Client Layer (Next.js / React)"]
        WebApp[Storefront Web App]:::frontend
        VoiceUI[Voice Shopping Interface]:::frontend
        AdminUI[Merchant Dashboard]:::frontend
    end
    
    subgraph Services ["External Integrations"]
        Gemini[Google Gemini Live & Vision API]:::external
        Paystack[Paystack API / M-PESA]:::external
        Telegram[Telegram Bot API]:::external
        Brevo[Brevo Email API]:::external
    end

    subgraph Backend ["Wenqu API Core (Node.js)"]
        Gateway[REST API Gateway]:::backend
        WSBridge[WebSocket Proxy Bridge]:::backend
        ToolEngine[AI Tool Execution Engine]:::backend
        OrderService[Order & Checkout Service]:::backend
        SubService[Subscription Billing Layer]:::backend
        BotService[Telegram Bot Service]:::backend
        VisionService[Wenqu Eye / Vision Processor]:::backend
    end
    
    subgraph DataLayer ["Data & Persistence Layer"]
        PG[(PostgreSQL + pgvector)]:::database
        Redis[(Redis Cache)]:::database
        Workers[BullMQ Workers]:::database
    end

    %% User interactions
    U <-->|Speaks/Listens/Shows| CF
    U <-->|Browses/Taps| CF
    M <-->|Manages Store| CF
    U <-->|Chats| Telegram
    
    CF <--> TR
    TR <--> WebApp
    TR <--> VoiceUI
    TR <--> AdminUI
    TR <--> Gateway
    TR <--> WSBridge

    %% Backend internals
    Gateway --> OrderService
    Gateway --> SubService
    WSBridge <-->|Parses AI Intents| ToolEngine
    WSBridge <-->|Image Frames| VisionService
    ToolEngine <-->|Semantic Vector Search| PG
    ToolEngine --> OrderService
    Gateway <--> Redis
    BotService <--> Gateway
    OrderService --> Workers
    SubService --> Workers

    %% Backend to External
    WSBridge <-->|Multimodal WSS / BidiGenerateContent| Gemini
    VisionService <-->|Base64 Image Payloads| Gemini
    OrderService <-->|Creates STK Push / Subaccounts| Paystack
    SubService <-->|Recurring Billing| Paystack
    Telegram <-->|Long Polling| BotService
    Workers -->|Transactional & Marketing Emails| Brevo
```

### How the Magic Works

1. **Voice Shopping & Vision**: The browser captures PCM audio and streams it along with base64 image frames directly to our Node.js **WebSocket Proxy Bridge**.
2. **Gemini Live Engine**: The proxy bridges the audio and vision directly into Google's Gemini API.
3. **Tool Execution**: When Gemini detects an intent (like searching for a product it sees), it issues a tool call. Our **Tool Engine** intercepts it, translates it to a `pgvector` semantic search query in PostgreSQL, and feeds the database results back to Gemini in milliseconds.
4. **Automated Checkout & Emails**: When the user says *"I want to buy this"*, Gemini triggers the checkout tool, creating a Paystack session and pushing an M-PESA prompt to the user's phone. BullMQ workers immediately queue Brevo email receipts and merchant notifications.

---

## 🛠️ Tech Stack

- **Frontend**: Next.js 14, React, Tailwind CSS, Framer Motion
- **Backend**: Node.js, Express, `ws` (WebSockets)
- **Database**: PostgreSQL (with `pgvector` extension)
- **Caching & Queues**: Redis, BullMQ
- **AI & ML**: Google Gemini 2.0 (Multimodal Live API + Vision)
- **Payments**: Paystack (M-PESA checkout, Subscription Tokenization & Subaccounts)
- **Email Delivery**: Brevo API
- **Infrastructure**: Docker, Traefik, Cloudflare

---

## 🚀 Getting Started (Local Development)

### 1. Prerequisites
- Docker & Docker Compose
- Node.js (v18+)
- PostgreSQL (or use the provided Docker container)
- A Google Gemini API Key

### 2. Installation

Clone the repository and install dependencies:
```bash
git clone https://github.com/Juanabely/Zuko-Ai.git
cd Zuko-Ai/server
npm install
cd ../web
npm install
```

### 3. Environment Variables
Create a `.env` file in both `server/` and `web/` using the `.env.example` templates. You will need your Gemini, Paystack, and Brevo API keys.

### 4. Run the Application
Use Docker Compose to spin up the database, redis, and backend services:
```bash
docker compose up -d
```
Then, start the Next.js frontend:
```bash
cd web
npm run dev
```

Your local Wenqu AI instance will be running at `http://localhost:3000`!

---
<div align="center">
  <i>Built for the future of African Commerce.</i>
</div>
