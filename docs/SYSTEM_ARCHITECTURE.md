# AZURE ONE ERP
## System Architecture

**Version:** 0.1.0-alpha

**Architecture Pattern:** Clean Architecture (Layered Architecture)

**Technology Stack:** Flutter + FastAPI + PostgreSQL

---

# 1. Architecture Overview

AZURE ONE follows a modular, scalable, and maintainable architecture.

The application is divided into three primary layers:

- Presentation Layer
- Business Logic Layer
- Data Layer

This separation ensures maintainability, scalability, and ease of testing.

---

# 2. High-Level Architecture

```
+--------------------------------------------------+
|                  Flutter Frontend                |
|--------------------------------------------------|
| Authentication                                   |
| Dashboard                                        |
| CRM                                              |
| FuturePath Consultancy                           |
| Finance                                          |
| Tax & GST                                        |
| CSC                                              |
| Reports                                          |
| AI Assistant                                     |
+--------------------------------------------------+
                     │
                     │ REST API (HTTPS)
                     ▼
+--------------------------------------------------+
|                FastAPI Backend                   |
|--------------------------------------------------|
| Authentication Service                           |
| User Management                                  |
| CRM Service                                      |
| Visa Service                                     |
| Finance Service                                  |
| Tax Service                                      |
| CSC Service                                      |
| AI Service                                       |
| Report Service                                   |
+--------------------------------------------------+
                     │
                     ▼
+--------------------------------------------------+
|                PostgreSQL Database               |
|--------------------------------------------------|
| Users                                            |
| Customers                                        |
| Visa Cases                                       |
| Tax Records                                      |
| Finance                                          |
| Reports                                          |
| Audit Logs                                       |
+--------------------------------------------------+
```

---

# 3. Frontend Architecture

The Flutter application follows feature-based architecture.

```
lib/
│
├── app/
├── core/
├── features/
├── shared/
└── main.dart
```

Each feature contains:

- Page
- Controller
- State
- Widgets
- Service
- Model

---

# 4. Backend Architecture

The backend is developed using FastAPI.

```
backend/
│
├── api/
├── core/
├── models/
├── services/
├── repositories/
├── database/
└── main.py
```

---

# 5. Database Architecture

Database Engine:

- PostgreSQL

Major Entities:

- Users
- Roles
- Customers
- Leads
- Visa Applications
- Income Tax
- GST
- Finance
- Reports
- Audit Logs

---

# 6. Communication Flow

```
Flutter UI
      │
      ▼
Controller
      │
      ▼
Service
      │
      ▼
REST API
      │
      ▼
FastAPI
      │
      ▼
PostgreSQL
```

---

# 7. Security Architecture

Authentication

- JWT Authentication
- Refresh Tokens
- Role-Based Access Control (RBAC)

Authorization

- Module-level permissions
- Screen-level permissions
- Action-level permissions

Audit

- Login History
- Activity Logs
- Error Logs

---

# 8. Deployment Architecture

Frontend

- Windows Desktop
- Web
- Android
- iOS (Future)

Backend

- Docker
- Ubuntu Linux
- Nginx
- FastAPI (Uvicorn)

Database

- PostgreSQL

---

# 9. Logging & Monitoring

Application Logs

- User Activity
- Error Logs
- Authentication Logs

Monitoring

- API Health
- Database Health
- System Performance

---

# 10. Future Scalability

The architecture supports future expansion, including:

- Multi-company support
- Multi-branch operations
- Cloud deployment
- AI integrations
- Third-party APIs
- Mobile applications