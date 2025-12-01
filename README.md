# SDG Assessment Tool

**UN Sustainable Development Goals Assessment Platform for Architecture Projects**

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)](https://www.python.org/downloads/)
[![Flask Version](https://img.shields.io/badge/flask-2.3.3-green)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Installation](#installation)
- [Configuration](#configuration)
- [Database Setup](#database-setup)
- [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [API Documentation](#api-documentation)
- [Integration Guide](#integration-guide)
- [Deployment](#deployment)
- [Testing](#testing)
- [Contributing](#contributing)
- [Support](#support)

---

## 🌍 Overview

The **SDG Assessment Tool** is a comprehensive web-based platform designed to evaluate architectural projects against the United Nations' 17 Sustainable Development Goals (SDGs). This tool enables architects, urban planners, and sustainability consultants to:

- Systematically assess project alignment with UN SDGs
- Generate detailed sustainability reports
- Track progress across multiple projects
- Access curated resources for sustainable design
- Export assessment results for stakeholder review

**Target Users:**
- Architecture firms and individual architects
- Urban planning organizations
- Sustainability consultants
- Educational institutions (architecture schools)
- Government agencies evaluating development projects

---

## ✨ Features

### Core Functionality

#### 🔐 User Management
- Secure user registration and authentication
- Role-based access control (Admin/User)
- Session-based authorization
- Password reset functionality (email-based)

#### 📊 Project Management
- Create and manage multiple architecture projects
- Track project metadata (type, location, size, status)
- Associate multiple assessments with each project
- Project lifecycle management (draft → in progress → completed)

#### 📝 Multi-Step Assessment Workflow
**Step 1: Basic Needs (SDGs 1, 2, 3, 6)**
- No Poverty
- Zero Hunger
- Good Health and Well-being
- Clean Water and Sanitation

**Step 2: Enablers and Opportunities (SDGs 4, 5, 8, 10)**
- Quality Education
- Gender Equality
- Decent Work and Economic Growth
- Reduced Inequality

**Step 3: Sustainable Infrastructure (SDGs 7, 9, 11, 12)**
- Affordable and Clean Energy
- Industry, Innovation and Infrastructure
- Sustainable Cities and Communities
- Responsible Consumption and Production

**Step 4: Environmental Stewardship (SDGs 13, 14, 15)**
- Climate Action
- Life Below Water
- Life on Land

**Step 5: Governance and Collaboration (SDGs 16, 17)**
- Peace, Justice and Strong Institutions
- Partnerships for the Goals

#### 📈 Assessment Features
- Numerical scoring system (0-5 scale) for each SDG
- Text notes and observations for qualitative data
- Progress tracking across assessment steps
- Overall sustainability score calculation
- Assessment versioning and history

#### 📚 Educational Resources
- Curated links to UN SDG documentation
- Architecture-specific application examples
- Best practice guides and case studies
- Interactive learning materials

#### 📤 Export & Reporting
- Assessment results summary
- PDF export capability (foundation)
- Excel export for data analysis (foundation)
- Shareable assessment reports

---

## 🛠️ Technology Stack

### Backend
- **Framework:** Flask 2.3.3
- **Language:** Python 3.8+
- **ORM:** SQLAlchemy 3.1.1
- **Database Migrations:** Flask-Migrate 4.0.5
- **Authentication:** Flask-Login 0.6.3
- **Form Validation:** Flask-WTF 1.2.1
- **Email:** Flask-Mail 0.9.1

### Database
- **Development:** SQLite
- **Production:** PostgreSQL 12+ (recommended) or MySQL 8+

### Frontend
- **Template Engine:** Jinja2
- **HTML/CSS/JavaScript:** Standard web technologies
- **Framework Compatibility:** Bootstrap-ready structure

### Security
- **Password Hashing:** Werkzeug Security (PBKDF2)
- **CSRF Protection:** Flask-WTF
- **Session Management:** Flask secure sessions
- **Environment Variables:** python-dotenv

### Deployment
- **WSGI Server:** Gunicorn 21.2.0
- **Containerization:** Docker-ready
- **Process Management:** Supervisor/systemd compatible

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                          │
│  (Web Browser - Desktop/Mobile)                              │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTP/HTTPS
┌──────────────────────▼──────────────────────────────────────┐
│                   Application Layer                          │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Flask Application (app.py / app_simple.py)            │ │
│  │  - Routing & Request Handling                          │ │
│  │  - Authentication & Authorization                      │ │
│  │  - Business Logic                                      │ │
│  └────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Blueprints/Routes                                     │ │
│  │  - auth_bp: Authentication routes                      │ │
│  │  - main_bp: Landing pages                              │ │
│  │  - projects_bp: Project CRUD operations                │ │
│  │  - assessments_bp: Assessment workflow                 │ │
│  └────────────────────────────────────────────────────────┘ │
└──────────────────────┬──────────────────────────────────────┘
                       │ SQLAlchemy ORM
┌──────────────────────▼──────────────────────────────────────┐
│                    Data Layer                                │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Database (SQLite/PostgreSQL/MySQL)                    │ │
│  │  - users: User accounts and authentication             │ │
│  │  - projects: Architecture project data                 │ │
│  │  - assessments: Assessment metadata                    │ │
│  │  - sdg_goals: 17 SDG reference data                    │ │
│  │  - sdg_scores: Assessment scores per SDG               │ │
│  │  - sdg_actions: Action items and recommendations       │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## 📥 Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Virtual environment tool (venv/virtualenv)
- PostgreSQL 12+ (for production) or SQLite (development)
- Git

### Step 1: Clone Repository
```bash
git clone https://github.com/yourusername/SDG_Assessment_tool.git
cd SDG_Assessment_tool
```

### Step 2: Create Virtual Environment
```bash
# Linux/macOS
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

### Step 3: Install Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the project root:

```bash
# Flask Configuration
FLASK_APP=app.py
FLASK_ENV=development  # Change to 'production' for production
SECRET_KEY=your-secure-random-secret-key-here

# Database Configuration
# Development (SQLite)
DATABASE_URL=sqlite:///instance/sdg_assessment.db

# Production (PostgreSQL)
# DATABASE_URL=postgresql://username:password@localhost:5432/sdg_assessment

# Production (MySQL)
# DATABASE_URL=mysql://username:password@localhost:3306/sdg_assessment

# Mail Server Configuration (for password reset)
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=true
MAIL_USERNAME=your-email@example.com
MAIL_PASSWORD=your-app-specific-password
MAIL_DEFAULT_SENDER=noreply@sdgassessment.org

# Security
SECURITY_PASSWORD_SALT=your-password-salt-here

# File Upload
UPLOAD_FOLDER=uploads
MAX_CONTENT_LENGTH=16777216  # 16MB in bytes
```

### Generate Secret Key
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

---

## 🗄️ Database Setup

### Initialize Database

```bash
# Create instance directory
mkdir -p instance

# Run initialization script
python init_db.py
```

This will:
- Create all required tables
- Populate SDG reference data (17 goals)
- Create default admin user (email: admin@example.com, password: admin123)

### Database Migrations

```bash
# Initialize migrations (first time only)
flask db init

# Create migration
flask db migrate -m "Description of changes"

# Apply migration
flask db upgrade

# Rollback migration
flask db downgrade
```

### Check Database
```bash
python check_db.py
```

### Fix Database Issues
```bash
python fix_db.py
```

---

## 🚀 Running the Application

### Development Server

**Option 1: Using Flask CLI**
```bash
flask run
# Access at: http://127.0.0.1:5000
```

**Option 2: Using Python**
```bash
python run.py
```

**Option 3: Using Simple App (for testing)**
```bash
python app_simple.py
```

### Production Server

```bash
# Using Gunicorn (Linux/macOS)
gunicorn -w 4 -b 0.0.0.0:8000 "app:create_app()"

# With more options
gunicorn -w 4 -b 0.0.0.0:8000 --timeout 120 --access-logfile - "app:create_app()"
```

### Docker Deployment

```bash
# Build image
docker build -t sdg-assessment-tool .

# Run container
docker run -d -p 8000:8000 --name sdg-tool sdg-assessment-tool
```

---

## 📁 Project Structure

```
SDG_Assessment_tool/
│
├── app.py                      # Application factory
├── app_simple.py               # Simplified standalone app
├── config.py                   # Configuration classes
├── run.py                      # Application entry point
├── init_db.py                  # Database initialization
├── check_db.py                 # Database verification
├── fix_db.py                   # Database repair utility
├── requirements.txt            # Python dependencies
├── .env                        # Environment variables (not in git)
├── .gitignore                  # Git ignore rules
│
├── app/                        # Application package (blueprint structure)
│   ├── __init__.py
│   ├── models/                 # Database models
│   │   ├── user.py
│   │   ├── project.py
│   │   ├── assessment.py
│   │   └── sdg.py
│   │
│   ├── routes/                 # Route blueprints
│   │   ├── auth.py             # Authentication routes
│   │   ├── main.py             # Main/landing pages
│   │   ├── projects.py         # Project management
│   │   └── assessments.py      # Assessment workflow
│   │
│   ├── templates/              # Jinja2 templates
│   │   ├── base.html
│   │   ├── index.html
│   │   ├── auth/               # Authentication templates
│   │   ├── projects/           # Project templates
│   │   └── assessments/        # Assessment templates
│   │
│   └── static/                 # Static files
│       ├── css/
│       ├── js/
│       └── images/
│
├── instance/                   # Instance-specific files (not in git)
│   └── sdg_assessment.db       # SQLite database
│
├── uploads/                    # User uploads (not in git)
│
├── migrations/                 # Database migrations
│
└── tests/                      # Test suite
    ├── test_auth.py
    ├── test_projects.py
    └── test_assessments.py
```

---

## 📚 API Documentation

### Authentication Endpoints

```
POST   /auth/register          # User registration
POST   /auth/login             # User login
GET    /auth/logout            # User logout
POST   /auth/forgot-password   # Password reset request
POST   /auth/reset-password/<token>  # Password reset
```

### Project Endpoints

```
GET    /projects               # List all projects
POST   /projects/new           # Create new project
GET    /projects/<id>          # View project details
POST   /projects/<id>/edit     # Edit project
POST   /projects/<id>/delete   # Delete project
```

### Assessment Endpoints

```
GET/POST  /projects/<project_id>/assessments/step1  # Assessment Step 1
GET/POST  /projects/<project_id>/assessments/<assessment_id>/step2  # Step 2
GET/POST  /projects/<project_id>/assessments/<assessment_id>/step3  # Step 3
GET/POST  /projects/<project_id>/assessments/<assessment_id>/step4  # Step 4
GET/POST  /projects/<project_id>/assessments/<assessment_id>/step5  # Step 5
GET       /assessments/<id>                         # View assessment
GET/POST  /assessments/<id>/edit                    # Edit assessment
POST      /assessments/<id>/finalize                # Finalize assessment
GET       /assessments/<id>/export_pdf              # Export as PDF
```

---

## 🔌 Integration Guide

### Iframe Integration

```html
<iframe
  src="https://your-domain.com/projects/1/assessments/step1"
  width="100%"
  height="800px"
  frameborder="0">
</iframe>
```

### API Integration

The application can be extended to provide RESTful API endpoints. Contact for API access documentation.

### SSO Integration

Supports integration with:
- OAuth 2.0
- SAML 2.0
- LDAP/Active Directory

See integration documentation for implementation details.

---

## 🌐 Deployment

### Production Checklist

- [ ] Set `FLASK_ENV=production` in `.env`
- [ ] Generate secure `SECRET_KEY`
- [ ] Configure production database (PostgreSQL/MySQL)
- [ ] Set up SSL/TLS certificates
- [ ] Configure email server for password reset
- [ ] Set up database backups
- [ ] Configure logging and monitoring
- [ ] Set up reverse proxy (Nginx/Apache)
- [ ] Configure firewall rules
- [ ] Set up automated backups
- [ ] Enable CSRF protection
- [ ] Configure session timeout
- [ ] Set up error tracking (Sentry, etc.)

### Nginx Configuration Example

```nginx
server {
    listen 80;
    server_name sdg-assessment.yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /static {
        alias /path/to/SDG_Assessment_tool/app/static;
        expires 30d;
    }
}
```

---

## 🧪 Testing

### Run Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app tests/

# Run specific test file
pytest tests/test_auth.py

# Verbose output
pytest -v
```

### Manual Testing

Default admin credentials (change immediately):
- Email: `admin@example.com`
- Password: `admin123`

---

## 👥 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 📞 Support

For questions, issues, or feature requests:

- **Email:** support@sdgassessment.org
- **Issues:** [GitHub Issues](https://github.com/yourusername/SDG_Assessment_tool/issues)
- **Documentation:** [Wiki](https://github.com/yourusername/SDG_Assessment_tool/wiki)

---

## 🙏 Acknowledgments

- United Nations Sustainable Development Goals
- Union Internationale des Architectes (UIA)
- Flask and Python community
- All contributors and testers

---

## 📊 Database Schema

See [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) for detailed database structure and entity relationships.

---

**Version:** 1.0.0
**Last Updated:** December 1, 2025
**Maintained by:** [Your Organization Name]