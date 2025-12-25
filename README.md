# 🎌 OtakuHub — Anime & Manga Platform

[![Built with Django](https://img.shields.io/badge/Built%20with-Django-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue)](https://python.org)

A modern, self-hosted anime and manga streaming/reading platform built with Django.  
📚 Read manga (via MangaDex), 📺 stream anime (via Jikan + Consumet), and track your progress — all in one place.

> ✅ **Current Status**: Phase 1 Complete — Core architecture & professional authentication system (login, register, password reset, profile).

---

## 🗺️ Project Roadmap

| Phase | Goal | Status |
|-------|------|--------|
| **Phase 1** | Core Architecture + Auth System | ✅ **Done** |
| **Phase 2** | Manga Reader (MangaDex API + Image Viewer) | 🟡 In Progress |
| **Phase 3** | Anime Streaming (Jikan + Consumet + HLS Player) | ⏳ Planned |
| **Phase 4** | Unified Search, User Profiles, Personalization | ⏳ Planned |
| **Phase 5** | Optimization, Caching, Deployment (Railway/S3/CDN) | ⏳ Planned |

---

## 🚀 Features (Planned & Implemented)

### ✅ Implemented (Phase 1)
- 🔐 Secure authentication:
  - User registration & login
  - Password reset (email-based)
  - Password change
  - Profile management (username, email, avatar)
- 🗃️ PostgreSQL database integration
- 🛡️ Environment management with `django-environ`
- 🧱 Decoupled Django apps: `users`, `manga`, `anime`
- 💬 Flash messaging & clean UI (minimal templates, ready for Tailwind)

### 📦 Upcoming
- Vertical/horizontal manga reader with image preloading
- HLS anime streaming via Video.js/Plyr
- “Continue Reading/Watching” tracking
- Global search across anime & manga
- Bookmarking & history sync
- Responsive mobile-first UI (Tailwind CSS)

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Django 4.2+, Python 3.10+ |
| Database | PostgreSQL |
| Auth | Django’s built-in `auth` system (+ extensions) |
| APIs | MangaDex (v5), Jikan (v4), Consumet (self-hosted) |
| Frontend | HTML + CSS (Tailwind in Phase 4), JavaScript (reader/player) |
| Deployment | Railway / DigitalOcean + S3/Cloudinary + Cloudflare CDN |

---

## 📥 Local Setup (Mac/Linux)

### Prerequisites
- Python 3.10+
- PostgreSQL 12+
- `pip`, `venv`

### Steps

```bash
# 1. Clone the repo
git clone https://github.com/your-username/otaku-hub.git
cd otaku-hub

# 2. Create & activate virtual environment
python3 -m venv venv
source venv/bin/activate  # macOS/Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up PostgreSQL
#    Create DB and user:
#      CREATE USER otaku_user WITH PASSWORD 'your_password';
#      CREATE DATABASE otaku_hub OWNER otaku_user;

# 5. Configure environment
cp .env.example .env
# Edit .env with your secrets (see below)

# 6. Run migrations & create superuser
python manage.py migrate
python manage.py createsuperuser

# 7. Start dev server
python manage.py runserver