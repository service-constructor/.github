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

## Криптография и ключи

> Раздел на русском: подробная схема того, как в системе устроены ключи,
> шифрование идентичности пользователя и подпись котировок.

В платформе у **каждого сервиса две независимые асимметричные пары ключей** —
для двух разных гарантий, которые действуют в противоположных направлениях.
Подпись и шифрование — это разные задачи, поэтому каждый сервис хранит **два
приватных ключа**. Отдельно существует третий, не связанный с этим ключ —
секрет JWT сервиса `auth`, которым защищаются пользовательские сессии; он не
входит в модель ключей сервиса.

| Задача | Алгоритм | Приватный ключ у | Публичный ключ у | Гарантия |
|--------|----------|------------------|------------------|----------|
| **Подпись котировки / колбэка** | Ed25519 | **бэкенда сервиса** | **платформы** (в реестре, под `kid`) | *подлинность* — котировку выпустил именно сервис, и её не изменили по пути |
| **Шифрование userId** | X25519 (libsodium `crypto_box_seal`) | **бэкенда сервиса** | **бэкенда кошелька (shell BFF)** — берёт из реестра | *конфиденциальность + невозможность подделки* — открыть userId может только сервис, а фронт мини-аппа не может его подделать |

Ключевая идея по идентичности: **бэкенд кошелька шифрует userId публичным
ключом сервиса; шифртекст передаётся в мини-апп; бэкенд мини-аппа расшифровывает
его своим приватным ключом.** У самого кошелька **своей пары ключей нет** — он
только шифрует чужим (сервисным) публичным ключом. Личность пользователя берётся
из его сессии в shell BFF, а не из какого-либо приватного ключа кошелька.

### Общая карта: кто чем владеет

```
                       РЕЕСТР ПЛАТФОРМЫ (engine)
                 ┌───────────────────────────────────┐
                 │  на каждый сервис хранит ПУБЛИЧНЫЕ: │
                 │   • Ed25519 pub  (PublicKeys[kid]) │
                 │   • X25519  pub  (EncryptionPublicKey) │
                 └───────────────────────────────────┘
                    ▲ публикуются                 │ shell берёт
                    │ при регистрации             │ X25519 pub отсюда
                    │ сервиса                     ▼
   ┌────────────────────────┐            ┌────────────────────────┐
   │   БЭКЕНД СЕРВИСА        │            │  БЭКЕНД КОШЕЛЬКА (shell)│
   │  ПРИВАТНЫЕ ключи:       │            │  своих ключей НЕТ       │
   │   • Ed25519 priv (подпись)          │  (только шифрует чужим  │
   │   • X25519  priv (расшифровка)      │   публичным X25519)     │
   └────────────────────────┘            └────────────────────────┘
```

### Поток 1 — зашифрованная идентичность (X25519, sealed box)

Фронт мини-аппа работает внутри iframe и **не является доверенной средой**,
поэтому userId никогда не передаётся ему в виде, который можно подменить.

```
 ПОЛЬЗОВАТЕЛЬ                                              СЕРВИС
    │  открывает мини-апп                                    ▲
    ▼                                                        │
┌──────────────┐  ① кто это? (сессия)   ┌──────────────┐     │
│  ФРОНТ SHELL │───────────────────────►│   auth /me   │     │
│   (React)    │◄───────────────────────│  userId=U123 │     │
└──────┬───────┘                        └──────────────┘     │
       │ POST /api/open-service {serviceId}                  │
       ▼                                                     │
┌──────────────────────────────────────────┐                │
│        БЭКЕНД КОШЕЛЬКА (shell BFF)         │                │
│                                           │  ② берёт X25519 pub сервиса
│  ② GET /v1/services/{id}/info ────────────┼──► encryptionPublicKey
│                                           │                │
│  ③ sealed = crypto_box_seal(              │                │
│         "U123",  X25519_pub_сервиса )     │   ШИФРУЕТ публичным
│     encUserId = base64(sealed)            │   ключом СЕРВИСА
└──────┬────────────────────────────────────┘                │
       │  ④ отдаёт фронту: { userId:"U123" (подсказка),       │
       │                    encUserId:"<шифртекст>" }         │
       ▼                                                     │
┌──────────────┐   getContext (postMessage bridge)           │
│  ФРОНТ SHELL │──────────────────────────────────┐          │
└──────────────┘                                  ▼          │
                                        ┌────────────────────┐│
                                        │  ФРОНТ МИНИ-АППА    ││
                                        │  (внутри iframe)   ││
                                        │  видит encUserId,  ││
                                        │  но открыть НЕ может││
                                        └─────────┬──────────┘│
                                                  │ ⑤ POST /decrypt-user
                                                  ▼ { encUserId }
                                        ┌────────────────────┐│
                                        │  БЭКЕНД МИНИ-АППА   │┘
                                        │  ⑥ crypto_box_seal_open(
                                        │       encUserId,
                                        │       X25519_priv_сервиса )
                                        │   РАСШИФРОВЫВАЕТ своим
                                        │   ПРИВАТНЫМ ключом → "U123"
                                        └────────────────────┘
```

Пошагово:

1. **Бэкенд кошелька** определяет пользователя по сессии (httpOnly-cookie),
   запрашивая `/v1/auth/me` → авторитетный `userId`.
2. Берёт **публичный** X25519-ключ нужного сервиса из реестра платформы
   (`GET /v1/services/{id}/info` → `encryptionPublicKey`).
3. **Шифрует** `userId` этим ключом через `crypto_box_seal` — это *анонимный*
   sealed box (эфемерный отправитель, без подписи). Результат — `encUserId`.
4. Отдаёт фронту кошелька, тот прокидывает мини-аппу через bridge (`getContext`)
   **два** поля:
   - `userId` — открытый, **только для отображения**, доверять нельзя;
   - `encUserId` — зашифрованный, доверенный, но **фронт его прочитать не может**
     (у фронта нет приватного ключа).
5. **Мини-апп передаёт `encUserId` своему бэкенду** (`POST /decrypt-user`).
6. **Бэкенд мини-аппа расшифровывает** его своим **приватным** X25519-ключом
   (`crypto_box_seal_open` в TS / `box.OpenAnonymous` в Go) и получает настоящий
   `userId`. Подделанный шифртекст (или запечатанный под чужой ключ) не
   открывается и отвергается.

Итог: фронт **не может ни прочитать, ни подделать** идентичность; доверенный
userId узнаёт только бэкенд сервиса, расшифровав его.

### Поток 2 — подписанная котировка (Ed25519)

Обратное направление: здесь **сервис доказывает платформе**, что цена настоящая.

```
┌────────────────────┐  ① строит quote и подписывает          ┌──────────────┐
│  БЭКЕНД МИНИ-АППА   │     каноничные байты (sig="")           │  ПЛАТФОРМА    │
│                    │     ПРИВАТНЫМ Ed25519 → kid + sig        │   (engine)   │
│  signQuote(...)    │────────────────────────────────────────►│              │
│                    │        { amount, userId, …, kid, sig }   │  ② verify    │
└────────────────────┘                                         │  ПУБЛИЧНЫМ    │
                                                               │  Ed25519 по   │
   если amount подменили ─► подпись не сходится ─► оплата ✗    │  kid из реестра
                                                               │  ok ─► двигает │
                                                               │  деньги        │
                                                               └──────────────┘
```

1. Бэкенд сервиса строит котировку, обнуляет `sig`, маршалит в каноничные
   байты и подписывает **приватным** Ed25519, проставляя `kid` + `sig`.
2. Платформа проверяет подпись **публичным** Ed25519 сервиса (выбирается по
   `kid`) до любого движения денег. Подмена, например, `amount` ломает подпись —
   оплата отклоняется. Тем же ключом подписывается асинхронный `Callback`
   (финализация заказа).

### Где лежат приватные ключи

Обе пары ключей загружаются при старте либо из inline-переменной окружения
(предпочтительно для деплоя), либо из файла на диске, и **автогенерируются при
первом запуске**, если отсутствуют. Соглашения одинаковы во всех референсных
сервисах (Go и TS):

| | Ed25519 (подпись) | X25519 (шифрование) |
|---|---|---|
| Inline env | `PRIVATE_KEY_PEM` | `ENC_PRIVATE_KEY_B64` |
| Путь к файлу (env) | `PRIVATE_KEY_PATH` (по умолч. `keys/service.private.pem`) | `ENC_PRIVATE_KEY_PATH` (по умолч. `keys/enc.private.key`) |
| Формат на диске | PKCS#8 PEM | сырые 32 байта, стандартный base64 |
| Идентификатор ключа | `SERVICE_KID` (напр. `coffee-svc-key-1`) | — (без id ротации) |

Файлы приватных ключей пишутся с правами `0600`. Соответствующие **публичные**
ключи публикуются в реестр платформы при регистрации сервиса: Ed25519 — под
`PublicKeys[].kid`, X25519 — как `EncryptionPublicKey`. Go- и TS-сервисы
байт-совместимы в обеих конструкциях, поэтому мини-апп на любом из языков
говорит на одном и том же протоколе.

Референсные сервисы, использующие ровно эту модель: `example-coffee-service`
(Go), `vpn-service` (Go), `telegram-stars-service` (Go) и
`example-image-service` (TS).

## Getting started

Each repo has its own README with run instructions. A typical local stack:
`ledger` → `auth` → `engine` → `wallet-shell` + a service (`example-*-service`)
and its mini-app, all against a local Postgres.
