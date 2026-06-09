# Wenqu AI - System Architecture

This document provides a comprehensive architectural overview of **Wenqu AI**, designed specifically for your hackathon submission. It highlights the modern, AI-first approach used to build a seamless voice-shopping and checkout experience for Kenyan small businesses.

## High-Level Architecture Diagram

```mermaid
flowchart TB
    %% Styling
    classDef user fill:#0f172a,stroke:#334155,color:#fff,stroke-width:2px
    classDef frontend fill:#3b82f6,stroke:#1d4ed8,color:#fff,stroke-width:2px
    classDef backend fill:#10b981,stroke:#047857,color:#fff,stroke-width:2px
    classDef database fill:#f59e0b,stroke:#b45309,color:#fff,stroke-width:2px
    classDef external fill:#8b5cf6,stroke:#6d28d9,color:#fff,stroke-width:2px

    U([Customer]):::user
    M([Merchant]):::user
    
    subgraph Frontend ["Client Layer (Next.js / React)"]
        WebApp[Storefront Web App]:::frontend
        VoiceUI[Voice Shopping Interface]:::frontend
        AdminUI[Merchant Dashboard]:::frontend
    end
    
    subgraph Services ["External Integrations"]
        Gemini[Google Gemini Live API]:::external
        Paystack[Paystack API / M-PESA]:::external
        Telegram[Telegram Bot API]:::external
    end

    subgraph Backend ["Wenqu API Core (Node.js)"]
        Gateway[REST API Gateway]:::backend
        WSBridge[WebSocket Proxy Bridge]:::backend
        ToolEngine[AI Tool Execution Engine]:::backend
        OrderService[Order & Checkout Service]:::backend
        BotService[Telegram Bot Service]:::backend
    end
    
    subgraph DataLayer ["Data & Infrastructure Layer"]
        PG[(PostgreSQL + pgvector)]:::database
        Redis[(Redis Cache)]:::database
        Workers[BullMQ Workers]:::database
    end

    %% User interactions
    U <-->|Speaks / Listens| VoiceUI
    U <-->|Browses / Taps| WebApp
    U <-->|Chats| Telegram
    M <-->|Manages Store| AdminUI

    %% Frontend to Backend
    WebApp <-->|REST| Gateway
    VoiceUI <-->|Streaming PCM Audio (WSS)| WSBridge
    AdminUI <-->|REST| Gateway

    %% Backend internals
    Gateway --> OrderService
    WSBridge <-->|Parses AI Intents| ToolEngine
    ToolEngine <-->|Semantic Vector Search| PG
    ToolEngine --> OrderService
    Gateway <--> Redis
    BotService <--> Gateway
    OrderService --> Workers

    %% Backend to External
    WSBridge <-->|Multimodal WSS / BidiGenerateContent| Gemini
    OrderService <-->|Creates STK Push / Subaccounts| Paystack
    Telegram <-->|Long Polling| BotService
```

---

## 🏗️ Core Components

### 1. Client Layer (Frontend)
Built with **Next.js and React**, the frontend provides dynamic interfaces for both buyers and merchants.
- **Voice Shopping Interface (`voice-shopping.tsx`)**: The flagship feature. Uses the Web Speech API on supported mobile browsers, and gracefully falls back to streaming raw PCM audio chunks over WebSockets for desktop browsers.
- **Merchant Dashboard**: A control center for merchants to manage inventory, customize their AI agent's behavior, and view interaction logs.
- **Storefront Web App**: Traditional visual browsing mapped closely to the AI's state.

### 2. Wenqu API Core (Backend)
A scalable **Node.js/Express** backend orchestrating complex AI interactions and business logic.
- **WebSocket Proxy Bridge (`voiceLive.js`)**: A low-latency, bidirectional streaming layer. It pipes raw audio and text directly between the user's browser and Google's Gemini models while securely maintaining API keys server-side.
- **AI Tool Execution Engine**: Bridges the gap between conversational AI and strict business logic. When Gemini outputs an intent to search for products or checkout, this engine executes local functions (e.g., querying the DB or generating payment links) and feeds the results back to the AI in real-time.
- **Order & Checkout Service**: Handles cart validation, order generation, and interfaces with the payment gateway.
- **Telegram Bot Service**: An alternative conversational channel allowing users to query stores directly from Telegram.

### 3. Data & Infrastructure Layer
- **PostgreSQL + pgvector**: Stores business configurations, users, and product catalogs. `pgvector` enables high-performance semantic search, allowing the AI to query products by conceptual similarity rather than exact keywords.
- **Redis & BullMQ**: Redis handles session state management and caching, while BullMQ offloads background tasks such as trial expiry checks and asynchronous notifications.

### 4. External Integrations
- **Google Gemini Multimodal Live API**: The conversational brain of the platform. Handles sub-second real-time voice-to-voice communication and intelligent tool calling.
- **Paystack**: Facilitates seamless M-PESA checkout experiences via STK push. Supports subaccount routing to instantly split payments between the platform and the merchants.

---

## 🌊 Core Workflows

### The Voice Shopping Loop
1. The user speaks into the microphone (e.g., *"I'm looking for a blue dress under 2000 shillings"*).
2. The browser streams raw audio chunks via WebSocket to the **Proxy Bridge**.
3. The Proxy Bridge forwards the `realtimeInput` audio to **Gemini**.
4. Gemini understands the context and triggers a tool call: `searchProducts("blue dress", 2000)`.
5. The **Tool Execution Engine** intercepts this, performs a vector search in PostgreSQL, and hands the results back to Gemini.
6. Gemini responds conversationally (e.g., *"I found two beautiful blue dresses..."*), which is streamed back to the user as audio, while the frontend dynamically displays the visual product cards.

### The Checkout & Payment Flow
1. When the user says *"I'm ready to checkout"*, Gemini triggers the `showCheckoutForm` tool.
2. The user confirms their delivery location (optionally using the browser's Geolocation API).
3. Gemini triggers `submitOrderDetails`. The **Order Service** creates a secure payment session via **Paystack**.
4. Gemini tells the user, *"I am redirecting you to payment now."*
5. The user completes the M-PESA transaction on their phone, the webhook confirms the payment, and the order is finalized.
