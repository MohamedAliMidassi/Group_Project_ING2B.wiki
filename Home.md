# MuscleUp Wiki

## 1. Project Overview

**MuscleUp** is a coaching platform that connects clients with coaches.  
Built with **Flutter** (frontend) and **Django** (backend REST API).  
Developed by: Mariem Belhassen, Ahmed Hassin, Mohamed Ali Midassi.  
Methodology: **Agile** with 2-week sprints, tracked on **Trello**.

---

## 2. Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Flutter (Dart) |
| Backend | Django + Django REST Framework |
| Database | SQLite (Django built-in) |
| Auth | Session-based (login/logout) |
| Storage | Django `ImageField` (avatars) |
| Validation | Custom regex (email, phone) |

---

## 3. Database Models

| Model | Description |
|-------|-------------|
| `User` | Custom AbstractUser with `client` or `coach` role |
| `Profile` | Client: full_name, avatar, bio, phone, location |
| `Coach` | Coach: expertise, experience_years, rating, sessions_count |
| `Offer` | Package: name, price, duration → linked to `Coach` |
| `Session` | Booking status (pending/confirmed/rejected/completed/cancelled) |
| `Message` | Chat between client and coach |
| `Feedback` | Rating (1-5) + comment |
| `Availability` | Coach working hours |
| `Notification` | In-app alerts |

---

## 4. API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/register/` | User registration |
| POST | `/api/login/` | User login |
| POST | `/api/logout/` | User logout |
| GET | `/api/allcoaches/` | List all coaches |
| POST | `/api/coach/create_offer/` | Create an offer |
| POST | `/api/client/coach/<int:coach_id>/session/` | Book a session |
| PUT/PATCH | `/api/sessions/<int:session_id>/update/` | Update session status |

---

## 5. Future Improvements

- Video call integration
- Payment gateway (Stripe)
- Push notifications (Firebase)
- Complete missing endpoints (messages, feedback, availability)