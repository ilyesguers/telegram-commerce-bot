# Telegram Commerce & Stars Payment Engine (`EVE Store v3.0`)

[![Validate Python & PostgreSQL Persistence](https://github.com/ilyesguers/telegram-commerce-bot/actions/workflows/validate.yml/badge.svg)](https://github.com/ilyesguers/telegram-commerce-bot/actions/workflows/validate.yml)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776ab)](requirements.txt)
[![PostgreSQL 16](https://img.shields.io/badge/Database-PostgreSQL%2016%20%2B%20SQLAlchemy-336791)](database.py)
[![Telegram Stars](https://img.shields.io/badge/Payments-Idempotent%20Telegram%20Stars-0088cc)](bot9.py)

A multi-threaded **Python** and **PostgreSQL** digital commerce platform built on `pyTelegramBotAPI` and `SQLAlchemy`. Engineered specifically to survive ephemeral container filesystems (Railway / Docker) through transactional **PostgreSQL** state persistence, **atomic digital-key fulfillment**, **idempotent Telegram Stars (`XTR`) payment processing**, multi-channel event broadcasting, and an automated **PostgreSQL 16 GitHub Actions CI suite**.

> **Operations Guide:** [Database Backup & Zero-Loss Railway Migration (`BACKUP_AND_MIGRATION.md`)](BACKUP_AND_MIGRATION.md)

---

## Key Engineering Guarantees

- **Atomic Digital-Key Fulfillment (`database.purchase_key_atomic`):** Eliminates concurrent stock race conditions and double-selling by coupling inventory dequeueing, balance deduction, and purchase ledger recording inside a locked transactional boundary.
- **Idempotent Telegram Stars Ledger (`database.process_stars_payment_atomic`):** Tracks every processed `telegram_payment_charge_id` inside `bot_processed_star_payments` so retried Telegram webhook/polling deliveries never double-credit user balances—even across full database wipe-and-restore cycles.
- **Ephemeral-Disk Survival & Durable State (`database.py` + `bot5.py`):** Treats PostgreSQL (`users`, `bot_state`, `bot_processed_star_payments`) as the single source of truth with connection health pre-pinging (`pool_pre_ping=True`, `pool_recycle=1800`), continuous state synchronization (`bot5.py`), and `tempfile` + `os.fsync` + `os.replace` crash-safe local mirrors.
- **Zero-Downtime Snapshot Export & Restore (`export_full_backup` / `restore_full_backup`):** Exports complete relational + JSON state snapshots directly via authorized admin commands (`/backup` / `/restorebackup`) while preserving payment idempotency records.
- **Deduplicated Multi-Channel Broadcasting (`utils.py` + `tests/`):** Computes a deduplicated union across mandatory-subscription and managed marketing channels so VIP upgrades, flash sales, and high-value Stars conversions (`>20 XTR`) broadcast once per unique channel.
- **Background Callback Anti-Flood & HMAC Recovery (`bot8.py`):** Per-user sliding-window rate limiting (`5 callbacks/sec`, `60/min`) with escalating risk scores and auto-banning that never freezes UI keyboards for legitimate users, paired with an owner-ID-restricted, 3-attempt-capped HMAC `/recoveradmin` flow.

---

## System Architecture

```mermaid
flowchart TD
    TG["Telegram Bot API<br/>(Multi-Threaded Polling + Stars XTR)"] --> CORE["Core Orchestrator (bot.py)<br/>5-Locale i18n · Ranks · Tickets · Shop"]
    CORE --> PLUGINS["Modular Feature Subsystems (bot2.py – bot10.py)<br/>Stars & VIP · Anti-Abuse · Persistence Bridge · Admin CRM · Games"]
    CORE --> DB_LAYER["Transactional Persistence Layer (database.py)<br/>SQLAlchemy Engine · RLock Synchronization · Atomic Purchases"]
    PLUGINS --> DB_LAYER
    DB_LAYER --> PG[("PostgreSQL 16<br/>users · bot_state · bot_processed_star_payments")]
```

---

## Modular Subsystem Map

The codebase separates core routing (`bot.py`) and database invariants (`database.py`) from hot-pluggable domain extensions (`bot2.py`–`bot10.py`):

| Module | Domain Responsibility |
| :--- | :--- |
| `database.py` | **SQLAlchemy + PostgreSQL** persistence engine, `purchase_key_atomic`, `process_stars_payment_atomic`, and full JSON/relational backup & restore |
| `config.py` | Environment validation (`API_TOKEN`, `DATABASE_URL`), 6-tier loyalty rank tables (`Silver → Legend`), ticket categories, and 5-language localization (`AR`, `EN`, `FR`, `ES`, `VI`) |
| `bot.py` | Primary command router, shop checkout flow, support ticket lifecycle, referral tracking, and multi-channel management |
| `bot2.py` | VIP tier subscriptions, Telegram Stars conversion triggers, automated inventory restock hooks, and scheduled giveaways |
| `bot3.py` | Atomic checkout hardening, flash-sale discount calculation, and purchase anti-abuse guards |
| `bot4.py` | Interactive in-chat mini-games engine (PvE AI & PvP matchmaking rooms) |
| `bot5.py` | **Database Persistence Bridge** — background 4-second dirty-state synchronizer protecting ephemeral Railway filesystems across container redeploys |
| `bot6.py` | Linked channel/discussion-group reaction & comment-race event engine with automated admin winner reports |
| `bot7.py` | Comprehensive **Admin User CRM Panel** (live balance/VIP/rank editing, purchase & ticket auditing, direct messaging, account purge) |
| `bot8.py` | Sliding-window callback flood protection (`callback_tracker`) and owner-restricted HMAC emergency recovery |
| `bot9.py` | **Telegram Stars (`XTR`) Control Plane** (`/stars` admin console, invoice creation, reward wheel integration) |
| `bot10.py` | Progressive message animation sequences and localized rich-HTML UI formatting |
| `shop_ui.py` / `keyboards.py` | Localized storefront view templates and forward-compatible Telegram Bot API 9.4 inline/reply keyboard builders (`utils.py`) |

---

## Continuous Integration & Automated Testing

Every push and pull request runs [`.github/workflows/validate.yml`](.github/workflows/validate.yml) across two GitHub Actions jobs:

1. **Static & Bytecode Hygiene (`syntax`):** Verifies zero `.pyc` / `__pycache__` artifacts are tracked, compiles all Python modules under Python 3.11 (`python -m compileall`), and checks diff whitespace.
2. **Live PostgreSQL 16 Transactional Smoke Suite (`postgres-smoke`):**
   - Runs unit regression tests (`python -m unittest discover -s tests -v`) covering channel union deduplication and duplicate Telegram Stars broadcast suppression ([`tests/test_channel_broadcasting.py`](tests/test_channel_broadcasting.py)).
   - Boots a real **`postgres:16`** service container and executes an end-to-end integration test exercising `init_db()`, `purchase_key_atomic()`, duplicate `process_stars_payment_atomic()` charge rejection, full `export_full_backup()`, destructive table wipe, `restore_full_backup()`, and post-restore payment idempotency.

---

## Local Setup & Deployment

```bash
git clone https://github.com/ilyesguers/telegram-commerce-bot.git
cd telegram-commerce-bot

python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Configure environment variables (see .env.example)
cp .env.example .env

# Run unit tests (uses in-memory SQLite test harness by default)
python -m unittest discover -s tests -v

# Start the bot against PostgreSQL
python bot.py
```

### Environment Variables (`.env.example`)

| Variable | Required | Description |
| :--- | :---: | :--- |
| `API_TOKEN` | Yes | Telegram Bot API token issued by `@BotFather` |
| `DATABASE_URL` | Yes | PostgreSQL connection string (`postgresql://user:pass@host:5432/dbname`) |
| `RECOVERY_SECRET` | No | Optional secret passphrase enabling `/recoveradmin` for allowlisted owner IDs |

### Cloud Deployment (Railway)
Includes a [`Procfile`](Procfile) (`worker: python bot.py`). Provision a **PostgreSQL** service in the same Railway project, link `DATABASE_URL` and `API_TOKEN`, and keep replica count at `1` for long-polling consistency. For migrating live production data between PostgreSQL instances without losing balances or payment idempotency history, follow [`BACKUP_AND_MIGRATION.md`](BACKUP_AND_MIGRATION.md).
