# 🔮 PRISM — Personal Response & Intelligent Screen-time Manager

PRISM is a modern WhatsApp productivity suite and intelligent auto-reply dashboard powered by Node.js, Baileys, Express HTTP API, and a React + Vite frontend.

---

## 🚀 Quick Start

### 1. Prerequisites
- **Node.js**: v18 or higher installed
- **npm**: v9 or higher

### 2. Environment Configuration (`.env`)
Create or edit `.env` in the project root and `backend/` directory:

```env
# Server Port
PORT=3001

# Gemini AI API Key
GEMINI_API_KEY=AQ.Ab8RN6IVT8YZ_6ydzv7LaAbihAAvUZY7Alzd30kzA6_PAIMGzw
```

### 3. Installation
Install root dependencies and frontend dependencies:

```bash
# Install root dependencies
npm install

# Install frontend dependencies
cd frontend
npm install
cd ..
```

---

## 🏃 Running PRISM

### Start Backend API Server
```bash
# From workspace root:
npm run backend

# OR from backend/ directory:
cd backend
npm start
```
*Backend runs on `http://localhost:3001`*

### Start Frontend Application
```bash
# From frontend/ directory:
cd frontend
npm run dev
```
*Frontend runs on `http://localhost:5173`*

---

## 📁 Project Structure

```
prism/
├── .env                   # Root environment configuration
├── package.json           # Main workspace scripts
├── backend/
│   ├── .env               # Backend environment file
│   ├── package.json       # Backend service configuration
│   └── src/
│       ├── server.js      # Backend REST API Server (Port 3001)
│       ├── config/        # WhatsApp configuration
│       ├── handlers/      # Message handlers
│       ├── productivity/  # Urgency detector & activity logger
│       ├── services/      # AI service (Gemini API), auto-reply, cooldown
│       └── utils/         # Settings utility
├── frontend/
│   ├── src/               # React application source code
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Application pages
│   │   └── services/api.js# Frontend API client
│   └── package.json       # Frontend dependencies & Vite scripts
└── src/
    ├── database/          # JSON data stores (messages, replies, settings)
    └── services/          # Core backend services
```

---

## 🔮 AI Features & Integration

PRISM includes an AI Assistant supporting:
- **Summarize Chat**: Generates concise conversation summaries.
- **Suggest Reply**: Suggests smart responses based on message history.
- **Make Shorter / Make Professional**: Rewrites draft responses.
- **Translation**: Translates messages into target languages.

Configured using `GEMINI_API_KEY` in your `.env` file.
