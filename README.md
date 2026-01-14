# Population Health Management Platform

A full-stack healthcare analytics platform for proactive patient care management, risk stratification, and quality measure tracking.

![Platform Demo](docs/images/demo-screenshot.png)
<!-- Add screenshot once you have UI -->

## 🎯 Overview

This platform helps healthcare organizations identify high-risk patients, close care gaps, and improve population health outcomes through:

- **Predictive Risk Stratification**: ML-powered models identify patients at risk for readmission and high costs
- **Care Gap Management**: Automated detection and tracking of quality measure gaps (HEDIS/Stars)
- **Member 360 View**: Comprehensive patient profiles with conditions, medications, utilization, and social determinants
- **Analytics Dashboard**: Program outcomes, utilization trends, and quality measure progress

**Built for**: Care managers, nurses, quality analysts, and healthcare administrators

---

## ✨ Key Features

### Risk Stratification Engine
- 30-day readmission risk prediction (AUC-ROC: 0.85+)
- High-cost patient identification
- SHAP-based explainability with reason codes
- Automated daily scoring of entire population

### Care Gap Detection
- HEDIS quality measures (diabetes care, cancer screening, med adherence)
- Rules-based gap detection with configurable definitions
- Work queue prioritization by due date and member risk
- Evidence capture and gap closure tracking

### Member 360
- Comprehensive patient timeline (claims, encounters, labs, gaps)
- Chronic condition tracking with ICD-10 mapping
- Medication adherence calculations (PDC)
- Utilization metrics (ED visits, IP admits, PMPM costs)

### Analytics & Reporting
- Executive dashboards with KPIs
- Utilization trends and cost analytics
- Quality measure progress tracking
- Cohort comparison and registry management

---

## 🏗️ Architecture
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│   React     │─────▶│   FastAPI    │─────▶│ PostgreSQL  │
│  Frontend   │      │   Backend    │      │  Database   │
└─────────────┘      └──────────────┘      └─────────────┘
│
▼
┌──────────────┐
│  ML Pipeline │
│ (scikit-learn│
│  XGBoost)    │
└──────────────┘

**Tech Stack:**
- **Backend**: Python 3.11+, FastAPI, SQLAlchemy, Alembic
- **Database**: PostgreSQL 15+
- **ML/Analytics**: scikit-learn, XGBoost, SHAP, pandas, numpy
- **Frontend**: React 18, TypeScript, Vite, TailwindCSS, shadcn/ui, Recharts
- **DevOps**: Docker, Docker Compose, GitHub Actions
- **Deployment**: Railway (backend), Vercel (frontend)

---

## 🚀 Getting Started

### Prerequisites
- Python 3.11+
- Node.js 18+
- PostgreSQL 15+ (or use Docker)
- Docker & Docker Compose (optional but recommended)

### Quick Start with Docker
```bash