# TutorLink - a marketplace where tutors and students meet

Django + PostgreSQL. Students find and book tutors; tutors find students through a requests board. Both sides can message each other, run lessons over video and review each other's work on the platform.

> **Status:** written to run with Django 5.1+ on PostgreSQL, but it has **not been executed against a real database yet** (the authoring environment had no Django install). The pure scheduling rules are tested (`tests/test_rules.py`); the Django tests in `tests/test_flow.py` have not been run. Expect to fix a small error or two on first run, and send the traceback if so.

## Run it in VS Code with PostgreSQL

1. Install **Python 3.11+**, **PostgreSQL 14+** (or use `docker compose up -d db`) and **VS Code** with the Python extension.
2. Open the `tutorlink` folder in VS Code (File -> Open Folder).
3. Open a terminal (Ctrl+`) and run:

   ```
   python -m venv .venv
   .venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   python scripts/setup_local.py --seed
   ```
   The script creates `.env` (with a fresh secret key), creates the `tutorlink` database, creates and applies migrations, and loads demo data. If PostgreSQL asks for a password, put yours in `.env` as `POSTGRES_PASSWORD` and run the script again. `--reset` drops and recreates the database.
4. Press **F5** and choose **Django: run server**, then open http://127.0.0.1:8000/. (Or run `python manage.py runserver`.)
5. Select the `.venv` interpreter if VS Code asks (Ctrl+Shift+P -> "Python: Select Interpreter").

### Demo accounts (password `Demo@12345`)

| Username | Role |
|---|---|
| `tutor` (Amara M., maths), `tutor2` ... `tutor8` | tutors |
| `student` (Rudo M.), `student2` ... `student6` | students |
| `admin` | superuser, `/admin/` (verify tutors, add subjects) |

## What it does

**Students find tutors:** search by keyword, subject, level, language, price and rating; view a profile with qualifications, availability and reviews; pick a real free time slot (shown in your own timezone); get a confirmation, a video-room link and a calendar (.ics) file; pay; review the lesson.

**Tutors find students:** students post requests (subject, level, budget, preferred times); tutors browse them, filter, and send a proposal; the student accepts one, which opens a chat. The tutor dashboard lists open requests that match the subjects they teach.

**Both:** private messaging with unread counts, in-app alerts, timezone-aware times, dashboards (upcoming lessons, pending requests, earnings for tutors).

Lesson life cycle: `requested -> confirmed -> completed`, or `declined` / `cancelled`. A tutor can only accept a request that does not overlap another confirmed lesson (checked under a database lock), and booking forms only accept a start time the server itself offered.

## What is real and what is a stand-in

- **Payments are a demo.** "Pay" records a payment row (and a 10% platform fee, set by `PLATFORM_FEE_PERCENT`) but moves no money. Replace `bookings.services.pay` with a gateway such as Stripe before taking real payments.
- **Video** uses a unique `meet.jit.si` room per lesson (`VIDEO_ROOM_BASE_URL`). No account is needed; anyone with the link can join, so the link is only shown to the two participants.
- **Verified badge** is set manually by staff in the admin after checking credentials; there is no automated identity check.
- **Not included:** password-reset e-mails, e-mail notifications (alerts are in-app only; e-mail prints to the console), mobile apps, a REST API, dispute handling and payouts to tutors.

## Layout

| App | Purpose |
|---|---|
| `accounts` | custom `User` (student/tutor role, timezone), registration, throttled login, profile |
| `tutors` | tutor profiles, subjects, weekly availability, qualifications, search |
| `board` | student requests and tutor proposals |
| `bookings` | lessons, scheduling rules (`rules.py`), workflow (`services.py`), payments |
| `messaging` | conversations and messages |
| `reviews` | one review per completed lesson; updates the tutor's cached rating |
| `notifications` | in-app alerts |
| `core` | home page, dashboards, timezone middleware, `seed_demo` command |

## Security notes

- Passwords use Django's hashers and validators; login is limited to 5 failed attempts per IP and username per 15 minutes.
- Users only ever see each other's first name and last initial. E-mail and phone are never shown.
- Lesson, conversation and request pages are limited to their participants. Students cannot browse the requests board; tutors cannot cold-message students who have not posted a request or booked with them.
- All state-changing actions are POST with CSRF protection. `.env` is git-ignored. With `DJANGO_DEBUG=False` the settings refuse to start without a real secret key and enable secure cookies, HTTPS redirect and HSTS.

## Tests

```
pytest tests/test_rules.py     # scheduling and price rules, no database needed
pytest                          # everything (needs PostgreSQL or SQLite via pytest-django)
```

## Troubleshooting

- `password authentication failed` -> fix `POSTGRES_PASSWORD` in `.env`.
- `could not connect to server` -> start PostgreSQL (Windows: Services -> postgresql-x64-NN) and check `POSTGRES_PORT`.
- Leave `POSTGRES_DB=` blank in `.env` to run on SQLite instead.
- After changing a model, run `python scripts/init_migrations.py` then `python manage.py migrate`.
