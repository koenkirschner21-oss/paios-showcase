# System Architecture

## Architectural objective

PAIOS explores how multiple application interfaces can operate around a shared intelligence and data infrastructure without duplicating context, authority or application logic.

## Central intelligence platform

PAIOS Core is a Next.js and TypeScript application supported by Supabase and PostgreSQL.

Core provides centralized application services, agent orchestration, authentication, persistent storage and governed execution.

## Connected clients

| Client | Technology | Responsibility |
|---|---|---|
| Core Web | Next.js, React | Central intelligence and domain interfaces |
| Local | Tauri, Rust, React | Native desktop assistance |
| Fitness | SwiftUI, WidgetKit | Mobile workout management |
| Browser Extension | Chrome Manifest V3 | Browser context and research workflows |
| Nutrition | SwiftUI | Experimental native nutrition foundation |

The native Nutrition application has not yet been integrated with Core.

## Intelligence architecture

The Chief agent coordinates requests through deterministic routing and delegates domain-specific responsibilities to specialized managers.

Implemented managers cover Health, Academics and Career. Health additionally incorporates specialized agents for training, cardiovascular activity, nutrition and recovery.

Agents use shared contextual data rather than independently reconstructing application state.

## Data infrastructure

The system uses relational storage, database migrations, row-level security, private object storage and controlled application interfaces.

Persistent conversation state supports continuity across the web, desktop and browser interfaces.

Data provenance is preserved through source-aware records, correction events and controlled promotion of information into persistent memory.

## Security boundaries

Application clients operate with restricted user credentials. Sensitive operations remain controlled by server-side and database-level authorization.

Native application actions are bounded by explicit capabilities and allowlists.

## Architectural principles

- Centralize shared intelligence and application state.
- Separate recommendations from execution authority.
- Preserve original evidence and source identity.
- Design synchronization around retries and conflicts.
- Maintain explicit boundaries between implemented and unavailable capabilities.

## Current scope

PAIOS is designed for a single owner. Multi-user operation, commercial distribution and native Nutrition integration are outside the currently implemented scope.

This document describes the repository-supported architecture rather than independently verified production infrastructure.
