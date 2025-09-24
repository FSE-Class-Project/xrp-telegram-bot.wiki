
## Overview

The XRP Telegram Bot is a cryptocurrency wallet bot that allows users to manage XRP transactions through Telegram. The project uses a webhook-based architecture in production and polling for local development.

### Key Technologies
- **Backend**: FastAPI (Python 3.10+)
- **Bot Framework**: python-telegram-bot
- **Database**: PostgreSQL (production) / SQLite (development)
- **Blockchain**: XRP Ledger (TestNet)
- **Deployment**: Render.com
- **Version Control**: Git with branch-based workflow

## Repository Structure

```
xrp-telegram-bot/
├── backend/                 # FastAPI backend
│   ├── api/                # API routes and endpoints
│   ├── database/           # Database models and connections
│   ├── services/           # Business logic (XRP, user, price services)
│   ├── utils/              # Utility functions (encryption, etc.)
│   └── main.py            # Main FastAPI application
├── bot/                    # Telegram bot
│   ├── handlers/          # Command and message handlers
│   ├── keyboards/         # Telegram keyboard layouts
│   ├── messages/          # Message templates
│   └── main.py           # Bot entry point
├── tests/                 # Test files
├── alembic/              # Database migrations
├── .github/workflows/    # CI/CD pipelines
├── requirements.txt      # Python dependencies
├── render.yaml          # Render deployment configuration
├── .env.example         # Environment variables template
└── README.md           # Project documentation
```

## Development Workflow

### Branch Strategy

```mermaid
graph LR
    A[dev/name] --> B[main]
    B --> C[prod]
    C --> D[Render Deploy]
```

1. **`dev/[name]`** - Personal development branches
   - Create from `main`
   - Used for feature development
   - Example: `dev/ces`, `dev/joe`, `dev/sam`, `dev/victor`

2. **`main`** - Integration branch
   - Merge target for dev branches
   - Used for testing and integration
   - Not deployed automatically

3. **`prod`** - Production branch
   - Only tested, stable code
   - Auto-deploys to Render
   - Protected branch (requires PR review)

### Development Flow

```bash
# 1. Start new feature
git checkout main
git pull origin main
git checkout -b dev/yourname

# 2. Make changes
# ... edit files ...
git add .
git commit -m "Feature: Your feature description"

# 3. Push to your dev branch
git push origin dev/yourname

# 4. Create PR to main
# Go to GitHub and create pull request dev/yourname → main

# 5. After review and testing, merge to main
git checkout main
git merge dev/yourname

# 6. Deploy to production
git checkout prod
git merge main
git push origin prod  # This triggers Render deployment
```

## Environment Setup

### Prerequisites

- Python 3.10 or higher
- Git
- PostgreSQL (optional for local production-like testing)
- Telegram Bot Token (from [[@BotFather](https://t.me/botfather)](https://t.me/botfather))

### Initial Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/FSE-Class-Project/xrp-telegram-bot.git
   cd xrp-telegram-bot
   ```

2. **Create virtual environment**
   ```bash
   # Windows (PowerShell)
   python -m venv venv
   .\venv\Scripts\Activate.ps1

   # Mac/Linux
   python -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with keys and config
   ```

### Environment Variables

Create a `.env` file with these key variables:

```env
# Development Environment
ENVIRONMENT=development
DEBUG=true

# Telegram Bot
TELEGRAM_BOT_TOKEN=bot_token_here

# Database (SQLite for development)
DATABASE_URL=sqlite:///./xrp_bot.db

# Security (generate using init_project.py)
ENCRYPTION_KEY=generate_a_32_byte_key
JWT_SECRET=jwt_secret

# XRP TestNet
XRP_NETWORK=testnet
XRP_WEBSOCKET_URL=wss://s.altnet.rippletest.net:51233
XRP_JSON_RPC_URL=https://s.altnet.rippletest.net:51234
XRP_FAUCET_URL=https://faucet.altnet.rippletest.net/accounts

# API Configuration
API_URL=http://localhost:8000
API_PORT=8000
```

## Local Development

### Running Locally (Polling Mode)

Local development uses **polling** mode where the bot continuously checks for updates:

```bash
# Terminal 1: Start Backend API
cd xrp-telegram-bot
source venv/bin/activate  # or .\venv\Scripts\Activate.ps1 on Windows
python -m backend.main

# Terminal 2: Start Telegram Bot (Polling)
cd xrp-telegram-bot
source venv/bin/activate  # or .\venv\Scripts\Activate.ps1 on Windows
python -m bot.main
```

### Local Development Architecture

```mermaid
graph TB
    A[Telegram User] --> B[Telegram Servers]
    B <--> C[Bot Polling]
    C <--> D[Bot Handlers]
    D <--> E[Backend API :8000]
    E <--> F[SQLite DB]
    E <--> G[XRP TestNet]
```

### Key Differences in Local Development

1. **Polling vs Webhooks**: Bot uses polling (continuous checking)
2. **Database**: SQLite instead of PostgreSQL
3. **Single Machine**: Everything runs on localhost
4. **Hot Reload**: Code changes auto-reload (when DEBUG=true)
5. **Logs**: More verbose logging for debugging

### Testing Bot Commands Locally

1. Start both backend and bot
2. Open Telegram and search for XRP TestNet bot
3. Test commands:
   ```
   /start - Register/initialize
   /balance - Check balance
   /send - Send XRP
   /price - Check XRP price
   /help - Show commands
   ```

## Testing

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=backend --cov=bot

# Run specific test file
pytest tests/test_xrp_service.py

# Run with verbose output
pytest -v
```

### Pre-commit Hooks

Install pre-commit hooks for code quality:

```bash
# Install pre-commit
pip install pre-commit

# Install hooks
pre-commit install

# Run manually
pre-commit run --all-files
```

This runs:
- Black (code formatting)
- Ruff (linting)
- File ending checks
- JSON/YAML validation

## Deployment to Render

### Production Architecture (Webhooks)

```mermaid
graph TB
    A[Telegram User] --> B[Telegram Servers]
    B --> C[Webhook HTTPS]
    C --> D[Render Web Service]
    D --> E[FastAPI Backend]
    E --> F[Bot Handlers]
    E <--> G[PostgreSQL]
    E <--> H[XRP TestNet]
```

### Key Differences in Production

1. **Webhooks**: Telegram sends updates directly to our server on Render
2. **Database**: PostgreSQL instead of SQLite
3. **Environment**: Linux containers on Render
4. **Security**: HTTPS, encrypted secrets
5. **Single Process**: Bot runs inside FastAPI (no separate bot process)

### Deployment Process

1. **Merge to prod branch**
   ```bash
   git checkout prod
   git merge main
   git push origin prod
   ```

2. **Automatic deployment triggers**
   - Render detects push to `prod`
   - Builds new container
   - Runs database migrations
   - Starts web service
   - Registers webhook with Telegram

3. **Manual deployment** (if needed)
   - Go to [[Render Dashboard](https://dashboard.render.com/web/srv-d2tceth5pdvs739e6g80)](https://dashboard.render.com/web/srv-d2tceth5pdvs739e6g80)

   - Click "Manual Deploy"
   - Deploy latest commit

### Render Configuration

The `render.yaml` file configures:
- Web service (FastAPI + Bot)
- Environment variables
- Build and start commands
- Health checks
- Auto-deploy from `prod` branch

### Required Render Environment Variables

Set these in Render Dashboard → Environment:

```
TELEGRAM_BOT_TOKEN=bot_token
DATABASE_URL=(auto-set by Render)
ENCRYPTION_KEY=(generate once, keep forever)
```

### Monitoring Deployment

1. **Check logs**: Render Dashboard → Logs
2. **Health endpoint**: https://xrp-bot-api.onrender.com/health
3. **Webhook info**: https://xrp-bot-api.onrender.com/webhook/info
4. **Test bot**: Send `/start` in Telegram

## Troubleshooting

### Common Issues

#### Bot Not Responding (Local)

```bash
# Check if both services are running
curl http://localhost:8000/health  # Should return {"status": "healthy"}

# Check bot token
echo $TELEGRAM_BOT_TOKEN  # Should show actual token

# Check logs for errors
# Look for connection errors or invalid token messages
```

#### Bot Not Responding (Production)

```bash
# Check webhook registration
curl https://api.telegram.org/bot<YOUR_TOKEN>/getWebhookInfo

# Check Render logs for errors
# Common issues: missing TELEGRAM_BOT_TOKEN, database connection failed
```

#### Database Issues

```bash
# Local: Reset database
rm xrp_bot.db
python -c "from backend.database.connection import init_database; init_database()"

# Production: Run migrations
# SSH into Render service or redeploy
```

#### XRP TestNet Issues

```bash
# TestNet might be down, check status:
curl https://s.altnet.rippletest.net:51234

# Faucet rate limited: wait 1 minute between funding requests
```

### Development vs Production Checklist

| Aspect | Development | Production |
|--------|------------|------------|
| Branch | `dev/*` or `main` | `prod` |
| Bot Mode | Polling | Webhooks |
| Database | SQLite | PostgreSQL |
| API URL | http://localhost:8000 | https://xrp-bot-api.onrender.com |
| Debug Mode | True | False |
| Logging | Verbose | Info/Error only |
| Auto-deploy | No | Yes (on push to prod) |
| Environment | Local machine | Render containers |
| Process | 2 (API + Bot) | 1 (Combined) |


## Best Practices

### Code Quality
- Run pre-commit hooks before committing
- Write tests for new features
- Keep functions small and focused
- Add type hints (Python 3.10+ style)
- Document complex logic

### Security
- Never commit `.env` files
- Use environment variables for secrets
- Keep `ENCRYPTION_KEY` secure and backed up
- Rotate API keys periodically
- Use HTTPS in production

### Git Workflow
- Commit often with clear messages
- Pull before pushing
- Review PRs thoroughly
- Test on `main` before merging to `prod`
- Tag releases for version tracking

### Database
- Always run migrations, don't modify schema directly
- Test migrations locally first
- Backup production database regularly
- Use transactions for critical operations

## Quick Reference

### Essential Commands

```bash
# Development
python -m backend.main        # Start API
python -m bot.main            # Start bot
pytest                        # Run tests
pre-commit run --all-files    # Check code quality

# Git
git checkout -b dev/name      # New feature branch
git push origin dev/name      # Push to remote
git checkout prod && git merge main && git push  # Deploy

# Database
alembic upgrade head          # Run migrations
alembic revision --autogenerate -m "Description"  # Create migration

# Debugging
curl http://localhost:8000/health     # Check API
curl http://localhost:8000/docs       # API documentation
```

