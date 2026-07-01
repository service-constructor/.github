# Service Constructor

**An open-source platform for embedding third-party mini-apps into a fintech
wallet and settling their payments through a saga orchestrator.**

A wallet ("shell") embeds third-party services as mini-apps in a WebView. When a
user buys something, the service issues a **signed quote**; the platform runs a
**payment saga** (freeze → execute → capture/release) against a double-entry
ledger, with a signed consent binding the user's approval to the exact quote.
Identity is handed to each mini-app as an **encrypted, unforgeable user id**
(X25519 sealed box). Everything is language-agnostic — service backends here are
written in both TypeScript and Go.

## Architecture

```
   ┌────────────────────────── wallet-shell (cabinet) ──────────────────────────┐
   │  React SPA + Node BFF · hosts mini-apps in an iframe (postMessage bridge)   │
   │  register/login · balances · consent screen · pays over the session        │
   └───────┬───────────────────────────────┬───────────────────────────┬────────┘
           │ getContext/prepare/pay        │ /v1/services/pay          │ open-service
           ▼                               ▼                           ▼ (sealed userId)
   ┌───────────────┐   quote     ┌──────────────────┐  freeze/    ┌──────────────┐
   │  mini-app     │───────────► │      engine      │  capture    │    ledger    │
   │ (image/coffee)│ ◄───────────│  payment saga +  │───────────► │ double-entry │
   └──────┬────────┘   order     │ service registry │  release    │  + accounts  │
          │ /quote /execute      └───────┬──────────┘             └──────────────┘
          │ /decrypt-user                │ auth (JWT)
          ▼                              ▼
   ┌───────────────┐             ┌──────────────┐        ┌──────────┐
   │ service backend│            │     auth     │        │ admin-ui │
   │ (TS or Go)     │            │ identity/JWT │        │ registry │
   └───────────────┘             └──────────────┘        └──────────┘
```

## Repositories

### Platform
| Repo | What it is |
|------|------------|
| [engine](https://github.com/service-constructor/engine) | The core platform (Go). gRPC + grpc-gateway HTTP, Postgres. Payment saga, service registry, transactional outbox, public service catalog. |
| [ledger](https://github.com/service-constructor/ledger) | Settlement service (Go). Double-entry, append-only journal + materialized balances; also the accounts service (wallet/user/memo). |
| [auth](https://github.com/service-constructor/auth) | Identity service (Go). Register/login (bcrypt), issues HS256 JWTs, provisions ledger accounts. |

### Apps
| Repo | What it is |
|------|------------|
| [wallet-shell](https://github.com/service-constructor/wallet-shell) | The end-user wallet (React SPA + Node BFF). Hosts mini-apps in an iframe, renders the consent screen, pays over the session. |
| [admin-ui](https://github.com/service-constructor/admin-ui) | Admin console (React + Vite). Manage the service registry, generate/rotate keys, configure fees and storefront fields. |

### Examples
| Repo | What it is |
|------|------------|
| [example-image-service](https://github.com/service-constructor/example-image-service) | Reference service backend (Node/TS): sells random images. Signs Ed25519 quotes, X25519 sealed-box identity. |
| [example-image-miniapp](https://github.com/service-constructor/example-image-miniapp) | Reference mini-app (React): the "Image Shop" web app. |
| [example-coffee-service](https://github.com/service-constructor/example-coffee-service) | Reference service backend **in Go**: a coffee shop. Proves the platform is language-agnostic — same quote/sealed-box contract, no manual JSON canonicalization. |
| [example-coffee-miniapp](https://github.com/service-constructor/example-coffee-miniapp) | Reference mini-app (React): the "Coffee Shop" web app. |

## Key ideas

- **Signed quote + signed consent.** A service signs its quote (Ed25519); the
  wallet binds the user's approval to that exact quote. The platform verifies
  both before moving money.
- **Payment saga.** freeze → execute → capture (or release on failure), with a
  transactional outbox and a reconciler that queries the service before
  compensating.
- **Encrypted identity.** The shell seals the user id to each service's X25519
  key; only that service can open it — the mini-app learns an id it cannot forge.
- **Pluggable boundaries.** Auth, ledger, and the executor are replaceable
  interfaces, so integrators can wire in their own identity/settlement systems.

## Getting started

Each repo has its own README with run instructions. A typical local stack:
`ledger` → `auth` → `engine` → `wallet-shell` + a service (`example-*-service`)
and its mini-app, all against a local Postgres.
