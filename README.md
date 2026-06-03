<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:FF0000,100:00FFFF&height=200&section=header&text=Alinha&fontSize=60&fontColor=fff&animation=twinkling&fontAlignY=40&desc=A%20full-stack%20mentorship%20queue%20system%20built%20by%20a%2030-person%20team&descAlignY=62&descSize=16"/>

<div align="center">

### A full-stack, multi-platform mentorship queue system — built by a ~30-person team across multiple squads using agile. 🗓️

Students join a mentorship queue from their **iPhone**, mentors manage sessions on
**macOS**, and the live queue is displayed on a **TV (tvOS)** — all powered by a
single **Swift (Vapor)** backend.

[![Swift](https://img.shields.io/badge/Swift-FA7343?style=for-the-badge&logo=swift&logoColor=white)](https://swift.org)
[![SwiftUI](https://img.shields.io/badge/SwiftUI-0080FF?style=for-the-badge&logo=swift&logoColor=white)](https://developer.apple.com/xcode/swiftui/)
[![Vapor](https://img.shields.io/badge/Vapor-0D0D0D?style=for-the-badge&logo=vapor&logoColor=white)](https://vapor.codes)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com)

</div>

---

## 📑 Table of Contents

- [About](#-about)
- [The Team & Process](#-the-team--process)
- [Architecture](#-architecture)
- [Platforms](#-platforms)
- [Tech Stack](#-tech-stack)
- [Repositories](#-repositories)
- [My Role](#-my-role)
- [Backend Team](#-backend-team)

---

## ✨ About

**Alinha** is an application for **recording and managing mentorship appointments**
inside institutions (built in the context of the **Apple Developer Academy**).
It coordinates three roles — **admin**, **mentor** and **student** — around a live
queue: a student requests help, the request enters a queue, a mentor picks it up,
and the whole flow is tracked end to end.

What makes Alinha special isn't just the product — it's the **scale of the
collaboration** behind it.

---

## 👥 The Team & Process

> This was a **large, multi-squad project** — far closer to a real software
> company than a typical class assignment.

- **~30 people** total — **6 designers** and **26 developers**.
- Organized into **several squads**: one **Backend** team and around **three
  Frontend** teams, plus a **Design** team.
- Frontend work was **split by platform** (iOS, macOS, tvOS / visionOS), each squad
  owning its own surface while sharing the same API contract.
- Run with **agile methodology** — sprints, ceremonies, and continuous
  cross-team integration.
- The biggest challenge (and learning) was **organization and coordination**:
  keeping many teams aligned, defining clear API contracts so squads could work in
  parallel, and integrating everything into one coherent product.

---

## 🏗️ Architecture

A single Vapor backend exposes a REST API consumed by every platform client:

```
   iOS (student)     macOS (mentor)     tvOS (queue display)     visionOS
        │                  │                    │                    │
        └──────────────────┴─────────┬──────────┴────────────────────┘
                                      │  REST (JSON over HTTP)
                              ┌───────▼────────┐
                              │  Vapor backend │  Swift · Fluent ORM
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
| **visionOS** | Spatial client target (shared SwiftUI codebase) |
| **Backend** | Vapor REST API: users, roles and appointments, backed by PostgreSQL |

---

## 🛠️ Tech Stack

**Frontend** — SwiftUI · multiplatform (iOS · macOS · tvOS · visionOS) · MVVM · SwiftData

**Backend** — Swift · [Vapor 4](https://vapor.codes) · Fluent ORM · PostgreSQL · SwiftNIO · APNS (push notifications) · Docker & docker-compose

---

## 📦 Repositories

| Repo | Description |
|---|---|
| [**Alinha_Backend**](https://github.com/EnzoFerroni/Alinha_Backend) | Vapor REST API — users, appointments, roles, full route docs |
| **alinha (frontend)** | Multiplatform SwiftUI client (private — Apple Developer Academy repo) |

> The frontend repository is private (Academy-owned), so this showcase documents the
> project and links to the open backend.

---

## 🙋 My Role

I worked on the **Backend squad**, building the **Vapor REST API** (users,
appointments and roles with Fluent + PostgreSQL) that every platform client
consumes. Beyond the code, the project was a deep dive into **working inside a large
agile organization** — coordinating across squads, agreeing on API contracts, and
integrating many independent frontends with a single backend.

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

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00FFFF,100:FF0000&height=120&section=footer"/>
