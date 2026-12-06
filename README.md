<div align="center">

# 🌿 GreenWise AI — Smart Environmental Monitoring & Insights

[![GreenWise AI](https://img.shields.io/badge/GREENWISE-AI%20POWERED-16a34a?style=for-the-badge)](https://v0-greenwise-ai-app.vercel.app)
[![Next.js](https://img.shields.io/badge/NEXT.JS-14-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FASTAPI-PYTHON-009688?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![MongoDB](https://img.shields.io/badge/MONGODB-ATLAS-47A248?style=for-the-badge&logo=mongodb)](https://www.mongodb.com/)

**AI-Assisted Waste Classification, Grounded Sustainability Guidance, and Personal Carbon Footprint Tracking**

[Live Demo](https://v0-greenwise-ai-app.vercel.app) • [Core Features](#-core-modules--features) • [Architecture](#-system-architecture--tech-stack) • [API Reference](#-api-reference)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Core Modules & Features](#-core-modules--features)
- [System Architecture & Tech Stack](#-system-architecture--tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Deployment](#-deployment)
- [API Reference](#-api-reference)
- [Project Scope & Academic Context](#-project-scope--academic-context)
- [Contributing](#-contributing)
- [License](#-license)
- [Author & Contact](#-author--contact)

---

## 🌟 Overview

**GreenWise AI** is an integrated personal environmental informatics and sustainability decision-support web platform. Individuals often struggle at the point of waste disposal, encounter unreliable sustainability advice online, and lack a unified way to track how everyday choices in transport, electricity, food, and waste contribute to personal greenhouse gas (`kg CO2e`) emissions.

GreenWise AI brings three core capabilities together into a single authenticated workspace (**See, Ask, Measure**):
- **See (AI Waste Classification):** Identify household waste items from photos and receive actionable disposal stream and preparation instructions.
- **Ask (EcoChat Sustainability Assistant):** Domain-grounded conversational Q&A restricted strictly to sustainability and eco-friendly living.
- **Measure (Personal Carbon Footprint Tracker):** Activity-based carbon logging across daily categories using standard `Activity Quantity × Emission Factor` methodology (`kg CO2e`).

---

## ✨ Core Modules & Features

### 1. 📸 AI-Powered Waste Classification (`/waste-classifier`)
- Upload waste item images (`PNG`, `JPG`, `JPEG` up to 5 MB) via drag-and-drop or capture directly using the device camera.
- **Zero-Shot Multimodal Inference:** Powered by **Google Gemini Vision API** to identify 50+ household waste types without task-specific retraining.
- Categorizes items into clear disposal streams (**Recyclable**, **Compostable**, **Hazardous / E-Waste**, or **General Waste**) with practical preparation tips (e.g., rinsing containers, removing labels).
- Maintains a persistent **Recent Classifications** history per user.

### 2. 💬 EcoChat Conversational Sustainability Assistant (`/eco-chat`)
- Interactive 24/7 sustainability assistant powered by **Groq AI Inference (`Llama-3` series)**.
- **Domain Grounding & Guardrails:** System-level prompt engineering keeps responses focused strictly on waste management, energy conservation, sustainable diet, water saving, and carbon reduction while politely declining off-topic queries.
- Includes **Quick Topics**, starter prompts, **Chat Statistics**, and **Recent Topics** tracking.

### 3. 📊 Personal Carbon Footprint Tracker (`/tracking`)
- Tracks daily environmental impact across four categories: **Transportation** (`km`), **Energy** (`kWh`), **Food** (`meals`), and **Waste** (`kg`).
- **One-Click Quick Actions:** Fast logging for common sustainable actions (e.g., *Biked instead of driving*, *Used renewable energy*, *Ate plant-based meal*, *Recycled waste items*, *Reduced home energy use*) alongside custom `kg CO2e` entries.
- Visualizes monthly footprint summaries, category breakdowns, activity history, and sustainability goals.

### 4. 🔐 Authenticated Personal Workspace
- Secure user registration and sign-in protected via **JWT (JSON Web Tokens)** and hashed credentials.
- User-isolated records stored in **MongoDB** (`users`, `waste_classifications`, `ecochat_sessions`, `carbon_logs`).

---

## 🛠️ System Architecture & Tech Stack

### Frontend (Presentation Layer)
- **Framework:** Next.js 14 (App Router, React 18)
- **Language:** TypeScript
- **Styling:** Tailwind CSS + Custom Component Primitives (`shadcn/ui`)
- **Hosting:** Vercel (`https://v0-greenwise-ai-app.vercel.app`)

### Backend (Application Layer)
- **Framework:** FastAPI (Python) with Uvicorn
- **Validation & Security:** Pydantic schemas, JWT Bearer authentication, password hashing
- **Hosting:** Cloud container / Render (`Docker` / `render.yaml`)

### AI & Data Layer
- **Vision Inference:** Google Gemini Vision API (Multimodal waste identification & disposal guidance)
- **Conversational LLM:** Groq AI API (`Llama-3` model family for low-latency grounded sustainability chat)
- **Database:** MongoDB Atlas (Document store)

---

## 📁 Project Structure

```text
greenwise-ai/
├── app/                        # Next.js App Router pages & routes
│   ├── about/                  # About & approach page
│   ├── achievements/           # Milestones & progress views
│   ├── admin/                  # Admin workspace views
│   ├── api/                    # Next.js API routes & auth handlers
│   ├── contact/                # Contact page
│   ├── dashboard/              # User workspace overview
│   ├── eco-chat/               # EcoChat conversational assistant UI
│   ├── features/               # Core AI capabilities showcase
│   ├── login/                  # JWT sign-in page
│   ├── register/               # User registration page
│   ├── tracking/               # Personal carbon footprint tracker UI
│   ├── waste-classifier/       # AI waste image classifier UI
│   ├── layout.tsx              # Root layout
│   └── page.tsx                # Landing page
├── backend/                    # Python FastAPI backend service
│   └── app/
│       ├── models/             # Pydantic data models & schemas
│       └── routers/            # REST API route handlers
├── components/                 # Reusable UI components
├── contexts/                   # React Context providers (Auth, state)
├── docs/                       # Technical & API documentation
├── hooks/                      # Custom React hooks
├── lib/                        # Helper utilities & API clients
├── public/                     # Static assets & icons
└── package.json                # Frontend dependencies & scripts
```
---
## 🚀 Getting Started

### Prerequisites
- **Node.js** 18+ (`npm` or `pnpm`)
- **Python** 3.11+
- **MongoDB Atlas** database URI
- API Keys: **Google Gemini API Key** and **Groq API Key**

### 1. Clone the Repository
    git clone https://github.com/saiteja-kavuru/GreenWise-AI.git
    cd GreenWise-AI

### 2. Install Frontend Dependencies
    npm install
    # or
    pnpm install

### 3. Install Backend Dependencies
    # Create virtual environment
    python -m venv venv

    # Activate virtual environment
    # Windows:
    venv\Scripts\activate
    # macOS/Linux:
    source venv/bin/activate

    # Install Python dependencies
    pip install -r backend-requirements.txt

### 4. Configure Environment Variables
Create `.env.local` in the root directory and `backend/.env` inside the `backend/` folder (see [Environment Variables](#-environment-variables)).

### 5. Run Development Servers
- **Backend (Terminal 1):**
  `cd backend && uvicorn main:app --reload --host 127.0.0.1 --port 8000`
- **Frontend (Terminal 2):**
  `npm run dev`
- **Access the App:**
  - Frontend: `http://localhost:3000`
  - Backend API: `http://127.0.0.1:8000`
  - Interactive API Docs (Swagger): `http://127.0.0.1:8000/docs`

---

## 🔑 Environment Variables

### Frontend (`.env.local`)
| Variable | Description | Required | Default |
| :--- | :--- | :---: | :--- |
| `NEXT_PUBLIC_BACKEND_URL` | FastAPI Backend API URL | Yes | `http://127.0.0.1:8000` |
| `NEXTAUTH_SECRET` | Authentication secret key | Yes | - |
| `NEXTAUTH_URL` | Frontend application URL | Yes | `http://localhost:3000` |
| `GROQ_API_KEY` | Groq AI API key (for EcoChat) | Yes | - |

### Backend (`backend/.env`)
| Variable | Description | Required | Default |
| :--- | :--- | :---: | :--- |
| `MONGODB_URL` | MongoDB Atlas connection string | Yes | - |
| `JWT_SECRET` | JWT token signing secret | Yes | - |
| `GEMINI_API_KEY` | Google Gemini Vision API key (Waste Classifier) | Yes | - |
| `GROQ_API_KEY` | Groq LLM API key | Yes | - |
| `SMTP_SERVER` | Email server (optional) | No | `smtp.gmail.com` |
| `SMTP_PORT` | Email port (optional) | No | `587` |

---

## 🌐 Deployment

### Frontend — Vercel
- **Live URL:** [https://v0-greenwise-ai-app.vercel.app](https://v0-greenwise-ai-app.vercel.app)
- **Build Command:** `npm run build`
- **Node Version:** `18+`
- Configure `NEXT_PUBLIC_BACKEND_URL` and frontend environment variables in the Vercel dashboard.

### Backend — Cloud Hosting (Render / Docker)
- **Environment:** Python 3
- **Build Command:** `pip install -r backend-requirements.txt`
- **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
- Configure `MONGODB_URL`, `JWT_SECRET`, `GEMINI_API_KEY`, and `GROQ_API_KEY` in the backend service dashboard.

---

## 📡 API Reference

- **Development Base URL:** `http://127.0.0.1:8000`
- **Production Base URL:** Configured via `NEXT_PUBLIC_BACKEND_URL`

| Method | Endpoint | Access | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/auth/register` | Public | Register a new user account |
| `POST` | `/api/auth/login` | Public | Authenticate credentials & issue JWT token |
| `POST` | `/api/waste/classify` | JWT Required | Upload waste image for Gemini Vision classification |
| `GET` | `/api/waste/history` | JWT Required | Fetch user's waste classification history |
| `POST` | `/api/chat/message` | JWT Required | Send sustainability query to grounded EcoChat (Groq) |
| `POST` | `/api/carbon/log` | JWT Required | Log daily activity or Quick Action (`kg CO2e`) |
| `GET` | `/api/carbon/summary` | JWT Required | Retrieve monthly footprint & category breakdown |

---

## 🎓 Project Scope & Academic Context

- **Monitoring Scope:** In GreenWise AI, *monitoring* refers strictly to software-based personal environmental informatics—tracking user-logged activities, waste classification records, and cumulative `kg CO2e` impact over time (excluding physical IoT hardware sensors).
- **Academic Dissertation:** Developed as part of the M.Tech. (Integrated Software Systems) Dissertation (*S1-26 SSWTZG628T: GreenWise AI — Smart Environmental Monitoring & Insights*) at **BITS Pilani (WILP)**.

---

## 🤝 Contributing

Contributions and suggestions are welcome:
1. Fork the repository (`https://github.com/saiteja-kavuru/GreenWise-AI`)
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -m "Add improvement"`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the `LICENSE` file for details.

---

## 👤 Author & Contact

- **Author:** Sai Teja Kavuru
- **GitHub:** [@saiteja-kavuru](https://github.com/saiteja-kavuru)
- **Repository:** [saiteja-kavuru/GreenWise-AI](https://github.com/saiteja-kavuru/GreenWise-AI)
- **Live Demo:** [https://v0-greenwise-ai-app.vercel.app](https://v0-greenwise-ai-app.vercel.app)

---

*Developed by [@saiteja-kavuru](https://github.com/saiteja-kavuru) — Building practical AI tools for sustainable everyday choices.*
