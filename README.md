# 🏠 Padosi Politics - Society Complaint Management System

A full-stack web application for housing society residents to file, track, and resolve complaints with democratic voting, karma-based reputation, and role-based access control.

**Built by Aaryan (23F2003700) for IIT Madras BS Program - Application Development**

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.10+-green.svg)
![Flask](https://img.shields.io/badge/flask-3.0-red.svg)
![Vue](https://img.shields.io/badge/vue-3.4-brightgreen.svg)

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Tech Stack](#-tech-stack)
- [Features](#-features)
- [Installation](#-installation)
- [API Documentation](#-api-documentation)
- [Database Schema](#-database-schema)
- [Demo Accounts](#-demo-accounts)

---

## 🎯 Project Overview

**Padosi Politics** is a comprehensive society complaint management system designed for housing societies. It enables residents to:

- File complaints about community issues
- Vote on complaints to prioritize important issues
- Discuss problems through comments
- Track complaint resolution status
- Earn karma points for positive contributions

The application implements **Role-Based Access Control (RBAC)** with four user roles: Admin, Secretary, Committee Member, and Resident.

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Backend** | Flask 3.0 | Python web framework |
| **ORM** | SQLAlchemy | Database abstraction |
| **Authentication** | Flask-Security-Too | User management & RBAC |
| **Token Auth** | Flask-JWT-Extended | JWT-based API security |
| **Database** | SQLite | Relational database |
| **Frontend** | Vue.js 3.4 | Reactive UI framework |
| **State Management** | Pinia | Vue state management |
| **HTTP Client** | Axios | API communication |
| **Styling** | Tailwind CSS 3.4 | Utility-first CSS |
| **Build Tool** | Vite 5 | Frontend bundler |

### Optional Components (Configured)
- **Celery** - Background job processing
- **Redis** - Message broker for Celery

---

## ✨ Features

### User Authentication
- ✅ User registration with validation
- ✅ Secure login with JWT tokens
- ✅ Password hashing with Werkzeug
- ✅ Token refresh mechanism
- ✅ Role-based access control (RBAC)

### Core Functionality
- ✅ **CRUD Operations** - Create, Read, Update, Delete complaints
- ✅ **File Upload** - Evidence attachments (images, documents)
- ✅ **Voting System** - Upvote/downvote complaints
- ✅ **Comments** - Discussion threads on complaints
- ✅ **Notifications** - In-app notification system
- ✅ **Search & Filter** - Find complaints by category, status, priority

### Advanced Features
- ✅ **Karma Points** - Reputation system for users
- ✅ **Leaderboard** - Top contributors ranking
- ✅ **Auto-Escalation** - Complaints escalate after timeout
- ✅ **Admin Dashboard** - Analytics and user management
- ✅ **Responsive Design** - Mobile-friendly UI

---

## 🚀 Installation

### Prerequisites

- **Python 3.10+** - [Download](https://www.python.org/downloads/)
- **Node.js 18+** - [Download](https://nodejs.org/)
- **Git** - [Download](https://git-scm.com/)

### Step 1: Clone Repository

```bash
git clone https://github.com/23f2003700/padosi-politics-local.git
cd padosi-politics-local
```

### Step 2: Backend Setup

```bash
# Navigate to backend
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create environment file
copy .env.example .env   # Windows
cp .env.example .env     # macOS/Linux

# Initialize database with seed data
python seed_db.py

# Run backend server
python run.py
```

**Backend runs at:** http://localhost:5000

### Step 3: Frontend Setup (New Terminal)

```bash
# Navigate to frontend
cd frontend

# Install dependencies
npm install

# Run development server
npm run dev
```

**Frontend runs at:** http://localhost:5173

### Step 4: Open Application

Visit: **http://localhost:5173**

---

## 📚 API Documentation

### Base URL
```
http://localhost:5000/api
```

### Authentication Endpoints

#### Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securepassword",
  "name": "John Doe",
  "flat_number": "A-101",
  "society_id": 1
}
```

**Response (201 Created):**
```json
{
  "message": "Registration successful",
  "data": {
    "user_id": 1,
    "email": "user@example.com"
  }
}
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "admin@padosipolitics.com",
  "password": "password123"
}
```

**Response (200 OK):**
```json
{
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 1,
      "email": "admin@padosipolitics.com",
      "name": "Admin User",
      "roles": ["admin"]
    }
  }
}
```

#### Get Profile (Protected)
```http
GET /api/auth/profile
Authorization: Bearer <access_token>
```

**Response (200 OK):**
```json
{
  "data": {
    "id": 1,
    "email": "admin@padosipolitics.com",
    "name": "Admin User",
    "karma_points": 100,
    "roles": ["admin"]
  }
}
```

---

### Complaints Endpoints

#### List Complaints
```http
GET /api/complaints?page=1&per_page=10&status=pending
Authorization: Bearer <access_token>
```

**Response (200 OK):**
```json
{
  "data": [
    {
      "id": 1,
      "title": "Water leakage in parking",
      "description": "There is continuous water leakage...",
      "category": "maintenance",
      "priority": "high",
      "status": "pending",
      "votes_up": 15,
      "votes_down": 2,
      "created_at": "2026-03-01T10:30:00Z",
      "author": {
        "id": 3,
        "name": "Resident One"
      }
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 10,
    "total": 25,
    "pages": 3
  }
}
```

#### Create Complaint
```http
POST /api/complaints
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "title": "Broken streetlight",
  "description": "The streetlight near Block A entrance is not working",
  "category": "electrical",
  "priority": "medium"
}
```

**Response (201 Created):**
```json
{
  "message": "Complaint created successfully",
  "data": {
    "id": 26,
    "title": "Broken streetlight",
    "status": "pending"
  }
}
```

#### Get Complaint Details
```http
GET /api/complaints/1
Authorization: Bearer <access_token>
```

#### Update Complaint Status (Admin/Secretary)
```http
PATCH /api/complaints/1/status
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "status": "in_progress",
  "resolution_notes": "Plumber has been assigned"
}
```

#### Delete Complaint (Admin only)
```http
DELETE /api/complaints/1
Authorization: Bearer <access_token>
```

---

### Voting & Comments

#### Vote on Complaint
```http
POST /api/complaints/1/vote
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "vote_type": "up"
}
```

#### Add Comment
```http
POST /api/complaints/1/comments
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "content": "I also noticed this issue yesterday"
}
```

#### Get Comments
```http
GET /api/complaints/1/comments
Authorization: Bearer <access_token>
```

---

### Dashboard & Analytics

#### Get Dashboard Stats (Admin)
```http
GET /api/dashboard/stats
Authorization: Bearer <access_token>
```

**Response:**
```json
{
  "data": {
    "total_complaints": 156,
    "pending": 42,
    "in_progress": 28,
    "resolved": 78,
    "rejected": 8,
    "total_users": 89
  }
}
```

#### Get Leaderboard
```http
GET /api/leaderboard?limit=10
Authorization: Bearer <access_token>
```

---

### Error Responses

| Status Code | Description |
|-------------|-------------|
| 400 | Bad Request - Invalid input |
| 401 | Unauthorized - Invalid/missing token |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource doesn't exist |
| 500 | Server Error |

---

## 🗄️ Database Schema

### Entity Relationship Diagram

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│    User     │────<│  Complaint  │>────│   Society   │
└─────────────┘     └─────────────┘     └─────────────┘
      │                   │
      │    ┌──────────────┼──────────────┐
      │    │              │              │
      ▼    ▼              ▼              ▼
┌─────────────┐   ┌─────────────┐  ┌─────────────┐
│    Vote     │   │   Comment   │  │  Evidence   │
└─────────────┘   └─────────────┘  └─────────────┘
```

### Key Models

| Model | Description | Key Fields |
|-------|-------------|------------|
| **User** | System users | id, email, password_hash, name, karma_points, roles |
| **Society** | Housing societies | id, name, address, total_flats |
| **Complaint** | Filed complaints | id, title, description, category, priority, status, user_id |
| **ComplaintVote** | User votes | id, user_id, complaint_id, vote_type |
| **ComplaintComment** | Comments | id, content, user_id, complaint_id |
| **ComplaintEvidence** | Attachments | id, filename, filepath, complaint_id |
| **Notification** | User notifications | id, user_id, message, is_read |
| **KarmaLog** | Karma history | id, user_id, points, reason |

---

## 🔑 Demo Accounts

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@padosipolitics.com | password123 |
| Secretary | secretary@greenvalley.com | password123 |
| Resident | resident1@greenvalley.com | password123 |

---

## 📁 Project Structure

```
padosi-politics-local/
├── backend/
│   ├── app/
│   │   ├── __init__.py      # App factory
│   │   ├── models/          # SQLAlchemy models
│   │   ├── routes/          # API endpoints
│   │   ├── services/        # Business logic
│   │   └── utils/           # Helpers
│   ├── config.py            # Configuration
│   ├── requirements.txt     # Python dependencies
│   ├── seed_db.py          # Database seeder
│   └── run.py              # Entry point
│
├── frontend/
│   ├── src/
│   │   ├── components/      # Vue components
│   │   ├── views/           # Page components
│   │   ├── stores/          # Pinia stores
│   │   ├── services/        # API services
│   │   └── router/          # Vue Router
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

---

## 🔧 Configuration

### Backend (.env)
```env
FLASK_ENV=development
SECRET_KEY=your-secret-key
JWT_SECRET_KEY=your-jwt-secret
DATABASE_URL=sqlite:///padosi.db
CELERY_ENABLED=false
```

### Frontend (.env.development)
```env
VITE_API_URL=/api
```

---

## 📜 License

MIT License

---

## 👨‍💻 Author

**Aaryan (23F2003700)**  
IIT Madras BS in Data Science & Applications  
Application Development I & II Project
