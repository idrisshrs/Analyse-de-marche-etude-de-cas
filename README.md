# Market-analysis service: architecture case study

Architecture write-up of the work I did as a software development intern at KOBENZO (April to June 2026) on an existing mobile application of a small company. I continued working on the application after the internship (July and August 2026).

This repository contains documentation only. It does not include any source code from the company's application, and nothing here is an operational guide.

![Illustration of the flow, from public data to the signal shown in the app](docs/overview.webp)

*Illustration based on my internship report, not a screenshot of the company's application.*

**How to read this repository:** context, then the four areas of my work, then the limits. There is nothing to install or run.

## Context

The application was already built when I joined: a React Native mobile app, a Ruby on Rails backend and a PostgreSQL database. I contributed to the existing product. I did not build it, and I do not present it as my own project.

My work covered four areas:

1. an independent market-analysis service that I wrote in Python;
2. the integration of that service with the Rails backend and the mobile app;
3. a usable local environment and the migration of the services to Render;
4. build issues and Android build preparation (no publication).

## 1. Market-analysis service (Python, FastAPI)

I developed a FastAPI service that the Rails backend calls to obtain a market-analysis signal. It combines:

- technical indicators computed on public market data;
- a reading of RSS feeds;
- a combined signal, returned as JSON.

Design constraint: the service is independent from the application database. Business rules and persistence stay in Rails, and the analysis service only receives a request and returns a result.

## 2. Integration

Request flow:

```mermaid
flowchart LR
  A[React Native app] --> B[Rails API]
  B --> C[FastAPI analysis service]
  C --> D[(Public market data and RSS feeds)]
  C -- JSON signal --> B
  B --> E[(PostgreSQL)]
  B -- formatted response --> A
```

The mobile app never calls the analysis service directly, and the service has no direct access to PostgreSQL. On the app side, I worked on displaying the analysis and on the history of past analyses.

## 3. Local environment and infrastructure

- Reproducible local backend with Docker (Dockerfile and docker-compose), to run the Rails backend without installing Ruby on my machine.
- Contribution to moving the backend stack (Rails, FastAPI service, PostgreSQL) to Render, then to stabilising it.
- Restoring the environment configuration needed by these services.
- Checking the integration between the backend and the mobile application.

## 4. Mobile and Android

- Fixing dependency and build problems in the existing React Native project.
- Debugging integrations between the app and the backend.
- Preparing the Android builds. This repository makes no claim about publication.

## Stack

| Area | Technologies |
| --- | --- |
| Mobile | React Native |
| Backend | Ruby on Rails |
| Analysis service | Python, FastAPI |
| Data | PostgreSQL, RSS feeds |
| Infrastructure | Render, Docker, Git and GitHub |

## What I took from it

- Working inside an existing codebase: reading it, finding what was broken, and changing it without breaking what already worked.
- Adding a service next to an existing backend while respecting its boundaries (Rails owns the data, the new service does not access the database).
- Debugging across several layers: dependencies, build, network, database.

## Limits

The service produces analysis signals, not predictions, and I wrote no automated tests during the internship: my checks were manual, on an emulator. More limits are on the [portfolio page](https://idrisshrs.github.io/experience/kobenzo/).

## Confidentiality

Deliberately left out: application source code, credentials and keys, database contents, internal URLs, user data and any access procedure. The goal is to describe the technical scope of my internship, not to document KOBENZO's systems.

## Internship

KOBENZO, April to June 2026. Software development intern, contribution to an existing mobile application (backend, APIs, infrastructure).
