# Student Management SPA

An Angular 12 single-page dashboard for the [Spring Cloud student management microservices](https://github.com/accessallow/MicroServices). It manages students, subjects, registrations and exam marks, and shows a per-student report card, all through the API gateway.

![Angular](https://img.shields.io/badge/Angular-12-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-4.2-3178C6?logo=typescript&logoColor=white)
![RxJS](https://img.shields.io/badge/RxJS-6-B7178C?logo=reactivex&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.1-7952B3?logo=bootstrap&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-1.17-009639?logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)

## Overview

This is the front end of the **[MicroServices](https://github.com/accessallow/MicroServices)** project. It is one dashboard page with a card for each domain. Every card calls its own backend service through the Spring Cloud Gateway, using the gateway's service-ID routing (`/STUDENT-SERVICE/...`, `/EXAM-SERVICE/...`). The app ships as a static build served by nginx in a small Docker image, and it runs as the `spa` service in the backend's `docker-compose.yml`.

## Features

- **Students, Subjects, Registrations, Exams**: list, add, edit and delete records in Bootstrap tables and modal dialogs
- **Report card**: pick a student and the app calls the report service's circuit-breaker endpoint (`/report_cb/find_by_roll_number`). It then shows the student's registered subjects and marks.
- **Cross-component refresh**: a shared RxJS `Subject` in `DataService` tells the other cards to reload when data changes
- **One data layer**: all HTTP calls live in one injectable `DataService`
- **Production container**: nginx config with SPA fallback routing (`try_files ... /index.html`)

## Tech Stack

| Area | Technology |
|---|---|
| Framework | Angular 12 (CLI 12.0.5) |
| Language | TypeScript |
| Async / state | RxJS 6, Angular `HttpClient` |
| Forms | Angular `FormsModule` (template-driven) |
| UI | Bootstrap 5.1 (CDN), jQuery for modals |
| Serving | nginx 1.17 (alpine) in Docker |
| Testing | Karma + Jasmine (CLI-generated specs) |

## Project Structure

```
src/app/
├── app.component.*            # Dashboard layout (grid of cards)
├── app.module.ts
├── services/
│   └── data.service.ts        # All gateway calls + reload notifications
└── components/
    ├── student/               # Students CRUD
    ├── subject/               # Subjects CRUD
    ├── registration/          # Student-subject registrations
    ├── exam/                  # Exam marks (uses /detailed_data)
    └── report/                # Per-student report card
```

## Getting Started

### Prerequisites

- Node.js (a version supported by Angular 12, e.g. 14.x) and npm
- The [MicroServices](https://github.com/accessallow/MicroServices) backend running, with the gateway reachable

### Configure the gateway URL

The gateway address is set in `src/app/services/data.service.ts`:

```ts
private baseURL = "http://192.168.29.51:8767";
```

Change it to your gateway host, e.g. `http://localhost:8767`.

### Run in development

```bash
npm install
npm start          # ng serve -> http://localhost:4200
```

### Build and run in Docker

```bash
npm run build      # outputs dist/spa-app
docker build -t microservices/spa .
docker run -p 80:80 microservices/spa
```

Or start it with the rest of the stack using `docker compose up` from the MicroServices repo.

## Related

- **[MicroServices](https://github.com/accessallow/MicroServices)**: the Spring Boot / Spring Cloud backend (Eureka, Gateway, Hystrix, Docker Compose).

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
