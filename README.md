# PAIOS — Personal AI Operating System

*One intelligence layer. Connected applications.*

PAIOS is an independently developed personal AI infrastructure project exploring how governed AI agents, persistent context and connected applications can operate as a unified ecosystem.

Rather than building isolated AI tools, PAIOS brings intelligence, data and application experiences together through a centralized architecture.

## The ecosystem

![PAIOS connected application ecosystem on laptop, phone, desktop assistant and widget; personal data masked.](assets/ecosystem.png)

### PAIOS Core
A web-based intelligence platform supporting agent orchestration, persistent context, domain management, data integration and governed workflows.

### PAIOS Local
A native macOS assistant featuring voice interaction, contextual assistance, controlled native actions and task delegation.

### PAIOS Fitness
A native iOS application featuring workout programming, session tracking, progress analytics, offline synchronization and home-screen widget integration.

### PAIOS Browser Extension
A Chrome extension supporting contextual assistance, browser interactions and governed research workflows.

### PAIOS Nutrition
An experimental native iOS foundation exploring nutrition tracking, nutrient calculation and durable data synchronization. Integration with Core remains under development.

## System architecture

PAIOS uses a centralized architecture that separates application interfaces, intelligence, persistent data and execution authority.

The Chief agent coordinates domain managers and specialists, while governance mechanisms define what agents can recommend, execute or submit for human approval.

Connected applications interact with shared infrastructure rather than maintaining isolated intelligence systems.

![Conceptual system architecture: connected clients, intelligence and arbitration, governance and shared data infrastructure.](assets/architecture.svg)

[Explore the system architecture](docs/architecture.md)

## Engineering highlights

**Governed AI agents**

Deterministic routing, defined authority boundaries, human approval and database-enforced execution controls.

**Reliable synchronization**

Durable offline queues, idempotent data ingestion, conflict detection and cancellation safeguards.

**Persistent context**

Shared conversation state, contextual grounding, evidence provenance and controlled memory promotion.

**Security-conscious architecture**

Database-level access controls, credential isolation, restricted native actions and private data storage.

## Technical documentation

- [System architecture](docs/architecture.md)
- [Agent governance](docs/agent-governance.md)
- [Fitness engineering](docs/fitness-engineering.md)

## Technology stack

**Web:** Next.js, React, TypeScript

**Native applications:** Tauri, Rust, SwiftUI, WidgetKit

**Infrastructure:** Supabase, PostgreSQL, Vercel

**Intelligence:** OpenAI API, agent orchestration, contextual grounding

## Project status

PAIOS is an independent, single-owner research and development project built through system design, AI-assisted development, iterative implementation and validation.

Core, Local, Fitness and the browser extension have implemented functionality. Native Nutrition remains an experimental development foundation.

This repository serves as a technical showcase. Application source code, personal records and operational infrastructure remain private.

Developed by Koen Kirschner.

[GitHub profile](https://github.com/koenkirschner21-oss) · [LinkedIn](https://www.linkedin.com/in/koenkirschner)
