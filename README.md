# RCB Auto-Ticket Booking Agent ⚡🏏

A fully automated AI agent that monitors the RCB ticket website, detects new match listings, and books tickets instantly — all orchestrated through a LangGraph state machine with a Telegram bot interface.

## Architecture

See [Architecture Diagram](Architecture/rcb_architecture.html) for the visual system design.

```
User (Telegram) → Bot → Celery Queue → LangGraph Agent
                                          ├─ MatchMonitor (Playwright)
                                          ├─ AvailabilityChecker
                                          ├─ BookingExecutor (Playwright)
                                          ├─ PaymentRouter (UPI/Card)
                                          └─ Notifier (Telegram)
```

## Quick Start

### 1. Setup Environment

```bash
# Clone and enter project
cd RCB_Buy_Ticket_Agent

# Create virtual environment
python -m venv venv
source venv/bin/activate  # macOS/Linux

# Install dependencies
pip install -r requirements.txt

# Install Playwright browsers
playwright install chromium

# Copy and configure environment
cp .env.example .env
# Edit .env with your Telegram bot token, Redis URL, etc.
```

### 2. Generate Fernet Key

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
# Add output to FERNET_KEY in .env
```

### 3. Start with Docker Compose (Recommended)

```bash
docker-compose up -d
```

### 4. Or Start Manually

```bash
# Terminal 1: Redis
redis-server

# Terminal 2: Celery Worker
celery -A worker.celery_app worker --loglevel=info

# Terminal 3: Celery Beat (periodic monitoring)
celery -A worker.celery_app beat --loglevel=info

# Terminal 4: Main App (FastAPI + Bot + Monitor)
python main.py
```

## Telegram Commands

| Command | Description |
|---------|-------------|
| `/start` | Welcome message and guide |
| `/setup email:... pass:... stand:... upi:...` | Configure account |
| `/book 2 tickets for RCB vs CSK` | Book tickets |
| `/status` | Check active bookings |
| `/cancel` | Cancel active bookings |
| `/alerts` | Toggle match monitoring alerts |

You can also send natural language: *"Book 2 tickets for next RCB match"*

## State Machine

```
IDLE → MONITORING → MATCH_DETECTED → BOOKING_INIT
     → SEAT_SELECTION → CHECKOUT → AWAITING_PAYMENT → CONFIRMED
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Backend | FastAPI + Uvicorn |
| Bot | python-telegram-bot |
| Browser | Playwright (stealth Chromium) |
| AI Agent | LangGraph + LangChain |
| Queue | Redis + Celery |
| Database | SQLAlchemy (PostgreSQL / SQLite) |
| Scheduler | APScheduler + Celery Beat |
| Encryption | Fernet (AES-256) |
| CAPTCHA | 2Captcha / CapSolver |

## Project Structure

```
├── main.py              # Entry point
├── core/                 # Config, encryption, Redis cache
├── db/                   # SQLAlchemy models & engine
├── agent/                # LangGraph state machine & nodes
├── services/             # Monitor, booking, session pool, CAPTCHA, payment
├── bot/                  # Telegram bot handlers
├── worker/               # Celery tasks
├── api/                  # FastAPI routes
├── docker-compose.yml    # Full stack deployment
└── Architecture/         # System design diagram
```

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Service health check |
| `GET` | `/bookings/{id}` | Booking status |
| `GET` | `/matches` | List detected matches |
| `POST` | `/monitor/trigger` | Manual monitoring trigger |
