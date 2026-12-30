<<<<<<< HEAD
💙 HireNova

🚀 AI-Powered Recruitment & Talent Management Platform

Discover Talent. Simplify Hiring. Build Better Teams.

🌟 About the Project

HireNova is an intelligent recruitment management platform designed to modernize the hiring process through Artificial Intelligence and Natural Language Processing.

It provides recruiters with a centralized environment to manage job openings, process applicant resumes, evaluate candidate profiles and identify suitable talent efficiently.

✨ Key Features

- 🤖 AI-assisted resume evaluation
- 📄 Automated resume parsing
- 🎯 Intelligent candidate matching
- 👥 Applicant profile management
- 💼 Job posting and management
- 📊 Recruitment analytics dashboard
- 📋 Application status tracking
- 🔐 Secure authentication and authorization

🛠️ Technology Stack

Technology| Purpose
React.js| Frontend Development
Python| Backend Programming
FastAPI| API Development
AI & NLP| Resume Intelligence
Database| Data Management
Docker| Containerization

🏗️ Project Structure

HireNova/
├── backend/
├── frontend/
├── tests/
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md

🚀 Getting Started

1. Clone Repository

git clone https://github.com/YOUR_USERNAME/HireNova.git
cd HireNova

2. Backend Setup

cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload

3. Frontend Setup

Open another terminal:

cd frontend
npm install
npm run dev

🌐 Application URLs

- 🎨 Frontend: http://localhost:5173
- ⚙️ Backend: http://127.0.0.1:8000
- 📚 API Documentation: http://127.0.0.1:8000/docs

🔮 Future Enhancements

- 🧠 Advanced AI candidate ranking
- 🎤 AI-assisted interview preparation
- 📊 Predictive recruitment analytics
- 📅 Automated interview scheduling
- 🎯 Candidate skill-gap identification

👨‍💻 Sujjhai V

- 🎓 Computer Science Engineering Student
- 🤖 AI & Machine Learning
- 💻 Python & Software Development
=======
# 💙 HireNova

### AI-Powered Recruitment & Applicant Tracking System

**Discover Talent. Simplify Hiring. Build Better Teams.**

## 🌟 Overview

HireNova is a full-stack recruitment and applicant tracking platform that helps organizations manage job openings, candidates, resumes and hiring workflows in one place. It combines resume parsing and explainable NLP-based candidate matching with recruiter tools for pipeline management, interviews and analytics.

## ✨ Key Capabilities

- 📄 PDF and DOCX resume parsing
- 🧠 Explainable candidate-to-job matching
- 🎯 Candidate ranking and skill-based comparison
- 👥 Candidate and organization management
- 💼 Job and application management
- 🗂️ Multi-stage hiring pipeline with drag-and-drop workflow
- 📅 Interview scheduling and feedback scorecards
- 🤖 Recruitment assistant
- 📊 Recruitment analytics
- 🔐 Role-based access for Super Admin, Recruiter and Candidate
- 🔔 Notifications and WebSocket support

## 🛠️ Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| UI | Tailwind CSS, Framer Motion, Lucide |
| Backend | Python, FastAPI |
| Data Layer | SQLAlchemy, Alembic, Pydantic |
| AI / NLP | PyMuPDF, python-docx, scikit-learn, optional Sentence Transformers |
| Database | PostgreSQL |
| Background Jobs | Redis, Celery |
| Containerization | Docker, Docker Compose |

## 🏗️ Project Structure

```text
HireNova/
├── backend/
│   ├── app/
│   │   ├── ai/
│   │   ├── api/
│   │   ├── core/
│   │   ├── database/
│   │   ├── models/
│   │   └── services/
│   ├── migrations/
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── layouts/
│   │   ├── pages/
│   │   └── services/
│   ├── package.json
│   └── Dockerfile
├── tests/
├── docker-compose.yml
├── .env.example
└── README.md
```

## 🚀 Run with Docker Compose

### Prerequisites
- Docker Desktop or Docker Engine
- Docker Compose

### Start the application

```bash
cp .env.example .env
docker compose up --build
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
docker compose up --build
```

### Application URLs

- **Frontend:** http://localhost:5173
- **Backend API:** http://localhost:8000
- **Swagger documentation:** http://localhost:8000/docs

## 💻 Local Development

### 1. Start PostgreSQL and Redis

```bash
docker compose up -d postgres redis
```

### 2. Set up the backend

```bash
cd backend
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Activate on Git Bash:

```bash
source .venv/Scripts/activate
```

Install dependencies and initialize the database:

```bash
pip install -r requirements.txt
alembic upgrade head
python -m app.seed
uvicorn app.main:app --reload --port 8000
```

### 3. Set up the frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

### 4. Run automated tests

From the project root, with the backend environment activated:

```bash
pytest tests/test_ats.py -v
```

## 🔐 Demo Accounts

The project seed script provides demo accounts. Refer to `backend/app/seed.py` for the current credentials and update demo passwords before using the application outside local development.

## 🛡️ Responsible Use

Candidate matching is intended to support human review, not replace hiring decisions. Review candidate information fairly and do not use protected or sensitive attributes to make employment decisions.

## 🔭 Potential Enhancements

- Expanded candidate recommendation methods
- Additional interview workflow integrations
- More detailed recruitment reporting
- Further model evaluation and matching explainability

## 👨‍💻 Developer

- 🎓 Computer Science Engineering Student
- 💻 Python & Software Development
- 🤖 Artificial Intelligence and Machine Learning
>>>>>>> f367eef (Initial commit: HireNova project)
- 🧠 AI Engineer

---

<<<<<<< HEAD
💙 HireNova

Connecting the Right Talent with the Right Opportunities.

⭐ If you find this project interesting, consider giving it a star!
=======
### 💙 HireNova
**Connecting the Right Talent with the Right Opportunities.**
>>>>>>> f367eef (Initial commit: HireNova project)

Made with ❤️ and innovation.
