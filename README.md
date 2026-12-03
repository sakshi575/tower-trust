<div align="center">

# 🏢 TowerTrust

**Smart Apartment & Society Management Platform with Integrated AI Assistance**

[![React](https://img.shields.io/badge/Frontend-React_%2B_Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Python](https://img.shields.io/badge/Backend-Python_Flask-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://flask.palletsprojects.com/)
[![AI Powered](https://img.shields.io/badge/AI-Chat_%26_Insights-8A2BE2?style=for-the-badge&logo=openai&logoColor=white)](#ai-capabilities)

*Streamlining residential community operations, transparent financials, billing, visitor tracking, and resident governance in one unified workspace.*

[Features](#-key-features) • [Tech Stack](#-tech-stack) • [Project Structure](#-project-structure) • [Getting Started](#-getting-started) • [API Overview](#-api-endpoints)

</div>

---

## 📖 Overview

**TowerTrust** is a full-stack residential society and apartment management web application designed to bridge the communication and operational gap between property administrators and residents. Built with a modern **React + Vite** frontend and a modular **Python Flask** REST API backend, it centralizes everything from monthly maintenance billing and financial ledgers to community voting, visitor logs, and AI-powered operational insights.

---

## ✨ Key Features

### 🤖 AI-Powered Assistance
* **AI Chat Assistant (`AIChatModal`)**: Interactive conversational assistant to help residents and admins quickly query society rules, billing details, and operations.
* **AI Insights (`AIInsightsModal`)**: Automated data summaries and anomaly/trend insights across society financials, maintenance requests, and complaints.

### 🏛️ Society Administration & Governance
* **Role-Based Access Control (RBAC)**: Dedicated `AdminRoute` and `ProtectedRoute` guards ensuring strict separation between society administrators and residents, complete with password management.
* **Community Voting & Polls (`Voting`)**: Transparent digital polling system enabling residents to vote on society proposals, upgrades, and committee decisions.
* **Resident Directory (`Residents`)**: Centralized management of flat owners, tenants, occupancy statuses, and contact records.

### 💰 Transparent Financials & Billing
* **Automated Billing (`Billing`)**: Generate, track, and manage monthly maintenance invoices and payment statuses for individual units.
* **Financial Ledger (`Financials`)**: Real-time tracking of society income, operational expenses, and reserve funds for complete financial accountability.
* **Executive Dashboard (`Dashboard`)**: At-a-glance KPI metric cards (`StatCard`) summarizing collections, pending dues, active tickets, and visitor traffic.

### 🛠️ Operations, Security & Engagement
* **Maintenance Tracking (`Maintenance`)**: Log, assign, and monitor preventive and routine building maintenance tasks.
* **Helpdesk & Complaints (`Complaints`)**: Ticketing workflow for residents to raise issues and track resolution progress.
* **Visitor Management (`Visitors`)**: Digital gatekeeping log to record, approve, and monitor guest and delivery entries.
* **Real-Time Alerts & Global Search**: Instant in-app toast notifications (`ToastStack`), notification bell with sound alerts, pagination, and a unified global search bar across modules.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Vite, Tailwind CSS, PostCSS, Context API |
| **Backend** | Python, Flask, RESTful API Architecture, SQLAlchemy (ORM) |
| **Security** | Token/Session Authentication, Role-Based Route Guards (`Admin` / `Resident`) |
| **AI Integration** | Dedicated AI Chat & Predictive/Analytical Insights Engine (`/api/ai`) |

---

## 📂 Project Structure

```text
tower-trust/
├── backend/
│   ├── routes/
│   │   ├── ai.py              # AI Chat & Insights endpoints
│   │   ├── auth.py            # Login, session & password management
│   │   ├── billing.py         # Maintenance invoices & payment tracking
│   │   ├── complaints.py      # Resident ticket & grievance API
│   │   ├── dashboard.py       # Aggregated KPI statistics
│   │   ├── financials.py      # Society income & expense ledgers
│   │   ├── maintenance.py     # Facility maintenance schedules
│   │   ├── notifications.py   # Real-time user alerts
│   │   ├── search.py          # Global cross-module search
│   │   ├── visitors.py        # Gate & visitor entry logs
│   │   └── voting.py          # Community polls & vote tallying
│   ├── app.py                 # Flask application entry point
│   ├── config.py              # Environment & app configuration
│   ├── extensions.py          # Database & Flask extensions
│   ├── models.py              # Relational database schemas
│   ├── auth_utils.py          # Auth decorators & password hashing
│   ├── pagination.py          # Reusable API pagination helpers
│   ├── seed.py                # Database seeder with sample data
│   ├── requirements.txt       # Python dependencies
│   └── .env.example           # Environment variable template
│
└── frontend/
    ├── src/
    │   ├── api/               # Centralized API client (client.js)
    │   ├── components/        # Reusable UI (Modals, Navbar, Sidebar, AI Modals, ToastStack)
    │   ├── context/           # Global AuthContext state management
    │   ├── pages/             # Core views (Dashboard, Billing, Financials, Voting, etc.)
    │   ├── utils/             # Notification event bus & audio alert utilities
    │   ├── App.jsx            # Main routing & layout shell
    │   └── main.jsx           # React DOM entry point
    ├── index.html
    ├── package.json
    ├── tailwind.config.js
    └── vite.config.js
