<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:FF0000,100:00FFFF&height=200&section=header&text=Alinha&fontSize=60&fontColor=fff&animation=twinkling&fontAlignY=40&desc=Full-stack%20mentorship%20queue%20system%20built%20by%20a%2030-person%20team&descAlignY=62&descSize=16"/>

<div align="center">

### A full-stack, multi-platform mentorship queue system — built by a ~30-person team across multiple squads using agile. 🗓️

Students join a mentorship queue from their **iPhone**, mentors manage sessions on
**macOS**, and the live queue is shown on a **TV (tvOS)** — all powered by a single
**Swift (Vapor)** backend.

[![Swift](https://img.shields.io/badge/Swift-FA7343?style=for-the-badge&logo=swift&logoColor=white)](https://swift.org)
[![SwiftUI](https://img.shields.io/badge/SwiftUI-0080FF?style=for-the-badge&logo=swift&logoColor=white)](https://developer.apple.com/xcode/swiftui/)
[![Vapor](https://img.shields.io/badge/Vapor-0D0D0D?style=for-the-badge&logo=vapor&logoColor=white)](https://vapor.codes)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![License](https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge)](LICENSE)

</div>

---

## 📑 Table of Contents

- [About](#-about)
- [The Team & Process](#-the-team--process)
- [Architecture](#-architecture)
- [Platforms](#-platforms)
- [Tech Stack](#-tech-stack)
- [Backend API](#-backend-api)
- [Repository Layout](#-repository-layout)
- [Getting Started](#-getting-started)
- [My Role](#-my-role)
- [Backend Team](#-backend-team)
- [License](#-license)

---

## ✨ About

**Alinha** is an application for **recording and managing mentorship appointments**
inside institutions (built in the context of the **Apple Developer Academy**).
It coordinates three roles — **admin**, **mentor** and **student** — around a live
queue: a student requests help, the request enters a queue, a mentor picks it up,
and the whole flow is tracked end to end.

What makes Alinha special isn't only the product — it's the **scale of the
collaboration** behind it.

---

## 👥 The Team & Process

> A **large, multi-squad project** — much closer to a real software company than a
> typical class assignment.

- **~30 people** total — **6 designers** and **26 developers**.
- Organized into **several squads**: one **Backend** team and around **three
  Frontend** teams, plus a **Design** team.
- Frontend work was **split by platform** (iOS, macOS, tvOS), each squad owning its
  own surface while sharing the same API contract.
- Run with **agile methodology** — sprints, ceremonies and continuous cross-team
  integration.
- The biggest challenge (and the biggest learning) was **organization and
  coordination**: keeping many teams aligned, defining clear API contracts so squads
  could work in parallel, and integrating everything into one coherent product.

---

## 🏗️ Architecture

A single Vapor backend exposes a REST API consumed by every platform client:

```
      iOS (student)        macOS (mentor)        tvOS (queue display)
           │                     │                       │
           └─────────────────────┼───────────────────────┘
                                 │  REST (JSON over HTTP)
                         ┌───────▼────────┐
                         │  Vapor backend │   Swift · Fluent ORM
                         └───────┬────────┘
                                 │
                   ┌─────────────┴─────────────┐
                   │  PostgreSQL        APNS    │
                   │  (data)            (push)  │
                   └────────────────────────────┘
```

**Class diagram (backend domain):**

<img width="100%" src="https://github.com/user-attachments/assets/196ca5de-320e-4cbd-aded-bc0693807afe" alt="Alinha class diagram"/>

---

## 📱 Platforms

| Platform | Role in the system |
|---|---|
| **iOS** | Students sign in and join the mentorship queue |
| **macOS** | Mentors & admins manage the queue, members and appointments |
| **tvOS** | Big-screen live queue — shows available mentors and the called student |
| **Backend** | Vapor REST API: users, roles and appointments, backed by PostgreSQL |

---

## 🛠️ Tech Stack

**Frontend** — SwiftUI · multiplatform (iOS · macOS · tvOS) · MVVM · SwiftData

**Backend** — Swift · [Vapor 4](https://vapor.codes) · Fluent ORM · PostgreSQL · SwiftNIO · APNS (push notifications) · Docker & docker-compose

---

## 🔌 Backend API

The backend exposes a REST API around two core resources:

| Resource | Endpoints |
|---|---|
| **Users** | `GET /users` · `GET /users/:id` · `POST /users` · `PATCH /users/updateName` · `DELETE /users/:id` |
| **Appointments** | `GET /appointments` · `GET /appointments/:id` · `POST /appointments` · `PATCH /appointments/{place,isScheduled,callStudent,isDone,mentor}` · `DELETE /appointments/:id` |

Roles: `adm` · `mentor` · `student`. Full request/response formats are documented in
the [backend repository](https://github.com/EnzoFerroni/Alinha_Backend).

---

## 📦 Repository Layout

This repository consolidates **both sides** of the project:

```
Alinha-Project/
├── backend/    # Vapor REST API — Swift · Fluent · PostgreSQL · Docker
│   ├── Sources/Challenge7_Backend/
│   │   ├── Controllers/   # UserController, AppointmentController
│   │   ├── Models/ · DTOs/ · Migrations/ · Middlewares/ · Enum/
│   ├── Dockerfile · docker-compose.yml
│   └── Package.swift
└── frontend/   # Multiplatform SwiftUI client
    └── Front/
        ├── Front/        # iOS app (queue, profile, login, sign-up)
        ├── MacOsFront/   # macOS app (queue, members, profile, auth)
        ├── tvOSFront/    # tvOS app (live queue, available mentors)
        ├── Models/ · ViewModels/
        └── Front.xcodeproj
```

**Source repositories** (full git history & all contributors):
[Alinha_Backend](https://github.com/EnzoFerroni/Alinha_Backend) · `alinha` frontend
(private — Apple Developer Academy repo).

---

## 🚀 Getting Started

**Backend** — run the API + database with Docker:

```bash
cd backend
docker-compose up --build      # Vapor API + PostgreSQL
```

**Frontend** — open in Xcode and run the iOS / macOS / tvOS targets:

```bash
cd frontend
open Front/Front.xcodeproj      # build & run with ⌘R
```

---

## 🙋 My Role

My work on Alinha evolved across the project, moving between squads:

1. **Backend squad (start).** I focused mainly on the **Docker setup** — the
   `Dockerfile` and `docker-compose` orchestrating the Vapor app with PostgreSQL —
   and on building the **REST routes** (users & appointments endpoints with Fluent).
2. **Frontend — macOS.** I then moved over to help the frontend team, building some
   of the **macOS screens**.
3. **Integration.** Finally, I worked on **wiring the frontend to the backend**,
   integrating the API routes into the client.

More than the code itself, it was a deep dive into **working inside a large agile
organization** — coordinating across squads and shared API contracts.

---

## 👤 Backend Team

<div align="center">

| | |
|:---:|:---|
| [![LinkedIn](https://skillicons.dev/icons?i=linkedin)](https://www.linkedin.com/in/carolina-sun/) | Carolina Sun |
| [![LinkedIn](https://skillicons.dev/icons?i=linkedin)](https://www.linkedin.com/in/dayo-araujo/) | Dayô Araújo |
| [![LinkedIn](https://skillicons.dev/icons?i=linkedin)](https://www.linkedin.com/in/enzoferroni/) | Enzo Ferroni |
| [![LinkedIn](https://skillicons.dev/icons?i=linkedin)](https://www.linkedin.com/in/jo%C3%A3o-vitor-rocha-miranda-/) | João Vitor Rocha Miranda |
| [![LinkedIn](https://skillicons.dev/icons?i=linkedin)](https://www.linkedin.com/in/pedrotessaro/) | Pedro Tessaro Augusto |
| [![LinkedIn](https://skillicons.dev/icons?i=linkedin)](https://www.linkedin.com/in/rafael-oneves/) | Rafael Neves |

</div>

<sub>Part of a ~30-person team (6 designers · 26 developers) at the Apple Developer Academy.</sub>

---

## 📄 License

Released under the [MIT License](LICENSE). © 2025 Enzo Ferroni.

> Covers the documentation in this showcase repository. The Alinha application itself
> is a collaborative Apple Developer Academy project.

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00FFFF,100:FF0000&height=120&section=footer"/>
