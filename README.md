<div align="center">

<img src="docs/icon.jpg" width="130" alt="Alinha app icon" style="border-radius: 28px;"/>

# Alinha

### A full-stack mentorship queue system, built by a ~30-person team. 🗓️

Students join a mentorship queue from their **iPhone**, mentors manage sessions on
**macOS**, and the live queue is shown on a **TV (tvOS)** — all powered by a single
**Swift (Vapor)** backend.

<br/>

[![Swift](https://img.shields.io/badge/Swift-FA7343?style=for-the-badge&logo=swift&logoColor=white)](https://swift.org)
[![SwiftUI](https://img.shields.io/badge/SwiftUI-0080FF?style=for-the-badge&logo=swift&logoColor=white)](https://developer.apple.com/xcode/swiftui/)
[![Vapor](https://img.shields.io/badge/Vapor-0D0D0D?style=for-the-badge&logo=vapor&logoColor=white)](https://vapor.codes)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com)
[![License](https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge)](LICENSE)

</div>

---

## 📑 Table of Contents

- [About](#-about)
- [The Team & Process](#-the-team--process)
- [Architecture](#-architecture)
- [Platforms](#-platforms)
- [Screenshots](#-screenshots)
- [Tech Stack](#-tech-stack)
- [Backend API](#-backend-api)
- [Repository Layout](#-repository-layout)
- [Getting Started](#-getting-started)
- [My Role](#-my-role)
- [Team](#-team)
- [License](#-license)

---

## ✨ About

**Alinha** is an application for **recording and managing mentorship appointments**
inside institutions (built in the context of the **Apple Developer Academy | Mackenzie**).
It coordinates three roles — **admin**, **mentor** and **student** — around a live
queue: a student requests help, the request enters a queue, a mentor picks it up,
and the whole flow is tracked end to end.

What makes Alinha special isn't only the product — it's the **scale of the
collaboration** behind it.

---

## 👥 The Team & Process

> A **large, multi-squad project** — much closer to a real software company than a
> typical class assignment.

- A team of **~30 people** working together.
- Organized into **several squads**: one **Backend** team and around **three
  Frontend** teams, plus a **Design** team.
- Frontend work was **split by platform** (iOS, macOS, tvOS), each squad owning its
  own surface while sharing the same API contract.
- People **rotated between tasks and squads** based on affinity and strengths — e.g.
  the backend lineup shifted (Enzo and Pedro Tessaro moved to the frontend; Carolina
  and Dayô joined the backend), and the backend itself only came online after most
  screens were already built.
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

## 📱 Screenshots

### 📲 iOS — student

<div align="center">

| Login | Sign-up | Queue | Profile |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/ios/login.png" width="200"/> | <img src="docs/screenshots/ios/signup.png" width="200"/> | <img src="docs/screenshots/ios/queue.png" width="200"/> | <img src="docs/screenshots/ios/profile.png" width="200"/> |

</div>

### 💻 macOS — mentor & admin

<div align="center">

| Question queue | Team members | Profile |
|:---:|:---:|:---:|
| <img src="docs/screenshots/macos/queue.png" width="280"/> | <img src="docs/screenshots/macos/team.png" width="280"/> | <img src="docs/screenshots/macos/profile.png" width="280"/> |

</div>

### 📺 tvOS — live queue

<div align="center">

| Live queue (next & available mentors) | Empty state |
|:---:|:---:|
| <img src="docs/screenshots/tvos/live-queue.png" width="380"/> | <img src="docs/screenshots/tvos/empty-state.png" width="380"/> |

</div>

---

## 🛠️ Tech Stack

**Frontend** — SwiftUI · multiplatform (iOS · macOS · tvOS) · MVVM · SwiftData

**Backend** — Swift · [Vapor 4](https://vapor.codes) · Fluent ORM · PostgreSQL · APNS (push notifications) · Docker & docker-compose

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
(private — Apple Developer Academy | Mackenzie repo).

---

## 🚀 Getting Started

**Backend** — run the API + database with Docker:

```bash
cd backend
docker-compose up --build      # Vapor API + PostgreSQL
```

#### Environment variables

Secrets are read from the environment — **nothing is hardcoded**.

| Variable | Required | Description |
|---|:---:|---|
| `DATABASE_HOST` / `DATABASE_PORT` | ⚪ | Postgres host/port (defaults to `localhost` / `5432`) |
| `DATABASE_USERNAME` / `DATABASE_PASSWORD` / `DATABASE_NAME` | ⚪ | Postgres credentials (dev defaults in `docker-compose.yml`) |
| `APNS_PRIVATE_KEY` | 🔔 | Contents of your APNs Auth Key `.p8` (only to enable push) |
| `APNS_KEY_ID` | 🔔 | 10-char Key ID of that key |
| `APNS_TEAM_ID` | 🔔 | Your 10-char Apple Team ID |

> Push notifications are **optional** — if the `APNS_*` variables aren't set, the app
> simply runs with APNS disabled.

**Generating an APNs Auth Key** (only if you want push):

1. Go to [Apple Developer → Certificates, Identifiers & Profiles → **Keys**](https://developer.apple.com/account/resources/authkeys/list).
2. **Create a Key**, enable **Apple Push Notifications service (APNs)**, register and **download the `.p8`** (you can only download it once).
3. Note the **Key ID** (shown on the key) and your **Team ID** (Membership page).
4. Export them before running — e.g.:
   ```bash
   export APNS_KEY_ID="XXXXXXXXXX"
   export APNS_TEAM_ID="YYYYYYYYYY"
   export APNS_PRIVATE_KEY="$(cat AuthKey_XXXXXXXXXX.p8)"
   ```
   or add them under the app service's `environment:` in `docker-compose.yml`.
   **Never commit the `.p8` or these values.**

**Frontend** — open in Xcode and run the iOS / macOS / tvOS targets:

```bash
cd frontend
open Front/Front.xcodeproj      # build & run with ⌘R
```

---

## 🙋 My Role

My work on Alinha moved across squads as the project evolved:

1. **Backend (start).** The initial backend team was **Enzo, Rafael, Pedro Tessaro
   and João Vitor**. I focused mainly on the **Docker setup** — the `Dockerfile` and
   `docker-compose` orchestrating the Vapor app with PostgreSQL — and on building the
   **REST routes** (users & appointments endpoints with Fluent).
2. **Frontend — macOS, then iOS.** When Enzo and Pedro Tessaro moved to the frontend
   (and Carolina and Dayô joined the backend), I started on the **macOS** screens;
   once those were done I jumped in to help on **iOS**.
3. **Backend integration.** Finally I joined the frontend team responsible for
   **integrating the clients with the backend** — which only came online after almost
   all the screens were already built.

More than the code itself, it was a deep dive into **working inside a large agile
organization**, where people **rotated between tasks based on their affinity and
strengths**, coordinating across squads and a shared API contract.

---

## 👥 Team

<div align="center">

**🔧 Backend squad**

<sub>It started as Enzo, Rafael, Pedro Tessaro and João Vitor; later Enzo and Pedro Tessaro moved to the frontend, and Carolina and Dayô joined — so all six contributed to the backend across the project.</sub>

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/carolssun"><img src="https://github.com/carolssun.png" width="90" alt="Carolina Sun"/></a>
      <br/><sub><b>Carolina Sun</b></sub><br/><br/>
      <a href="https://github.com/carolssun"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/carolina-sun/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/dayoleal"><img src="https://github.com/dayoleal.png" width="90" alt="Dayô Araújo"/></a>
      <br/><sub><b>Dayô Araújo</b></sub><br/><br/>
      <a href="https://github.com/dayoleal"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/dayo-araujo/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/EnzoFerroni"><img src="https://github.com/EnzoFerroni.png" width="90" alt="Enzo Ferroni"/></a>
      <br/><sub><b>Enzo Ferroni</b></sub><br/><br/>
      <a href="https://github.com/EnzoFerroni"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/enzoferroni/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/J040VRM"><img src="https://github.com/J040VRM.png" width="90" alt="João Vitor Miranda"/></a>
      <br/><sub><b>João Vitor Miranda</b></sub><br/><br/>
      <a href="https://github.com/J040VRM"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/jo%C3%A3o-vitor-rocha-miranda-/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/PedroTessaro"><img src="https://github.com/PedroTessaro.png" width="90" alt="Pedro Tessaro"/></a>
      <br/><sub><b>Pedro Tessaro</b></sub><br/><br/>
      <a href="https://github.com/PedroTessaro"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/pedrotessaro/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/OliveiraRNeves"><img src="https://github.com/OliveiraRNeves.png" width="90" alt="Rafael Neves"/></a>
      <br/><sub><b>Rafael Neves</b></sub><br/><br/>
      <a href="https://github.com/OliveiraRNeves"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/rafael-oneves/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
  </tr>
</table>

**💻 Frontend squad**

<sub>Once the backend was running, much of the team — including the backend developers listed above — moved to the frontend. It was split into <b>three platform squads</b> (iOS, macOS and tvOS), dividing the whole team almost evenly across the surfaces.</sub>

<table>
  <tr>
    <td align="center" width="16%">
      <a href="https://github.com/AndreContarelli"><img src="https://github.com/AndreContarelli.png" width="80" alt="André Contarelli"/></a>
      <br/><sub><b>André Contarelli</b></sub><br/>
      <a href="https://github.com/AndreContarelli"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/andrecontarelli/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/Anshushu000"><img src="https://github.com/Anshushu000.png" width="80" alt="Anshu Li"/></a>
      <br/><sub><b>Anshu Li</b></sub><br/>
      <a href="https://github.com/Anshushu000"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/anshu-li-320630321/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/cparolin"><img src="https://github.com/cparolin.png" width="80" alt="Camila Parolin"/></a>
      <br/><sub><b>Camila Parolin</b></sub><br/>
      <a href="https://github.com/cparolin"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/camila-parolin-70a437333/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/carolssun"><img src="https://github.com/carolssun.png" width="80" alt="Carolina Sun"/></a>
      <br/><sub><b>Carolina Sun</b></sub><br/>
      <a href="https://github.com/carolssun"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/carolina-sun/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/dayoleal"><img src="https://github.com/dayoleal.png" width="80" alt="Dayô Araújo"/></a>
      <br/><sub><b>Dayô Araújo</b></sub><br/>
      <a href="https://github.com/dayoleal"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/dayo-araujo/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/EmanuelaCaetano"><img src="https://github.com/EmanuelaCaetano.png" width="80" alt="Emanuela Caetano"/></a>
      <br/><sub><b>Emanuela Caetano</b></sub><br/>
      <a href="https://github.com/EmanuelaCaetano"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/emanuela-caetano/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="16%">
      <a href="https://github.com/EnzoFerroni"><img src="https://github.com/EnzoFerroni.png" width="80" alt="Enzo Ferroni"/></a>
      <br/><sub><b>Enzo Ferroni</b></sub><br/>
      <a href="https://github.com/EnzoFerroni"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/enzoferroni/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/LosadaT"><img src="https://github.com/LosadaT.png" width="80" alt="Francisco Losada"/></a>
      <br/><sub><b>Francisco Losada</b></sub><br/>
      <a href="https://github.com/LosadaT"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/francisco-losada-totaro/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/7uigi"><img src="https://github.com/7uigi.png" width="80" alt="Gustavo Pinotti"/></a>
      <br/><sub><b>Gustavo Pinotti</b></sub><br/>
      <a href="https://github.com/7uigi"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/gustavo-pinotti-a2800435a/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/hissapinto"><img src="https://github.com/hissapinto.png" width="80" alt="Isabela Hissa Pinto"/></a>
      <br/><sub><b>Isabela Hissa Pinto</b></sub><br/>
      <a href="https://github.com/hissapinto"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/isabela-hissa-pinto-05aa741b9/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/JoaoPioltini"><img src="https://github.com/JoaoPioltini.png" width="80" alt="João Pioltini"/></a>
      <br/><sub><b>João Pioltini</b></sub><br/>
      <a href="https://github.com/JoaoPioltini"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/joaopioltini/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/JonasFNMelo"><img src="https://github.com/JonasFNMelo.png" width="80" alt="Jonas Melo"/></a>
      <br/><sub><b>Jonas Melo</b></sub><br/>
      <a href="https://github.com/JonasFNMelo"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/jonas-melo-/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="16%">
      <a href="https://github.com/Kleber-gadelha"><img src="https://github.com/Kleber-gadelha.png" width="80" alt="Kleber Gadelha"/></a>
      <br/><sub><b>Kleber Gadelha</b></sub><br/>
      <a href="https://github.com/Kleber-gadelha"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/kleber-gadelha-917a6228b/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/LeonardoCruz7"><img src="https://github.com/LeonardoCruz7.png" width="80" alt="Leonardo Cruz"/></a>
      <br/><sub><b>Leonardo Cruz</b></sub><br/>
      <a href="https://github.com/LeonardoCruz7"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/leonardo-cruz-626b82211/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/LuccaPV"><img src="https://github.com/LuccaPV.png" width="80" alt="Lucca Pivoto"/></a>
      <br/><sub><b>Lucca Pivoto</b></sub><br/>
      <a href="https://github.com/LuccaPV"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/luccapivoto/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/devmiqsaldh"><img src="https://github.com/devmiqsaldh.png" width="80" alt="Miqueias Saldanha"/></a>
      <br/><sub><b>Miqueias Saldanha</b></sub><br/>
      <a href="https://github.com/devmiqsaldh"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/miqueiassaldanha/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/Pepeu31"><img src="https://github.com/Pepeu31.png" width="80" alt="Pedro Henrique Moreiras"/></a>
      <br/><sub><b>Pedro Henrique Moreiras</b></sub><br/>
      <a href="https://github.com/Pepeu31"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/pedro-henrique-l-moreiras-ba435a300/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/PedroTessaro"><img src="https://github.com/PedroTessaro.png" width="80" alt="Pedro Tessaro"/></a>
      <br/><sub><b>Pedro Tessaro</b></sub><br/>
      <a href="https://github.com/PedroTessaro"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/pedrotessaro/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="16%">
      <a href="https://github.com/TamiresMendesS"><img src="https://github.com/TamiresMendesS.png" width="80" alt="Tamires Mendes"/></a>
      <br/><sub><b>Tamires Mendes</b></sub><br/>
      <a href="https://github.com/TamiresMendesS"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/tamires-mendes-6006792b7/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/Thaiscangucu"><img src="https://github.com/Thaiscangucu.png" width="80" alt="Thais Canguçu"/></a>
      <br/><sub><b>Thais Canguçu</b></sub><br/>
      <a href="https://github.com/Thaiscangucu"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/thaiscangucu/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/hyauss"><img src="https://github.com/hyauss.png" width="80" alt="Vinicius Marques"/></a>
      <br/><sub><b>Vinicius Marques</b></sub><br/>
      <a href="https://github.com/hyauss"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/vinicius-marques-966918274/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/YasminMSouza"><img src="https://github.com/YasminMSouza.png" width="80" alt="Yasmin Mendes"/></a>
      <br/><sub><b>Yasmin Mendes</b></sub><br/>
      <a href="https://github.com/YasminMSouza"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/yasmin-mendes-629a29267/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
  </tr>
</table>

**🎨 Design squad**

<table>
  <tr>
    <td align="center" width="16%">
      <a href="https://github.com/Alana-Abdias"><img src="https://github.com/Alana-Abdias.png" width="80" alt="Alana Abdias"/></a>
      <br/><sub><b>Alana Abdias</b></sub><br/>
      <a href="https://github.com/Alana-Abdias"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/alana-abdias-de-oliveira-macedo-585b11359/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/Ana-Carolina-Evangelista"><img src="https://github.com/Ana-Carolina-Evangelista.png" width="80" alt="Ana Carolina Evangelista"/></a>
      <br/><sub><b>Ana Carolina Evangelista</b></sub><br/>
      <a href="https://github.com/Ana-Carolina-Evangelista"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/ana-carolina-evangelista-da-costa-b2a090350/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/camilatoniato"><img src="https://github.com/camilatoniato.png" width="80" alt="Camila Toniato"/></a>
      <br/><sub><b>Camila Toniato</b></sub><br/>
      <a href="https://github.com/camilatoniato"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/camila-ruiz-toniato-91a926301/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/gsgonca"><img src="https://github.com/gsgonca.png" width="80" alt="Gabriel Gonçalves"/></a>
      <br/><sub><b>Gabriel Gonçalves</b></sub><br/>
      <a href="https://github.com/gsgonca"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/gabriel-s-gon%C3%A7alves/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/matheusmotta16"><img src="https://github.com/matheusmotta16.png" width="80" alt="Matheus Motta"/></a>
      <br/><sub><b>Matheus Motta</b></sub><br/>
      <a href="https://github.com/matheusmotta16"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/matheus-motta-5a8539349/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
    <td align="center" width="16%">
      <a href="https://github.com/mathicastanha"><img src="https://github.com/mathicastanha.png" width="80" alt="Mathias Castanha"/></a>
      <br/><sub><b>Mathias Castanha</b></sub><br/>
      <a href="https://github.com/mathicastanha"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      <a href="https://www.linkedin.com/in/mathias-castanha/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
    </td>
  </tr>
</table>

</div>

<sub>A team of ~30 people at the <b>Apple Developer Academy | Mackenzie</b>. 💛</sub>

---

## 📄 License

Released under the [MIT License](LICENSE). © 2025 the Alinha team — Apple Developer Academy | Mackenzie.

> Alinha is a collaborative project built by a ~30-person team at the Apple Developer
> Academy | Mackenzie. See the [LICENSE](LICENSE) for the full list of authors and the
> source repos for full contributor history.

<div align="center">
<br/>
<sub>Built with ☕, Swift and a lot of agile ceremonies.</sub>
</div>
