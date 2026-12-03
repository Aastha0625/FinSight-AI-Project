# FinSight AI (FinAI)

**FinSight AI** is a privacy-first personal finance assistant and portfolio analytics web application. It lets users upload financial documents (PDFs, Excel/CSV spreadsheets, and images), extracts and anonymizes text directly in the browser, and connects to a Groq-powered AI agent with specialized financial calculation tools and interactive analytics.

---

## ✨ Key Features

- **Client-Side Document Parsing & OCR:** Parse PDFs (`pdfjs-dist`), Excel/CSV spreadsheets (`xlsx`), and images via OCR (`tesseract.js`) directly in the browser.
- **Privacy-First Storage & Anonymization:** Sensitive PII is scrubbed client-side before sending context to the AI, and uploaded document contents remain stored locally in browser **IndexedDB**.
- **AI Financial Advisor Chat (SSE Streaming):** Real-time streaming responses powered by Groq (`llama-3.3-70b-versatile`) with persistent multi-session chat history stored in PostgreSQL.
- **5 Specialized Agentic Financial Tools & Analytics Tabs:**
  - **SIP Maturity Calculator** (`calculate_sip_maturity`)
  - **Insurance Adequacy Checker** (`check_insurance_adequacy`)
  - **Loan Prepayment vs. Investment Analyzer** (`compare_loan_vs_invest`)
  - **Monthly Cashflow Planner** (`plan_monthly_cashflow`)
  - **Financial Goal Gap Analyzer** (`analyse_goal_gap`)
- **Portfolio Dashboard & Visualizations:** View extracted portfolio summaries, manage uploaded documents, and explore interactive charts built with `recharts` and `chart.js`.
- **Secure Authentication:** Email/password registration and login using `bcryptjs`, `zod` validation, HTTP-only JWT access & refresh token cookies, and API rate limiting.

---

## 🛠️ Tech Stack

### Frontend
- **Framework:** React 19, Vite 8, React Router v7
- **Charts & UI:** Recharts, Chart.js (`react-chartjs-2`), `react-markdown`, `remark-gfm`, `react-hot-toast`, `react-to-print`
- **Document & Local Storage:** `pdfjs-dist`, `xlsx`, `tesseract.js`, Browser IndexedDB

### Backend
- **Runtime & Framework:** Node.js, Express 5
- **AI & Tool Orchestration:** `groq-sdk` (`llama-3.3-70b-versatile`) with Server-Sent Events (SSE)
- **Database:** PostgreSQL (`pg`)
- **Security & Logging:** `jsonwebtoken`, `bcryptjs`, `cookie-parser`, `cors`, `express-rate-limit`, `zod`, `winston`, `morgan`

---

## 📁 Project Structure

```text
finsight-ai/
├── backend/
│   ├── agent/
│   │   ├── extractor.js        # Portfolio summary extraction
│   │   ├── orchestrator.js     # Groq streaming & tool-calling loop
│   │   └── systemPrompt.js     # Financial advisor system instructions
│   ├── middleware/
│   │   └── auth.js             # JWT & refresh token verification
│   ├── tools/
│   │   └── index.js            # Financial calculation tools
│   ├── db.js                   # PostgreSQL connection & schema init
│   ├── server.js               # Express API routes & SSE endpoints
│   └── package.json
└── frontend/
    ├── src/
    │   ├── components/         # Layout, ProtectedRoute, UI components
    │   ├── context/            # AuthContext
    │   ├── pages/              # Landing, Login, Register, Dashboard, Upload, Chat, Settings
    │   ├── utils/              # pdfParser, excelParser, imageParser, anonymiser, localDb
    │   ├── App.jsx
    │   └── config.js           # API_BASE_URL configuration
    └── package.json
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v18+ recommended)
- **PostgreSQL** database URL
- **Groq API Key**

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd finsight-ai
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in `backend/`:

```env
PORT=5000
DATABASE_URL=your_postgresql_connection_string
GROQ_API_KEY=your_groq_api_key
JWT_SECRET=your_jwt_secret
FRONTEND_URL=http://localhost:5173
```

Start the backend server:

```bash
npm start
```

### 3. Frontend Setup

```bash
cd ../frontend
npm install
```

Create a `.env` file in `frontend/`:

```env
VITE_API_URL=http://localhost:5000
```

Start the frontend development server:

```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## 🤖 Built With AI Assistance

This project was designed, built, and refined using modern AI development tools as collaborative coding partners:

- **Antigravity:** Agentic end-to-end engineering across frontend and backend, debugging state/database sync issues, building analytics workflows, and verifying builds.
- **Claude:** Architecture brainstorming, financial logic design, prompt refinement, and code review.
- **Cursor:** AI-assisted code editing, rapid refactoring, and inline troubleshooting inside the IDE.
- **Lovable:** Early UI/UX layout ideation and rapid frontend component prototyping.

---

## 📄 Disclaimer

FinSight AI provides educational financial insights and automated calculations based on user-supplied documents. It does not constitute certified financial, tax, or legal advice.
