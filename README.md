# ⚖️ JurisNode – AI-Powered Legal Intelligence Platform

<p align="center">
  <strong>Understand legal documents. Identify risks. Make informed decisions.</strong>
</p>

<p align="center">
  An AI-powered legal intelligence platform that analyzes contracts, identifies risky clauses, generates structured insights, and creates downloadable PDF reports.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?logo=react" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi" />
  <img src="https://img.shields.io/badge/Gemini-AI%20Powered-4285F4?logo=google" />
  <img src="https://img.shields.io/badge/Supabase-Database-3ECF8E?logo=supabase" />
  <img src="https://img.shields.io/badge/Python-3.12-blue?logo=python" />
</p>

---

## 🚀 Overview

**JurisNode** simplifies contract analysis by combining document processing, OCR, and Generative AI to turn complex legal documents into understandable insights.

Users can upload PDF contracts, receive AI-generated summaries, identify potentially risky clauses, explore risk classifications, and download professional analysis reports.

The platform is designed to make contract information more accessible through an interactive dashboard and an organized analysis history.

## ✨ Key Features

### 📄 Intelligent Document Processing

- Upload digital PDF contracts.
- Extract text using PyMuPDF.
- OCR support for scanned documents using Tesseract.
- Process uploaded documents for AI analysis.

### 🤖 AI-Powered Contract Analysis

- Gemini-powered legal document analysis.
- Structured JSON responses for consistent results.
- Automatic clause identification and classification.
- Executive summaries of complex contracts.
- Risk explanations and negotiation recommendations.

### 🚦 Risk Classification

Contracts and clauses are categorized into three levels:

| Risk Level  | Description                                         |
| ----------- | --------------------------------------------------- |
| 🔴 Critical | Potentially high-impact clauses requiring attention |
| 🟡 Caution  | Clauses that may need further review                |
| 🟢 Standard | Relatively standard contractual provisions          |

### 📊 Interactive Risk Dashboard

- Overall contract risk overview.
- Clause-level risk indicators.
- Visual risk distribution using charts.
- Recent analysis summaries.

### 📑 PDF Viewer & Reports

- Interactive document viewing.
- Highlighted clauses with risk indicators.
- Explanations for identified risks.
- Downloadable PDF reports containing summaries, risk breakdowns, and recommendations.

### 🔐 Authentication & Data Management

- Email and password authentication.
- Google OAuth login.
- Protected application routes.
- Supabase-powered data storage.
- Persistent analysis history.
- Reopen, search, filter, and delete previous analyses.

## 🔄 How It Works

1. **Upload:** User uploads a legal contract in PDF format.
2. **Extraction:** PyMuPDF extracts document text; Tesseract OCR handles scanned pages.
3. **Analysis:** Extracted content is sent to Gemini for structured legal analysis.
4. **Classification:** Clauses are categorized into Critical, Caution, and Standard risk levels.
5. **Storage:** Analysis data is stored using Supabase.
6. **Visualization:** Results are presented through an interactive dashboard.
7. **Reporting:** Users can download generated PDF reports and revisit previous analyses.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[FastAPI Backend]
    C --> D[PDF Text Extraction]
    D --> E[PyMuPDF / Tesseract OCR]
    E --> F[Gemini AI Analysis]
    F --> G[Structured Risk Classification]
    G --> H[Supabase Database]
    G --> I[Risk Dashboard]
    G --> J[PDF Report Generation]
    H --> K[Analysis History]
    I --> B
    J --> B
```

## 🛠️ Tech Stack

| Category            | Technologies                     |
| ------------------- | -------------------------------- |
| Frontend            | React.js, Tailwind CSS, Chart.js |
| Backend             | Python, FastAPI                  |
| AI / LLM            | Google Gemini API                |
| Document Processing | PyMuPDF, PyTesseract             |
| Database            | Supabase                         |
| Authentication      | Supabase Auth                    |
| PDF Generation      | ReportLab                        |
| Deployment          | Vercel, Render                   |

## 📂 Project Structure

```text
JurisNode/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   └── ...
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── ...
│   └── package.json
│
├── README.md
└── .gitignore
```

_The structure above is illustrative. Adjust it to match the actual repository._

## ⚙️ Getting Started

### Prerequisites

- Python 3.10+
- Node.js and npm
- Google Gemini API key
- Supabase project credentials
- Tesseract OCR installed and configured

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd JurisNode
```

### 2. Backend Setup

```bash
cd backend

python -m venv .venv
```

Activate the virtual environment:

**Windows**

```powershell
.venv\Scripts\activate
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure your Gemini and Supabase credentials using the environment variables expected by the backend.

Start the backend:

```bash
uvicorn app.main:app --reload
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local frontend URL displayed in your terminal.

_Make sure the environment variable names and startup commands match the current repository before publishing this setup guide._

## 🔮 Future Improvements

- Advanced clause comparison and detection.
- More detailed legal risk explanations.
- Support for additional document formats.
- Improved AI evaluation and analysis accuracy.
- Multilingual contract analysis.
- Enhanced document annotation and collaboration.

## ⚠️ Disclaimer

JurisNode is an AI-powered document analysis tool intended for educational and productivity purposes.

It does not provide professional legal advice, and its AI-generated results should not replace consultation with a qualified legal professional. Always independently verify important legal interpretations.

## 👩‍💻 Author

**Vanshika Verma**

- GitHub: [Vanshika1215](https://github.com/Vanshika1215)
- LinkedIn: [vanshikaverma1251](https://www.linkedin.com/in/vanshikaverma1251/)

---

<p align="center">
  Built with ❤️ using React, FastAPI, Gemini AI, and Supabase.
</p>
