<div align="center">

# 📚 StudySync

### Book tutors and study rooms in one place.

A Django web app where University of Windsor students find real-time availability, book a professor's office hour or a Leddy Library study room, and get confirmations, reminders and calendar invites, while tutors publish slots and approve requests.

[![CI](https://github.com/Rajbeer-117/StudySync/actions/workflows/ci.yml/badge.svg)](https://github.com/Rajbeer-117/StudySync/actions)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.2-092E20?logo=django&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![Tests](https://img.shields.io/badge/tests-126%20passing-2ea44f)
![Deployed](https://img.shields.io/badge/deployed-PythonAnywhere-1D9FD7)

**[🌐 Live demo](https://vraj2003v.pythonanywhere.com)** · **[💻 Source](https://github.com/Rajbeer-117/StudySync)** · **[✅ CI runs](https://github.com/Rajbeer-117/StudySync/actions)**

*COMP 8347 · Internet Applications and Distributed Systems · University of Windsor · Group 1*

<img src="docs/screenshots/home.jpg" alt="StudySync home page" width="90%">

</div>

---

## 📑 Contents
[Overview](#-overview) · [Demo video](#-demo-video) · [Screenshots](#-screenshots) · [Course requirements](#-course-requirements) · [Features](#-features) · [Architecture](#-architecture) · [Data model](#-data-model) · [Booking flow](#-how-booking-stays-race-safe) · [Security](#-security) · [Project structure](#-project-structure) · [Run locally](#-run-locally) · [Production](#-production) · [Testing and CI](#-testing-and-ci) · [Team](#-team)

## 🎯 Overview
Office hours live on separate department pages, study rooms are booked in another system, and nobody can see who is free. StudySync puts both in one searchable, bookable place.

| Role | What they can do |
|---|---|
| 👀 **Guest** | Browse tutors and rooms, search and filter, see open slots |
| 🎓 **Student** | Book with a review step, request approval, reschedule, cancel, join waitlists, message tutors, review sessions, save favourites, export to calendar |
| 👩‍🏫 **Tutor** | Publish recurring availability, approve or decline requests, mark no-shows, add session notes, view analytics and export CSV |
| 🛠 **Admin** | Full create, edit and delete on every model in the Django admin |

## 🎬 Demo video
<div align="center">

[![Watch the StudySync demo](docs/demo/thumbnail.jpg)](docs/demo/StudySync_Bonus_Demo.mp4)

**▶ Click to watch the 7 min 38 s walkthrough**

</div>

Guest browsing and search, login, booking and approval, notifications, reschedule and cancel, file upload, dark and light themes, and the tutor dashboard, all on the live site.

## 🖼 Screenshots
| Explore and filter | Tutor profile and slots |
|---|---|
| <img src="docs/screenshots/explore.jpg" width="100%"> | <img src="docs/screenshots/tutor.jpg" width="100%"> |
| **Booking review** | **Pending approval** |
| <img src="docs/screenshots/review.jpg" width="100%"> | <img src="docs/screenshots/pending.jpg" width="100%"> |
| **Tutor dashboard** | **Manage availability** |
| <img src="docs/screenshots/professor.jpg" width="100%"> | <img src="docs/screenshots/slots.jpg" width="100%"> |
| **Profile and uploads** | **Django admin** |
| <img src="docs/screenshots/upload.jpg" width="100%"> | <img src="docs/screenshots/admin.jpg" width="100%"> |

<div align="center"><img src="docs/screenshots/mobile.jpg" alt="Responsive mobile view" width="30%"><br><sub>Responsive from 320 px phones up</sub></div>

## ✅ Course requirements
| # | Requirement | Where it is |
|---|---|---|
| 1 | **Authentication** | Register, login, logout, password change and reset, signed email verification, remember me, login throttling |
| 2 | **Forms, models, CRUD** | Bookings, reviews, availability slots, profiles, favourites, waitlist entries |
| 3 | **Sessions and cookies** | Recently viewed list in the session; `study_filters` cookie (HttpOnly, SameSite Lax, 30 days) |
| 4 | **Search with dropdown filter** | Explore page: keyword, category, subject, date, time, location, capacity, sort |
| 5 | **File upload** | Profile photo (JPG/PNG, ≤ 3 MB) and PDF notes (≤ 5 MB), checked by extension, file signature and size |
| 6 | **Different views for guests and users** | Guest, student, tutor and admin experiences |
| ★ | **Visual design** | Bootstrap 5.3 grid and utilities on a custom design system, light and dark themes |
| ★ | **Testing** | 126 automated tests, run on every push by GitHub Actions |

## ✨ Features
<details open>
<summary><b>Booking</b></summary>

- **Race-safe booking**: database-level availability checks, atomic transactions and row locks.
- **Review step**: your choice is held in the session for 15 minutes before you confirm.
- **Approval workflow**: Pending, Confirmed, Declined, Cancelled, No-show.
- **Reschedule, cancel and `.ics` export** with a reminder alarm.
- **Waitlist** for full slots, with an email and notification when a place opens.
- **Weekly recurring bookings** (up to 6 weeks), skipping weeks that are taken.
- **No-show tracking**: three in 60 days pauses booking.
</details>

<details>
<summary><b>Search and discovery</b></summary>

- Keyword, subject, date, time, location, capacity and Online / In person filters, sorting and pagination.
- Ctrl/⌘ + K command palette.
- Recently viewed items and a saved filter that persists for 30 days.
- Reviews and favourites, verified by completed sessions.
</details>

<details>
<summary><b>Communication</b></summary>

- In-app notification bell and email.
- Booking messages between student and tutor.
- `send_reminders` management command for 24-hour reminders.
- Session notes and meeting links for online sessions.
</details>

<details>
<summary><b>Tutor tools</b></summary>

- Recurring weekly availability and a request inbox.
- 7-week session chart and public profile.
- Analytics with spreadsheet-formula-safe CSV export.
</details>

<details>
<summary><b>Experience</b></summary>

- Responsive from 320 px phones to 4K desktops.
- Installable PWA with an offline page, safe-area, touch-target and high-contrast support.
- Dark (black / cobalt, lime touches) and light (beige / sage, burgundy touches) themes.
</details>

## 🏗 Architecture
```mermaid
flowchart LR
    B[Browser] -->|HTTPS| W[WhiteNoise + gunicorn]
    W --> U[urls.py routing]
    U --> V[views.py<br/>web layer]
    V --> S[services.py<br/>booking rules]
    V --> F[forms.py + validators.py]
    S --> M[(models.py<br/>Django ORM)]
    V --> T[Templates<br/>Bootstrap grid + custom CSS]
    M --> D[(SQLite / PostgreSQL)]
    S --> N[Notifications + email<br/>Gmail SMTP]
```
The key design choice is a **service layer**: the booking rules live in `services.py` and the views only handle the web side, so the rules can be tested on their own.

## 🗄 Data model
```mermaid
erDiagram
    USER ||--o| STUDENT : has
    USER ||--o| TUTOR : has
    TUTOR ||--o{ AVAILABILITYSLOT : offers
    ROOM  ||--o{ AVAILABILITYSLOT : offers
    STUDENT ||--o{ BOOKING : makes
    AVAILABILITYSLOT ||--o{ BOOKING : claimed_by
    BOOKING ||--o{ BOOKINGMESSAGE : has
    STUDENT ||--o{ REVIEW : writes
    TUTOR ||--o{ REVIEW : receives
    STUDENT ||--o{ FAVORITE : saves
    STUDENT ||--o{ WAITLISTENTRY : joins
    AVAILABILITYSLOT ||--o{ WAITLISTENTRY : for
    USER ||--o{ NOTIFICATION : receives
```
A database `CheckConstraint` (`slot_exactly_one_resource`) makes every slot belong to **exactly one** tutor **or** one room, never both.

## 🔒 How booking stays race-safe
```mermaid
sequenceDiagram
    participant S as Student
    participant V as View
    participant SV as services.create_booking
    participant DB as Database
    S->>V: Choose slot
    V->>S: Review page (held 15 min in session)
    S->>V: Confirm
    V->>SV: create_booking(student, slot)
    SV->>DB: BEGIN, select_for_update(slot)
    SV->>DB: slot still free? student clash?
    alt available
        SV->>DB: INSERT booking (Pending or Confirmed)
        SV-->>S: Notification
    else taken
        SV-->>S: "Another booking just took this slot"
    end
```

## 🛡 Security
| Area | Measure |
|---|---|
| Authentication | Hashed passwords, login throttling (5 failures per 15 min), signed email links that expire after 3 days |
| Requests | CSRF on every form, validated redirects, strict Content Security Policy (`'self'` only) |
| Transport and cookies | HSTS, secure HttpOnly cookies, SameSite Lax |
| Uploads | Extension, real file signature and size checked before saving |
| Data access | Every query is scoped to the logged-in user; tutors see only their own requests |
| Output | Branded error pages, spreadsheet-formula-safe CSV export |

## 📁 Project structure
```
StudySync/
├── manage.py
├── studysync/            settings, root URLs, WSGI
├── core/
│   ├── models.py         10 models + constraints
│   ├── services.py       booking rules (transactions, waitlist, analytics)
│   ├── views.py          web layer
│   ├── forms.py          forms
│   ├── validators.py     upload checks
│   ├── verification.py   signed email tokens
│   ├── security.py       CSP and headers
│   ├── templates/        HTML (Bootstrap grid + custom CSS)
│   ├── static/           CSS, JS, vendored Bootstrap
│   ├── tests.py          84 tests
│   └── tests_frontend.py 42 tests
├── Dockerfile · docker-compose.yml · gunicorn.conf.py
└── .github/workflows/ci.yml
```

## 💻 Run locally
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_demo          # optional sample data
python manage.py runserver
```
Open http://127.0.0.1:8000/.

**Demo logins** (password `Demo12345!`, demo accounts only; do not reuse this password elsewhere)

| Account | Role |
|---|---|
| `student@example.test` | Student |
| `tutor@example.test` | Dr. Ziad Kobti, approves requests |
| `advisor@example.test` | Dr. Olena Syrotkina, approves requests |

Seed data uses real University of Windsor information. Rooms are the bookable Leddy Library study rooms (group rooms 218C/D, 318A-D, 206-209, 310, 311 and 4111C for four people, plus personal study rooms), with equipment and booking rules copied from leddy.uwindsor.ca. Tutors are ten School of Computer Science faculty members; their titles, offices and research interests come from their public profile pages. The office-hour slots (three weekdays a week, three one-hour windows a day, for the next four weeks) and sample bookings are illustrative, and the faculty have not taken part in building this app.

## 🚀 Production
```bash
cp .env.example .env     # set DJANGO_SECRET_KEY, ALLOWED_HOSTS, passwords
docker compose up -d --build
```
This starts gunicorn, PostgreSQL, Redis and an hourly reminder worker. Without Docker: `pip install psycopg[binary] redis`, set the variables in `.env.example`, then:
```bash
python manage.py collectstatic --noinput && python manage.py migrate
gunicorn studysync.wsgi -c gunicorn.conf.py
```
Static files are served by WhiteNoise, and `/healthz/` is the health probe. Verify with `DJANGO_DEBUG=0 python manage.py check --deploy`.

The course demo runs on PythonAnywhere: after pulling new code, run `collectstatic`, then click **Reload** on the Web tab.

## 🧪 Testing and CI
```bash
python manage.py test        # 126 tests
```
| Suite | Tests | Covers |
|---|---|---|
| `core/tests.py` | 84 | Booking rules, permissions, forms, sessions, uploads, waitlist, analytics |
| `core/tests_frontend.py` | 42 | Templates, markup, Bootstrap integration, CSP, accessibility hooks |

GitHub Actions runs on every push and pull request: `manage.py check`, `makemigrations --check`, the full test suite, and `check --deploy`.

## 👥 Team
| Member | Main areas |
|---|---|
| **Rajbeer Kaur Dutta** | Models, admin, settings, seed data, CI, Docker |
| **Vrajkumar Patel** | Booking services, views, URLs, email verification, tests |
| **Krishkumar Patel** | Forms, security layer, error pages, registration templates |
| **Bhavya Patel** | Templates, CSS design system, JavaScript, themes |
| **Harsh Patel** | Search, sessions and cookies, upload validators, reminders |

---
<div align="center"><sub>Built for COMP 8347 at the University of Windsor. Faculty and library information is from public pages; the faculty did not take part in building this app.</sub></div>
