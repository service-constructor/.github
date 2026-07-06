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

## Cryptography & keys

The platform uses **two separate asymmetric key pairs per service**, for two
different guarantees that flow in opposite directions. They are independent —
signing is not encryption — and each service therefore holds **two private
keys**. A third, unrelated key (the auth service's JWT secret) protects user
sessions and is not part of the service key model.

| Purpose | Algorithm | Private key holder | Public key holder | Guarantee |
|---------|-----------|--------------------|-------------------|-----------|
| **Quote / callback signing** | Ed25519 | the **service backend** | the **platform** (registry, under a `kid`) | *authenticity* — only the service could have issued this quote, and it wasn't altered in transit |
| **User-id sealing** | X25519 (libsodium `crypto_box_seal`) | the **service backend** | the **wallet shell** (fetched from the registry) | *confidentiality + unforgeability* — only the service can open the user id, and the mini-app front-end cannot forge it |

The wallet shell holds **no service key of its own**: it only seals with each
service's *public* X25519 key. Identity originates from the user's session in
the shell BFF, not from a shell-held private key.

### Flow 1 — encrypted identity (X25519 sealed box)

The mini-app front-end runs inside an iframe and is untrusted, so the user id is
never handed to it in a form it can tamper with.

1. The shell BFF resolves the authenticated user from the session (`/v1/auth/me`).
2. It fetches the target service's **public** X25519 key from the platform
   registry (`GET /v1/services/{id}/info` → `encryptionPublicKey`).
3. It seals the user id to that key with `crypto_box_seal` (an *anonymous*
   sealed box — ephemeral sender, no signature) and hands the mini-app both a
   plaintext `userId` (display hint only, **not** to be trusted) and the sealed
   `encUserId`.
4. The mini-app forwards `encUserId` to **its own backend**, which opens it with
   its **private** X25519 key (`crypto_box_seal_open` / Go `box.OpenAnonymous`).
   A forged ciphertext, or one sealed to a different key, fails to open and is
   rejected.

The front-end cannot read or forge the identity; only the service backend
learns the trusted user id.

### Flow 2 — signed quote (Ed25519)

1. The service backend builds a quote and signs the canonical bytes (the quote
   with `sig` blanked) with its **private** Ed25519 key, stamping `kid` + `sig`.
2. The platform verifies the signature with the service's **public** Ed25519 key
   (selected by `kid`) before moving any money. A tampered `amount` breaks the
   signature and the payment is refused. The same key signs the async
   finalization `Callback`.

### Where the private keys live

Both key pairs are loaded on startup from an inline env var (preferred for
deploys) or a file on disk, and are **auto-generated on first run** if absent.
The conventions are identical across all reference services (Go and TS):

| | Ed25519 (signing) | X25519 (sealing) |
|---|---|---|
| Inline env | `PRIVATE_KEY_PEM` | `ENC_PRIVATE_KEY_B64` |
| File path env | `PRIVATE_KEY_PATH` (default `keys/service.private.pem`) | `ENC_PRIVATE_KEY_PATH` (default `keys/enc.private.key`) |
| On-disk format | PKCS#8 PEM | raw 32-byte key, standard base64 |
| Key id env | `SERVICE_KID` (e.g. `coffee-svc-key-1`) | — (no rotation id) |

Private key files are written with `0600` permissions. The matching **public**
keys are published to the platform registry when the service registers: the
Ed25519 public key under `PublicKeys[].kid`, and the X25519 public key as
`EncryptionPublicKey`. Go and TS services are byte-compatible on both
constructions, so a mini-app written in either language speaks the same wire
protocol.

Reference services using this exact model: `example-coffee-service` (Go),
`vpn-service` (Go), `telegram-stars-service` (Go), and `example-image-service`
(TS).

## Getting started

Each repo has its own README with run instructions. A typical local stack:
`ledger` → `auth` → `engine` → `wallet-shell` + a service (`example-*-service`)
and its mini-app, all against a local Postgres.
