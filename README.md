# LeagueHub

**A sports facility booking and match platform: mobile app, admin portal and backend, designed, built and tested by me.**

> The source code is private (LeagueHub is a startup I'm building). This page shows what I built
> and how I test it. I'm happy to walk through the code live in an interview.

**Player app**

| Home | Facility and booking | Events | Settings |
|---|---|---|---|
| <img src="screenshots/home.png" width="200"> | <img src="screenshots/facility-booking.png" width="200"> | <img src="screenshots/events.png" width="200"> | <img src="screenshots/settings.png" width="200"> |

**Owner app**

| Today and analytics | Schedule | Settlements |
|---|---|---|
| <img src="screenshots/owner-home.png" width="200"> | <img src="screenshots/owner-schedule.png" width="200"> | <img src="screenshots/owner-settlements.png" width="200"> |

The mobile app is Arabic-first with a full right-to-left layout, and prices are in Jordanian dinars.

**Admin portal**

*Dashboard: everything that needs an admin's attention*

<img src="screenshots/admin-dashboard.png" width="100%">

*Complaint queue: cases from low ratings and phoned-in complaints*

<img src="screenshots/admin-complaints.png" width="100%">

*Settlements: weekly invoices per facility owner*

<img src="screenshots/admin-settlements.png" width="100%">

## What it does

- **Players** find facilities, book pitches, join public matches or organize private ones, buy event
  tickets, pay online or in cash, and get push notifications.
- **Facility owners** manage facilities, schedules, matches and events, and get billed through an
  automated monthly settlement.
- **Admins** run the platform from a web portal: a dashboard of what needs attention, a complaint
  queue fed by low ratings and phone calls, no-show verification, facility applications, account
  deletion requests and owner settlements.

## Built with

| Part | Stack |
|---|---|
| Backend | Java 17, Spring Boot 4, PostgreSQL 16, Flyway (106 migrations), 144 REST endpoints |
| Mobile | Flutter, BLoC, go_router, Dio, Google Maps |
| Admin portal | React Admin, Vite |
| Services | Stripe (payments, refunds, webhooks), Firebase Auth, Firebase Cloud Messaging |
| Delivery | GitHub Actions CI, versioned release bundles, staging on Railway |

```mermaid
flowchart LR
    App[Flutter app] --> API[Spring Boot API]
    Admin[Admin portal] --> API
    API --> DB[(PostgreSQL)]
    API --> Stripe[Stripe]
    Stripe -- webhooks --> API
    API --> FCM[Firebase Cloud Messaging]
    App --> Auth[Firebase Auth]
    API -. verifies tokens .-> Auth
```

## How I test it

Testing is the part of this project I'm proudest of. I decide what gets tested, and I hold the
backend to one rule: anything that touches money is tested against a real PostgreSQL database.

| | |
|---|---|
| Backend test methods | **2,441** in 385 test classes (about 2,950 test cases per run with parameterized inputs) |
| Last full run | 0 failures, 0 errors |
| Test levels | unit, service integration, API (MockMvc), repository, PostgreSQL-only |
| PostgreSQL-only tests | 54 classes for row locking, constraints, sequences and migrations |
| Mobile tests | about 1,750 test cases in 246 files (BLoC and widget tests) |
| CI | every pull request runs the full suite twice: once on H2, once on real PostgreSQL 16 |
| CI guard | the build fails if any expected test class didn't run or was skipped without approval |

Mocks stay at the edges (Stripe, Firebase). Services, repositories and SQL run for real.

## Audits

Before launch I ran seven production-readiness audits, one subsystem at a time. Each finding got an ID,
a severity, evidence (often a reproduction against PostgreSQL), a fix task and a regression test.

| Audit | Findings | Outcome |
|---|---|---|
| Payments, refunds and Stripe | 15 | 14 fixed with regression tests, 1 deferred by product decision |
| Settlement and payouts | 11 | all fixed and covered by tests |
| Authorization and IDOR | 5 | all fixed |
| Test-suite integrity | 11 | 7 fixed (the full PostgreSQL suite now runs green in CI), 4 test-quality items on the backlog |
| Payment webhook resilience | 5 | all fixed |
| Booking capacity and match lifecycle | 8 | 7 fixed, 1 open as a product decision (billing walk-in players) |
| Notification delivery | 7 | 6 fixed, 1 partly fixed |

**62 findings in total, 55 fixed.** Some examples of what they caught:

- a lock-order deadlock between two payment paths, reproduced with two concurrent threads on PostgreSQL
- dead push tokens never being retired, which caused duplicate notifications
- a whole layer of PostgreSQL-only tests that had quietly stopped running

## A debugging story: tests that passed on Windows and failed in CI

The suite was green on my machine and red on GitHub Actions. I traced it to test order: Surefire
ran test classes in filesystem order, which differs between Windows (NTFS) and Linux (ext4). On
Linux, 12 test classes left data behind that broke the classes after them. I fixed the leaking
classes, proved the fix by forcing the failing order, and CI went green.

## About me

I'm looking for a **junior developer** or **junior QA / SDET** role. Based in Amman, Jordan.

[LinkedIn](https://www.linkedin.com/in/abdallah-abu-olaim-7535b92b5/) · [abuolaimabdallah@gmail.com](mailto:abuolaimabdallah@gmail.com) · [GitHub profile](https://github.com/Abdallah-Abu-Oliam)
