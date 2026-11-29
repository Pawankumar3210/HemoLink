# HemoLink - Team Handbook

**Project Name:** HemoLink  
**Tagline:** Connecting Donors. Saving Lives.  
**Type:** Academic DevOps / Web Application Project  
**Purpose:** A simple, secure platform that connects blood donors and recipients through consent-based contact.

---

## 1. Project Overview

HemoLink is a blood donor registration and search portal. It helps people who need blood find voluntary donors in a structured way, instead of relying on scattered messages, social media posts, or personal contacts.

### Simple idea
- **Donors** register, create a profile, and choose whether they are visible in search.
- **Recipients** search for donors by blood group and location, then send a contact request.
- **Donors decide** whether to accept or decline the request.
- **Phone number is shared only after donor consent** (when the donor accepts).
- **Admins** monitor and moderate the platform.

> **Important:** HemoLink is an academic coordination project. It is **not** a blood bank, hospital, medical authority, or emergency service. It does **not** verify medical eligibility for donation.

---

## 2. Problem Statement

When someone urgently needs blood, people often:
- Message friends/family randomly
- Forward social media posts
- Call multiple people without knowing who is available
- Struggle to find the right blood group nearby
- Share contact details publicly without privacy control

This causes delays, confusion, outdated information, and privacy risks. HemoLink provides one organized, searchable, consent-based platform to improve coordination.

---

## 3. Project Objectives

1. **Easy donor registration** - Allow donors to create an account and profile quickly.
2. **Organized donor profiles** - Store blood group, location, availability, and basic details.
3. **Smart donor search** - Let recipients search by blood group, state, city, availability, and name.
4. **Availability management** - Let donors update availability and search visibility.
5. **Blood request management** - Let recipients post, edit, cancel, and fulfill blood requests.
6. **Consent-based contact** - Share donor phone number only after donor accepts a request.
7. **Admin moderation** - Allow admins to monitor users, requests, contacts, notices, and audit logs.
8. **Privacy and security** - Protect user data with role checks, CSRF protection, secure sessions, validation, and safe design.
9. **DevOps lifecycle** - Include testing, code quality checks, Docker, CI/CD, and deployment documentation.

---

## 4. SDG 3 Alignment (Good Health and Well-being)

HemoLink supports **UN Sustainable Development Goal 3: Good Health and Well-being**.

### How it supports SDG 3
- Makes it easier to find voluntary blood donors.
- Reduces time wasted in informal/unorganized coordination.
- Encourages responsible, consent-based communication.
- Supports community health coordination through digital tools.

### What it does NOT claim
- It does not provide medical advice.
- It does not verify donor medical eligibility.
- It does not replace blood banks, hospitals, or emergency services.

---

## 5. User Roles and Permissions

| Role | Who they are | Main access |
|---|---|---|
| **Guest (Not logged in)** | Any visitor | View public pages, register, login |
| **Donor** | Person willing to donate blood | Manage profile/availability, view blood requests, accept/decline contact requests |
| **Recipient** | Person looking for blood donor | Search donors, post blood requests, send/track contact requests |
| **Admin** | Platform moderator/administrator | Manage users, donors, requests, contacts, notices, audit log, system info |

### Important permission rules
- Donors cannot use recipient-only features like creating blood requests or searching donor directory as a recipient.
- Recipients cannot use donor-only features like donor availability inbox.
- Admins are created through CLI only (no public admin registration).
- Protected pages require login and correct role.

---

## 6. Features (Detailed)

### 6.1 Public / Guest Features
- **Home page** - Project intro, call-to-action buttons, live stats, how it works, blood group cards.
- **About page** - What HemoLink is and why it exists.
- **How it works** - Simple step-by-step explanation.
- **SDG 3 page** - Explains alignment with UN SDG 3.
- **Privacy Policy** - Privacy and data handling information.
- **Terms of Use** - Rules and disclaimers.
- **Register** - Choose donor or recipient account.
- **Login** - Sign in to dashboard.
- **Forgot/Reset password** - Password reset flow (when email delivery is configured).
- **Health endpoints** - `/health/live` and `/health/ready` for deployment/monitoring.

### 6.2 Donor Features
- **Donor Dashboard** - Quick overview: pending requests, accepted requests, notifications, availability, profile summary.
- **My Profile** - View donor profile details.
- **Edit Profile** - Update blood group, age, gender, state, city, donation date, visibility settings.
- **Availability** - Set status: Available, Temporarily unavailable, Unavailable.
- **Search Visibility** - Choose whether donor appears in recipient search.
- **Contact Requests Inbox** - View recipient contact requests.
- **Accept/Decline Request** - Donor decides whether to share contact.
- **Revoke Access** - Donor can remove recipient access after accepting.
- **History** - View past contact request actions.
- **Open Blood Requests** - View recipient blood requests (can filter by blood group/state).
- **Notifications** - See updates related to requests/contact.
- **Account Settings** - Update account details, change password, delete account.

### 6.3 Recipient Features
- **Recipient Dashboard** - Overview of open requests, fulfilled requests, pending/accepted contacts, quick search.
- **Find Donors** - Search donors by:
  - Blood group
  - State
  - City
  - Availability
  - Donor name
  - Sorting/pagination
- **Donor Detail** - View donor public profile (no private contact until accepted).
- **Send Contact Request** - Send message/request to donor.
- **Blood Requests** - Create, view, edit, cancel, fulfill blood requests.
- **Contact Tracking** - Track status of sent contact requests.
- **Withdraw Request** - Withdraw pending contact request.
- **Notifications** - Receive updates when donor responds/status changes.
- **Account Settings** - Update account, password, delete account.

### 6.4 Admin Features
- **Admin Dashboard** - Live platform statistics.
- **User Management** - View users, suspend/reactivate accounts.
- **Donor Management** - View donor profiles and status.
- **Blood Request Management** - Review and moderate requests.
- **Contact Request Management** - Monitor contact workflow.
- **Audit Log** - Track important admin/system actions.
- **Notices** - Broadcast notices to users.
- **System Page** - View system/app status information.

---

## 7. Key Workflows (Simple)

### 7.1 Registration & Login
1. User clicks **Get started**.
2. Chooses **I want to donate** (Donor) or **I need a donor** (Recipient).
3. Fills registration form and submits.
4. Logs in with email and password.
5. Gets redirected to role-specific dashboard.

### 7.2 Donor Search & Contact (Consent Flow)
1. Recipient logs in and opens **Find donors**.
2. Applies filters (blood group, state, city, etc.).
3. Opens donor profile and sends contact request.
4. Donor sees request in **Contact requests**.
5. Donor **Accepts** or **Declines**.
6. If accepted, recipient can see donor phone number.
7. Donor can later **Revoke access** if needed.

### 7.3 Blood Request Lifecycle
1. Recipient creates a blood request (blood group, units, location, urgency, date, notes).
2. Request appears as **Open**.
3. Donors can view open requests.
4. Recipient can **Edit**, **Cancel**, or mark **Fulfilled**.
5. Admin can moderate/reject requests if needed.

### 7.4 Account Safety Flow
- Suspended/deleted users cannot continue using protected features.
- Password reset tokens are time-limited and single-use (when email is configured).
- Account deletion anonymizes personal data.

---

## 8. Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | HTML5, CSS3, Vanilla JavaScript, Jinja2 | UI pages, styling, small interactions, server-rendered templates |
| **Backend** | Python 3.12, Flask | Web app framework, routing, server logic |
| **Flask Extensions** | Flask-SQLAlchemy, Flask-Migrate, Flask-Login, Flask-WTF | ORM, migrations, login/session, CSRF protection |
| **Database** | MySQL 8 (production), SQLite (local tests/demo fallback) | Data storage |
| **DB Driver** | PyMySQL | MySQL connection from Python |
| **Server** | Gunicorn | Production WSGI server |
| **Config** | python-dotenv | Environment variable loading from `.env` |
| **Testing** | Pytest, pytest-cov | Automated tests and coverage |
| **Code Quality** | Flake8, Black | Linting and formatting |
| **DevOps** | Git, GitHub, GitHub Actions, Docker, Docker Compose | Version control, CI/CD, containerization |
| **Deployment** | Vercel (demo setup) / Render+Managed MySQL (documented production path) | Hosting |

---

## 9. Project Structure (Simple)

```text
HemoLink/
├── app/                      # Main application code
│   ├── auth/                 # Login, register, logout, password reset
│   ├── main/                 # Public pages, health checks
│   ├── dashboard/            # Role dashboards, account settings
│   ├── donors/               # Donor profile, availability, search
│   ├── blood_requests/       # Create/manage blood requests
│   ├── contact/              # Contact request workflow
│   ├── notifications/        # Notifications
│   ├── admin/                # Admin moderation and management
│   ├── services/             # Business logic & validation
│   ├── models/               # Database models
│   ├── templates/            # HTML/Jinja templates
│   ├── static/               # CSS, JS, images, favicon
│   └── utils/                # Helpers (security, decorators, rate limit, etc.)
├── migrations/               # Database migrations (Alembic)
├── tests/                    # Pytest test suite
├── docs/                     # Documentation
├── scripts/                  # Utility scripts (smoke test, wait for DB etc.)
├── .github/workflows/        # CI/CD workflows
├── api/index.py              # Vercel Python entrypoint
├── vercel.json               # Vercel config
├── Dockerfile                # Docker image build
├── docker-compose.yml        # Local Docker services
├── requirements.txt          # Runtime dependencies
├── requirements-dev.txt      # Dev/test dependencies
└── README.md                 # Project readme
```

---

## 10. Database Overview

HemoLink uses relational tables (MySQL in production; SQLite for tests/demo fallback).

### Main tables
| Table | Purpose |
|---|---|
| `users` | All user accounts (donor/recipient/admin), auth info, status |
| `donor_profiles` | Donor-specific details (blood group, location, availability, visibility) |
| `blood_requests` | Recipient blood requests and statuses |
| `contact_requests` | Donor-recipient contact workflow and consent status |
| `notifications` | In-app notifications for users |
| `audit_logs` | Admin/system action history |
| `password_reset_tokens` | Hashed, expiring, single-use password reset tokens |

### Important relationships (simple)
- One **User (donor)** can have one **Donor Profile**.
- One **Recipient User** can create many **Blood Requests**.
- One **Recipient** can send many **Contact Requests** to donors.
- One **User** can receive many **Notifications**.
- **Audit Logs** record important actions by actors.

---

## 11. Security and Privacy

### Security measures used
- **Password hashing** - Passwords are hashed (not stored as plain text).
- **CSRF protection** - Forms use CSRF tokens.
- **Role-based access control** - Server checks user role on protected routes.
- **Ownership checks** - Users can only access/modify their own allowed records.
- **Input validation** - Server validates form inputs and controlled values.
- **Safe redirects** - Only same-site `next` paths allowed.
- **Rate limiting** - Limits sensitive actions like login/register/reset.
- **Security headers** - CSP, X-Frame-Options, nosniff, Referrer-Policy, etc.
- **Session security** - HttpOnly, SameSite cookies; secure settings in production.
- **No secrets in code** - Secrets should be stored in environment variables.

### Privacy measures used
- Donor phone/email are **not publicly exposed** in search.
- Donor phone number is visible to recipient **only after donor accepts** contact request.
- Donor can revoke access later.
- Account deletion anonymizes personal details.
- Logs avoid sensitive personal information.

---

## 12. Environment Variables (Important)

Create `.env` from `.env.example` and set values safely.

| Variable | Example / Notes | Important |
|---|---|---|
| `APP_ENV` | `development`, `testing`, `production` | Controls config behavior |
| `SECRET_KEY` | Long random string | Required in production |
| `DATABASE_URL` | `mysql+pymysql://...` | Main DB connection |
| `TEST_DATABASE_URL` | test DB URL | Use only test DB for tests |
| `ALLOW_DEMO_LOGIN` | `1` or `0` | Enables demo login mode |
| `DEMO_LOGIN_PASSWORD` | `demo1234` | Demo password (demo mode only) |
| `DEMO_DATABASE_URL` | optional sqlite/mysql URL | Optional demo DB override |
| `SESSION_COOKIE_SECURE` | `true` in production HTTPS | Secure cookies |
| `RATELIMIT_ENABLED` | `true/false` | Request rate limiting |
| `LOG_LEVEL` | `INFO`, `DEBUG` etc. | Logging verbosity |
| `LOG_JSON` | `true` in production | JSON logs |
| `MAIL_SERVER` etc. | SMTP settings | Needed for real password reset emails |

> **Never commit `.env` or secrets to GitHub.** If a password/token is exposed, rotate it immediately.

---

## 13. How to Run Locally (Simple)

### Option A: Quick local run
1. **Clone repo and enter folder**
   ```bash
   git clone https://github.com/Pawankumar3210/HemoLink.git
   cd HemoLink
   ```
2. **Create virtual environment**
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```
3. **Install dependencies**
   ```bash
   pip install -r requirements-dev.txt
   ```
4. **Create env file**
   ```bash
   cp .env.example .env
   ```
5. **Set required env values** (`SECRET_KEY`, `DATABASE_URL` etc.)
6. **Run migrations**
   ```bash
   flask --app run db upgrade
   ```
7. **Create admin (optional)**
   ```bash
   flask --app run create-admin
   ```
8. **Start app**
   ```bash
   flask --app run run --debug
   ```
9. Open: `http://127.0.0.1:5000`

---

## 14. Docker Setup (Simple)

1. Copy env file:
   ```bash
   cp .env.example .env
   ```
2. Set `SECRET_KEY` and DB passwords in `.env`.
3. Start containers:
   ```bash
   docker compose up --build
   ```
4. App runs at: `http://localhost:8000`
5. Create admin:
   ```bash
   docker compose exec web flask --app run create-admin
   ```
6. Stop containers:
   ```bash
   docker compose down
   ```

> `docker compose down -v` deletes DB volume/data. Use carefully.

---

## 15. Testing and Code Quality

### Run tests
```bash
pytest
```

### Run tests with coverage
```bash
pytest --cov=app --cov-report=term-missing
```

### Lint and format
```bash
flake8 app tests scripts run.py
black .
black --check .
```

### What testing covers
- Authentication and authorization
- Donor/recipient/admin flows
- Search and validation
- Blood request lifecycle
- Contact consent workflow
- Notifications
- Security behaviors (CSRF, headers, safe redirects, etc.)

---

## 16. CI/CD and DevOps

### CI (GitHub Actions)
Typical CI checks include:
- Lint/format checks
- Tests (with coverage threshold)
- Migration checks
- Docker build/smoke test (depending on workflow)

### CD / Deployment Workflow
- Deploy workflow runs after CI passes (as configured).
- Production deployment should include migration + smoke checks.
- Health endpoints help verify app readiness.

### DevOps practices used
- Git version control
- Branch/commit discipline
- Automated tests and quality gates
- Containerization with Docker
- Environment-based configuration
- Deployment documentation

---

## 17. Deployment Notes

### Current Demo Deployment (Vercel)
- Vercel is used for demo hosting.
- Demo mode can be enabled with:
  - `ALLOW_DEMO_LOGIN=1`
  - `DEMO_LOGIN_PASSWORD=demo1234`
  - `SECRET_KEY` set
  - `APP_ENV=production`
- In demo mode, app can use temporary SQLite DB (especially on serverless).
- **Vercel serverless limitation:** filesystem/storage can be ephemeral. Demo data may not persist across instances/cold starts.

### Production-style Deployment (Recommended)
- Use a proper managed MySQL/Postgres database for persistent data.
- Run migrations during deployment/release process.
- Set secure production env vars (`SECRET_KEY`, secure cookies, logging, mail, etc.).
- Do not use demo mode in real production.

---

## 18. Demo Login Guide (For Team Testing)

### Demo credentials
- **Email:** any email (example: `donor@test.com`, `recipient@test.com`)
- **Password:** `demo1234` (unless changed by `DEMO_LOGIN_PASSWORD`)

### Quick demo steps
1. Open the deployed site.
2. Click **Get started**.
3. Register/login as **Donor** in one window.
4. Register/login as **Recipient** in another window/incognito.
5. Recipient: search donor, send contact request, create blood request.
6. Donor: check open requests, accept/decline contact request.
7. Recipient: confirm status/phone visibility after acceptance.
8. Sign out: should return to home page.

### Demo limitations
- Demo data may be temporary on Vercel.
- Two browser windows may not always see same data if they hit different serverless instances.

---

## 19. Known Limitations

- **Not a medical system** - No medical eligibility verification.
- **Demo storage on Vercel is ephemeral** - Data may reset.
- **In-process rate limiter** - Not ideal for multi-instance scaling; Redis/shared store is better.
- **Email setup required for real reset emails** - Without SMTP, password reset by email is limited/dev-only.
- **No real-time chat** - Contact is request/response workflow, not live chat.
- **State/city model is simple** - India-focused state list and text city input.
- **No map/GPS distance search** - Location is state/city based.
- **No email/SMS verification** - Can be added in future.

---

## 20. Future Scope / Enhancements

- **Email/SMS notifications** for request updates and urgent needs.
- **Email verification and OTP verification** for better account trust.
- **Donor eligibility/reminder system** (self-reported reminders, not medical verification).
- **Map-based search** and distance/nearby donor matching.
- **Hospital/blood bank integration** for verified requests.
- **Real-time updates** (WebSockets) for notifications/status changes.
- **Advanced admin analytics** (charts, reports, exports).
- **Multi-language support** for wider accessibility.
- **PWA/mobile app support** for better mobile experience.
- **Stronger production infrastructure** (managed DB, Redis rate limiting, background jobs, monitoring).

---

## 21. Quick Glossary

| Term | Simple meaning |
|---|---|
| **Donor** | A person willing to donate blood |
| **Recipient** | A person who needs blood / looking for donor |
| **Blood Request** | A request posted by recipient describing blood need |
| **Contact Request** | A message/request sent by recipient to donor |
| **Consent-based contact** | Donor phone is shared only after donor accepts |
| **Availability** | Whether donor is available to donate now |
| **RBAC** | Role-Based Access Control (permissions by role) |
| **CSRF** | Security protection against fake cross-site form submissions |
| **Migration** | Database schema change/version update |
| **CI/CD** | Automated testing/build/deployment pipeline |

---

## 22. Team Notes (Best Practices)

- Always pull latest `main` before starting work.
- Do not commit `.env`, secrets, or credentials.
- Run tests/lint before pushing.
- Write clear commit messages.
- For demo, clearly tell users that data may reset on Vercel.
- For real production, use managed persistent DB and proper secret management.

---

## 23. Final Summary

HemoLink is a simple but powerful blood donor-recipient coordination platform built with Flask, MySQL/SQLite, and DevOps best practices. Its core strength is **privacy-first, consent-based donor contact**: recipients can find donors, but donor contact details are shared only when donors agree. The project demonstrates real-world software engineering concepts including role-based access, secure workflows, testing, Docker, CI/CD, and deployment.

