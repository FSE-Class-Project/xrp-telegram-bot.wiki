
# Technical Specification Document
**Project:** FSE – XRP Telegram Bot\
**Group:** 3
#
The XRP Telegram Bot is a Python-based application that enables users to perform XRP Ledger transactions in a secure and user-friendly environment via a Telegram bot interface. The application is built with FastAPI for backend API handling and the `python-telegram-bot` library for seamless interaction with the Telegram Bot API, and is deployed on Render. It integrates directly with the XRP Ledger TestNet, providing users with a production-ready experience.

The interactive bot interface enables users to perform actions through clickable buttons rather than typing `/commands`, allowing them to easily navigate and execute essential functions. At its core, the bot allows users to create secure XRP wallets, send XRP to other addresses, check account balances, and view detailed transaction history, while also providing real-time price information and ensuring security through encrypted key storage, input validation, and rate limiting.

The backend architecture incorporates FastAPI for RESTful APIs, PostgreSQL for persistent storage, optional Redis caching for performance, and structured conversation handlers to manage multi-step flows. This architecture ensures reliability, scalability, and secure management of sensitive data, making the bot suitable for educational purposes and safe experimentation with XRP Ledger transactions.

## 1. Functional Requirements
1. You’re right — let’s make this complete and wiki-ready. Below is a polished **GitHub Wiki** page for your **Core Commands** with async signatures, example outputs (direct & interactive), common errors, and short implementation notes. I’ve also cited the official docs where relevant to your async stack.

---

# 🔧 Core Commands — XRP Wallet TestNet Bot

> All command handlers are **async** to keep the bot responsive while waiting on XRPL, databases, and external APIs. FastAPI & python-telegram-bot both support `async/await` out of the box, and xrpl-py provides async clients for JSON-RPC & WebSocket. ([[FastAPI](https://fastapi.tiangolo.com/async/?utm_source=chatgpt.com)][1])

---

## `/start` — User Registration & Wallet Creation

**Async handler**

```python
async def start_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    ...
```

**What it does**

* Registers the Telegram user (if first time)
* Creates an **XRP TestNet** wallet
* Funds it via a TestNet **faucet** (testing only)
* Sends welcome message with address and initial balance
  *(XRPL faucets are for testing and may reset; they don’t use real funds.)* ([[XRP Ledger](https://xrpl.org/resources/dev-tools/xrp-faucets?utm_source=chatgpt.com)][2])

**User experience (example)**

> 🎉 **Welcome to the XRP Wallet TestNet Bot!**
> I’m setting up your wallet, please wait a moment… ⏳
>
> ✅ **Wallet Created Successfully!**
> 📬 **Your XRP Address:** `rN7n7otQDd6FczFgLdSqDtD2XZzWjfrn96`
> 💰 **Initial Balance:** `1000.000000 XRP`
> 🔎 Type `/help` to see what I can do next.

**Common errors**

* Faucet unavailable → “TestNet faucet is busy; please retry in a minute.” ([[XRP Ledger](https://xrpl.org/resources/dev-tools/xrp-faucets?utm_source=chatgpt.com)][2])
* Registration 401 → Check `BOT_API_KEY` in backend & bot environments match.

---

## `/help` — Command Reference

**Async handler**

```python
async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    ...
```

**What it does**

* Lists all commands with short usage
* Links to price/history/profile/settings
* Mentions TestNet-only caveat

**User experience (example)**

> **Commands**
> `/start` — Register & create wallet • `/balance` — Show balance
> `/send` — Send XRP • `/price` — Live price • `/history` — Recent tx
> `/profile` — Your wallet & prefs • `/settings` — Notifications & currency
> `/cancel` — Cancel current flow • `/help` — This help
>
> *This bot runs on **XRPL TestNet** (no real funds).* ([[XRP Ledger](https://xrpl.org/resources/dev-tools/xrp-faucets?utm_source=chatgpt.com)][2])

---

## `/balance` — Balance Checking

**Async handler**

```python
async def balance_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    ...
```

**What it does**

* Fetches live XRP balance from XRPL (JSON-RPC)
* Shows XRP amount + optional fiat equivalent

**User experience (example)**

> 💰 **Your XRP Balance**
> 📬 Address: `rN7n7otQDd6FczFgLdSqDtD2XZzWjfrn96`
> 💎 Balance: `1000.000000 XRP`
> 💵 USD ≈ `$500.00` • ZAR ≈ `R9,500.00` *(indicative)*

**Notes**

* Use [xrpl-py](https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com) **async** client for account info. ([xrpl-py][3])

---

## `/send` — Send XRP

Supports **direct** and **interactive** flows.

**Async handlers**

```python
# direct: /send 10 r...
async def send_direct_command(update: Update, context: ContextTypes.DEFAULT_TYPE): ...

# interactive: multi-step conversation
async def send_command(update: Update, context: ContextTypes.DEFAULT_TYPE): ...
```

### A) Direct command

**User input**

```
/send 10 rN7n7otQDd6FczFgLdSqDtD2XZzWjfrn96
```

**Bot**

> 🧾 **Review Transaction**
> Amount: `10.000000 XRP`
> To: `rN7n7otQDd6FczFgLdSqDtD2XZzWjfrn96`
> Network fee (est.): `~0.00001 XRP`
> **Confirm?** `YES` / `NO`

On **YES**:

> ⏳ Submitting to XRPL…
> ✅ **Success!** Hash: `ABCD…1234`
> 🔗 Explorer: *(link)*

*(Prepare → sign → `submit_and_wait` via [xrpl-py](https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com) async; confirmation is I/O wait, so keep it async.)* ([xrpl-py][3])

### B) Interactive flow

**Conversation**

```
/send
> Enter amount: 10
> Enter address: rN7n7otQDd6FczFgLdSqDtD2XZzWjfrn96
> Confirm: YES (or NO to cancel)
```

**Common errors**

* Invalid address → “That XRPL address is invalid. Please re-enter.”
* Insufficient balance → “Not enough XRP after fees.”
* Network delay → “XRPL is responding slowly; I’ll update you when confirmed.”

---

## `/cancel` — Cancel Current Flow

**Async handler**

```python
async def cancel_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    ...
```

**What it does**

* Aborts any multi-step conversation
* Clears transient state

**User experience (example)**

> ❌ Current operation cancelled. Type `/send` to start again.

---

## `/price` — Live Price (USD/ZAR) + Conversion

**Async handler**

```python
async def price_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    ...
```

**What it does**

* Fetches live XRP price (e.g., CoinGecko)
* Converts XRP↔fiat; shows “stale” if cache aged

**User experience (example)**

> 📊 **XRP Price**
> USD: `$0.50` • ZAR: `R9.50`
> 24h: **+2.5%** • Updated: *2m ago*
>
> `10 XRP` ≈ `$5.00` • `R95.00`

---

## `/history` — Recent Transactions

**Async handler**

```python
async def history_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    ...
```

**What it does**

* Lists inbound & outbound tx with status
* Includes hash + explorer link

**User experience (example)**

> 📜 **Recent Transactions**
>
> 1. ✅ `10.000000 XRP` → `rN7…n96` • `2025-09-14` • Hash: `ABCD…1234`
> 2. ❌ `5.000000 XRP` → `rBv…tXN` • `2025-09-13` • Hash: `DEAD…BEEF`

---

## `/profile` — Your Profile

**Async handler**

```python
async def profile_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    ...
```

**What it does**

* Shows wallet address, created-at
* Lists settings (currency, notifications)

**User experience (example)**

> 👤 **Your Profile**
> Address: `rN7n7otQDd6FczFgLdSqDtD2XZzWjfrn96`
> Created: `2025-09-15` • Network: `TestNet`
> Currency: `USD` • Notifications: `ON`

---

## `/settings` — Preferences

**Async handler**

```python
async def settings_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    ...
```

**What it does**

* Toggle notifications
* Select display currency (USD/ZAR)
* Privacy options

**User experience (example)**

> ⚙️ **Settings**
> Notifications: `ON` / `OFF`
> Currency: `USD` • `ZAR`
> 🔒 Privacy: Hide address in group replies

---

## Inline UX (Keyboards)

Use **Inline** and **Reply** keyboards for confirmations and menus (supported natively by Telegram Bot API). ([[Telegram Core](https://core.telegram.org/bots/api?utm_source=chatgpt.com)][4])

**Examples**

* Confirm /send (`YES` / `NO`)
* Settings toggles
* History paging (Next / Prev)

---

## Async Notes (Why it matters here)

* **Bot handlers & API** are I/O-bound (XRPL RPC, price APIs, DB). Declaring handlers as `async def` keeps the event loop free while awaiting responses — better throughput & latency. ([[FastAPI](https://fastapi.tiangolo.com/async/?utm_source=chatgpt.com)][1])
* **xrpl-py** offers `AsyncJsonRpcClient` & `AsyncWebsocketClient` so you can await account info, submit tx, and subscribe to real-time ledger streams without blocking. ([[xrpl-py](https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com)][3])
* **python-telegram-bot v20+** is fully async and integrates cleanly with webhook/polling models. ([[Python Telegram Bot](https://docs.python-telegram-bot.org/?utm_source=chatgpt.com)][5])

---

## Troubleshooting (quick)

* **401 on `/start` registration** → Ensure `BOT_API_KEY` value is **identical** in both bot and backend environments (and that the backend actually reads `.env`).
* **Faucet fails** → Faucets are for testing and can throttle/reset; try again or use an alternate TestNet faucet. ([[XRP Ledger](https://xrpl.org/resources/dev-tools/xrp-faucets?utm_source=chatgpt.com)][2])
* **Slow confirmations** → XRPL typically confirms in a few seconds; keep handlers async and notify after `submit_and_wait` resolves. ([[xrpl-py](https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com)][3])

---

## Minimal Async Skeletons

**PTB v20+ handler**

```python
from telegram import Update
from telegram.ext import ContextTypes

async def start_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Welcome! Creating your TestNet wallet…")
```

*(PTB v20+ uses an async interface.)* ([[Python Telegram Bot](https://docs.python-telegram-bot.org/?utm_source=chatgpt.com)][5])

**FastAPI route**

```python
from fastapi import FastAPI
app = FastAPI()

@app.get("/health")
async def health():
    return {"ok": True}
```

*(FastAPI supports `async def` path functions for non-blocking I/O.)* ([[FastAPI](https://fastapi.tiangolo.com/tutorial/first-steps/?utm_source=chatgpt.com)][6])

**xrpl-py async client**

```python
from xrpl.asyncio.clients import AsyncJsonRpcClient
from xrpl.models.requests import AccountInfo

client = AsyncJsonRpcClient("https://s.altnet.rippletest.net:51234")

async def get_balance(address: str):
    req = AccountInfo(account=address, ledger_index="validated")
    resp = await client.request(req)
    return resp.result
```

([[xrpl-py](https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com)][3])

---

### References

* FastAPI — Async: `async/await` & concurrency. ([[FastAPI](https://fastapi.tiangolo.com/async/?utm_source=chatgpt.com)][1])
* python-telegram-bot docs (v20+ async). ([[Python Telegram Bot](https://docs.python-telegram-bot.org/?utm_source=chatgpt.com)][5])
* xrpl-py — Async clients for XRPL. ([[xrpl-py](https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com)][3])
* Telegram Bot API (commands, keyboards). ([[Telegram Core](https://core.telegram.org/bots/api?utm_source=chatgpt.com)][4])
* XRPL TestNet faucets (testing only). ([[XRP Ledger](https://xrpl.org/resources/dev-tools/xrp-faucets?utm_source=chatgpt.com)][2])

---



[1]: https://fastapi.tiangolo.com/async/?utm_source=chatgpt.com "Concurrency and async / await"
[2]: https://xrpl.org/resources/dev-tools/xrp-faucets?utm_source=chatgpt.com "XRP Faucets"
[3]: https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com "Async Network Clients — xrpl-py documentation"
[4]: https://core.telegram.org/bots/api?utm_source=chatgpt.com "Telegram Bot API"
[5]: https://docs.python-telegram-bot.org/?utm_source=chatgpt.com "python-telegram-bot v22.4"
[6]: https://fastapi.tiangolo.com/tutorial/first-steps/?utm_source=chatgpt.com "First Steps".

3.  **Data management**

    The system shall securely store and manage all relevant user
    information in a database. This includes:

    -   User registration and profile information.

    <!-- -->

    -    Wallet details, including account identifiers and encrypted
        secret keys.

    <!-- -->

    -    Transaction history and activity logs for auditing and user
        reference.

4.  **Additional functional requirements beyond brief scope:**

    -   `Price information`: current XRP and BTC prices, 24-hour change,
        market cap, and trading volume.

    <!-- -->

    -    `Beneficiary creation and management`: users can add multiple
        beneficiaries to send XRP easily.

    <!-- -->

    -    `Profile management`: viewing balances, addresses, and
        transaction history.

    <!-- -->

    -    `Help feature`: simple FAQ to guide users through bot
        functionality.

## 2. Implementation


## 3. Technology Justification

### Why We Chose These Technologies for **XRP Wallet TestNet Bot**

---

### Core Decisions & Justifications

| Layer                           | Choice                                                                      | Reasoning                                                                                                                                                                                                                                                               |
| ------------------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Programming Language**        | Python 3.10+ (3.10, 3.11, 3.12 compatible)                                  | Familiar ecosystem, great library coverage (XRPL, async HTTP, crypto). Async/await allows concurrent I/O (webhooks, external API calls) efficiently.                                                                                                                    |
| **Telegram Bot Framework**      | `python-telegram-bot 20.3` + Official Telegram Bot API                      | Well-maintained, provides high-level abstractions (inline keyboards, reply keyboards), supports webhook mode and polling, simplifying development.                                                                                                                      |
| **Web/API Framework**           | FastAPI 0.109.0 + Uvicorn + Pydantic + Pydantic Settings                    | *Fast performance, native async support, automatic request validation, schema generation, OpenAPI docs*. According to benchmarks, FastAPI can handle significantly more concurrent requests than traditional sync frameworks (e.g. Flask) under load. ([[Codecademy](https://www.codecademy.com/article/fastapi-vs-flask-key-differences-performance-and-use-cases?utm_source=chatgpt.com)][1]) |
| **Database & ORM**              | SQLAlchemy 2.x + Alembic + PostgreSQL (SQLite for dev)                      | Relational model ensures consistency and relational queries (transactions, users, history). Alembic supports migrations; PostgreSQL offers production stability; SQLite is easy for dev/test.                                                                           |
| **Blockchain Layer**            | XRP Ledger (XRPL) + `xrpl-py` + TestNet + Faucet API                        | XRPL offers fast (≈3-5 second) settlement, very low fees, mature tooling, built-in features (DEX, token support), efficient consensus mechanism. TestNet allows safe experimentation. ([[XRP Ledger](https://xrpl.org/?utm_source=chatgpt.com)][2])                                                                 |
| **Security & Encryption**       | `cryptography`, Fernet, PBKDF2HMAC, API Key / JWT authentication            | Ensures private keys or seeds are encrypted at rest; secures API endpoints; limits risk of leaks, especially as it's educational but still must follow best practices.                                                                                                  |
| **HTTP & Networking**           | `httpx` (async) + `requests` (sync) + WebSockets                            | For making external calls (price data, XRPL JSON RPC / WebSocket feeds). WebSockets allow reactive updates (ledger events) where needed.                                                                                                                                |
| **External APIs/Services**      | CoinGecko (price), XRPL JSON-RPC / WebSocket, TestNet Faucet                | Rather than building price‐oracles or test funding from scratch, these give reliable services, saving dev time, improving reliability.                                                                                                                                  |
| **Performance & Caching**       | Redis + SlowAPI (rate limiting)                                             | Caching-price or balance queries reduces redundant latency. Rate limiting helps prevent abuse / overload.                                                                                                                                                               |
| **Monitoring & Error Tracking** | Sentry SDK + Structured Logging (JSON logger)                               | For production-readiness: catching errors early, monitoring performance, diagnosing failures.                                                                                                                                                                           |
| **Testing Tools**               | pytest (async support), coverage, faker, pandas (for test data)             | Ensures correctness; asynchronous flows tested; synthetic/test data generation simplifies edge case coverage.                                                                                                                                                           |
| **Dev Tools**                   | Black, Flake8, MyPy, Ruff, python-dotenv                                    | Consistency (style & formatting), static typing helps catch bugs early; dotenv for managing environment variables safely.                                                                                                                                               |
| **Deployment & Infra**          | Render + Docker + Webhooks                                                  | Managed cloud host (less infrastructure overhead), containerization for reproducibility; webhooks needed for Telegram integration.                                                                                                                                      |
| **User Interface (Telegram)**   | Inline & Reply Keyboards, Markdown/HTML formatting                          | Better UX: interactive flows are more intuitive than bare text commands; formatting enhances clarity.                                                                                                                                                                   |
| **Architecture Patterns**       | Service layer, event-driven flows, dependency injection, repository pattern | Clean code separation, testability, maintainability, scalability. Helps manage complexity as features grow.                                                                                                                                                             |
| **Project Practices**           | Git version control, MIT License, semantic versioning, CI/CD                | Opens project for collaboration; versioning helps releases; CI/CD ensures consistent builds & catches breaks early.                                                                                                                                                     |

---

### Supporting Evidence & Benchmarks

* **XRPL Advantages**: Low fees, high transaction throughput (settlements in \~3-5 seconds), mature tools, built-in token & DEX support. ([[XRP Ledger](https://xrpl.org/?utm_source=chatgpt.com)][2])
* **FastAPI vs Flask Performance**:

  * FastAPI shows much better concurrency in scenarios with many simultaneous requests. It uses Python’s async/await model, which helps when doing I/O-bound work (e.g., making external HTTP calls, awaiting ledger responses). ([[Codecademy](https://www.codecademy.com/article/fastapi-vs-flask-key-differences-performance-and-use-cases?utm_source=chatgpt.com)][1])
  * Flask works well for lighter loads but tends to lag when scaling requests under high load without async support. ([[Codecademy](https://www.codecademy.com/article/fastapi-vs-flask-key-differences-performance-and-use-cases?


### Trade-offs & Alternatives

* **Flask or Django** would offer more familiarity for some, but at the cost of async performance, built-in validation, and auto-docs.
* **Other blockchains** (Ethereum, Solana, etc.) offer richer smart contract ecosystems but come with higher fees, slower finality, more complexity for just simple send/receive operations.
* **Simpler stack (no external APIs / no monitoring tools)** would reduce dev overhead but increase risk of silent failures, lower observability.

This technology stack was selected to balance:

* Developer productivity
* Performance & scalability
* Security & correctness
* Educational value (TestNet, safe experimentation)

Using this stack ensures that **XRP Wallet TestNet Bot** can deliver its core functions wallet creation, transactions, history, notifications with reliability, speed, and a clean maintainable codebase, while leaving room to grow more features later.


<html><head></head><body><p>Here’s a Markdown-wiki section for GitHub focused on <strong>Async Structure</strong> with examples and references to docs:</p>
<hr>
<h2> Async Structure &amp; Examples for XRP Wallet TestNet Bot</h2>
<hr>
<h3>What Is Async in FastAPI &amp; XRPL-PY</h3>
<ul>
<li>
<p>FastAPI uses the <strong>ASGI/Starlette</strong> stack which supports <code inline="">async</code>/<code inline="">await</code> for non-blocking I/O operations. You write <code inline="">async def</code> handlers so that slow tasks (external APIs, DB, network) don’t block the event loop. (<a href="https://fastapi.tiangolo.com/async/?utm_source=chatgpt.com" title="Concurrency and async / await">FastAPI</a>)</p>
</li>
<li>
<p><code inline="">xrpl-py</code> provides async network clients in <code inline="">xrpl.asyncio.clients</code> (e.g. <code inline="">AsyncJsonRpcClient</code>, <code inline="">AsyncWebsocketClient</code>) for interacting with XRPL via JSON-RPC or WebSocket asynchronously. (<a href="https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com" title="Async Network Clients — xrpl-py documentation">xrpl-py Documentation</a>)</p>
</li>
</ul>
<hr>
<h3>Code Examples (Async Flows)</h3>
<p>Here are concrete examples to show how async is used in your bot:</p>
<pre><code class="language-python"># Example A: /send endpoint calling XRPL asynchronously
from fastapi import APIRouter
from xrpl.asyncio.clients import AsyncJsonRpcClient
from xrpl.asyncio.transaction import submit_and_wait
from xrpl.models.transactions import Payment

router = APIRouter()

@router.post("/send")
async def send_xrp(
    sender_address: str,
    secret: str,
    destination: str,
    amount: str
):
    client = AsyncJsonRpcClient("https://s.altnet.rippletest.net:51234")
    payment = Payment(
        account=sender_address,
        destination=destination,
        amount=amount
    )
    response = await submit_and_wait(payment, client)
    return {"status": "submitted", "tx_hash": response.result["hash"]}
</code></pre>
<pre><code class="language-python"># Example B: Fetching price data concurrently
import httpx
from fastapi import FastAPI

app = FastAPI()

async def get_price_from_coingecko():
    async with httpx.AsyncClient() as client:
        resp = await client.get("https://api.coingecko.com/api/v3/simple/price?ids=ripple&amp;vs_currencies=zar,usd")
        return resp.json()

@app.get("/price")
async def price():
    price_data = await get_price_from_coingecko()
    return {"price": price_data}
</code></pre>
<pre><code class="language-python"># Example C: Subscribing to XRP Ledger events via WebSocket
import asyncio
from xrpl.asyncio.clients import AsyncWebsocketClient
from xrpl.models.requests import Subscribe, StreamParameter

async def monitor_tx(address: str):
    ws_url = "wss://s.altnet.rippletest.net:51233"
    async with AsyncWebsocketClient(ws_url) as client:
        sub = Subscribe(streams=[StreamParameter.transactions])
        await client.request(sub)
        async for message in client:
            tx = message.get("transaction", {})
            if tx.get("Destination") == address or tx.get("Account") == address:
                # handle inbound or outbound
                print("Detected transaction:", tx)

# This could run as a background task
asyncio.create_task(monitor_tx("rYourWalletAddress"))
</code></pre>
<hr>
<h3>Why These Async Patterns Matter</h3>

Use Case | Benefit
-- | --
Handling many /start, /send, /balance commands at once | Async ensures that external calls (DB, XRPL, APIs) don’t block the whole bot. Many users can work simultaneously.
External API / ledger calls | Waiting for XRPL JSON-RPC or WebSocket, price API, etc., happens without freezing UI; faster responses.
Real-time flows (notifications, confirmations) | Using WebSocket subscription or polling without blocking other requests; enables more reactive experience.
Background / monitoring tasks | You can run tasks in background (listeners, watchers) without degrading main command handler responsiveness.


<hr>
<h3>References &amp; Benchmarks</h3>
<ul>
<li>
<p>FastAPI docs: explanation of asynchronous code, I/O-bound operations, performance benefits. (<a href="https://fastapi.tiangolo.com/async/?utm_source=chatgpt.com" title="Concurrency and async / await">FastAPI</a>)</p>
</li>
<li>
<p>XRPL-PY docs: <code inline="">xrpl.asyncio.clients.AsyncJsonRpcClient</code> and <code inline="">AsyncWebsocketClient</code> for JSON-RPC / WebSocket connectivity. (<a href="https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com" title="Async Network Clients — xrpl-py documentation">xrpl-py Documentation</a>)</p>
</li>
<li>
<p>“FastAPI Performance Showdown: Sync vs Async” — async version showed ~37% higher request throughput than sync under high load. (<a href="https://thedkpatel.medium.com/fastapi-performance-showdown-sync-vs-async-which-is-better-77188d5b1e3a?utm_source=chatgpt.com" title="FastAPI Performance Showdown: Sync vs Async - Dhruv Patel">Medium</a>)</p>
</li>
</ul>
<hr>
<h3>Best Practices in Your Codebase</h3>
<ul>
<li>
<p>Use <code inline="">async def</code> in route handlers, especially when doing I/O (DB, network, external APIs).</p>
</li>
<li>
<p>Always use async-compatible clients (httpx.AsyncClient, xrpl.asyncio).</p>
</li>
<li>
<p>Offload CPU-intensive or blocking operations (if any) to separate threads or background tasks.</p>
</li>
<li>
<p>Use WebSocket or background tasks for continuous event subscription (transaction confirmations, address monitoring).</p>
</li>
<li>
<p>Maintain clear error handling &amp; timeouts for each awaited external call to avoid hung tasks.</p>
</li>
</ul>
<hr>
<p>If you like, I can wrap this as a wiki page ready to publish (with TOC), or convert to LaTeX.</p></body></html>Here’s a Markdown-wiki section for GitHub focused on **Async Structure** with examples and references to docs:

---

### Async Structure & Examples for XRP Wallet TestNet Bot

---

#### What Is Async in FastAPI & XRPL-PY

* FastAPI uses the **ASGI/Starlette** stack which supports `async`/`await` for non-blocking I/O operations. You write `async def` handlers so that slow tasks (external APIs, DB, network) don’t block the event loop. ([[FastAPI](https://fastapi.tiangolo.com/async/?utm_source=chatgpt.com)][1])
* `xrpl-py` provides async network clients in `xrpl.asyncio.clients` (e.g. `AsyncJsonRpcClient`, `AsyncWebsocketClient`) for interacting with XRPL via JSON-RPC or WebSocket asynchronously. ([[xrpl-py Documentation](https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com)][2])

---

#### Code Examples (Async Flows)

Here are concrete examples to show how async is used in your bot:

```python
# Example A: /send endpoint calling XRPL asynchronously
from fastapi import APIRouter
from xrpl.asyncio.clients import AsyncJsonRpcClient
from xrpl.asyncio.transaction import submit_and_wait
from xrpl.models.transactions import Payment

router = APIRouter()

@router.post("/send")
async def send_xrp(
    sender_address: str,
    secret: str,
    destination: str,
    amount: str
):
    client = AsyncJsonRpcClient("https://s.altnet.rippletest.net:51234")
    payment = Payment(
        account=sender_address,
        destination=destination,
        amount=amount
    )
    response = await submit_and_wait(payment, client)
    return {"status": "submitted", "tx_hash": response.result["hash"]}
```

```python
# Example B: Fetching price data concurrently
import httpx
from fastapi import FastAPI

app = FastAPI()

async def get_price_from_coingecko():
    async with httpx.AsyncClient() as client:
        resp = await client.get("https://api.coingecko.com/api/v3/simple/price?ids=ripple&vs_currencies=zar,usd")
        return resp.json()

@app.get("/price")
async def price():
    price_data = await get_price_from_coingecko()
    return {"price": price_data}
```

```python
# Example C: Subscribing to XRP Ledger events via WebSocket
import asyncio
from xrpl.asyncio.clients import AsyncWebsocketClient
from xrpl.models.requests import Subscribe, StreamParameter

async def monitor_tx(address: str):
    ws_url = "wss://s.altnet.rippletest.net:51233"
    async with AsyncWebsocketClient(ws_url) as client:
        sub = Subscribe(streams=[StreamParameter.transactions])
        await client.request(sub)
        async for message in client:
            tx = message.get("transaction", {})
            if tx.get("Destination") == address or tx.get("Account") == address:
                # handle inbound or outbound
                print("Detected transaction:", tx)

# This could run as a background task
asyncio.create_task(monitor_tx("rYourWalletAddress"))
```

---

#### Why These Async Patterns Matter

| Use Case                                                     | Benefit                                                                                                           |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| Handling many `/start`, `/send`, `/balance` commands at once | Async ensures that external calls (DB, XRPL, APIs) don’t block the whole bot. Many users can work simultaneously. |
| External API / ledger calls                                  | Waiting for XRPL JSON-RPC or WebSocket, price API, etc., happens without freezing UI; faster responses.           |
| Real-time flows (notifications, confirmations)               | Using WebSocket subscription or polling without blocking other requests; enables more reactive experience.        |
| Background / monitoring tasks                                | You can run tasks in background (listeners, watchers) without degrading main command handler responsiveness.      |

---

#### References & Benchmarks

* [FastAPI](https://fastapi.tiangolo.com/async/?utm_source=chatgpt.com) docs: explanation of asynchronous code, I/O-bound operations, performance benefits. ([FastAPI][1])
* XRPL-PY docs: `xrpl.asyncio.clients.AsyncJsonRpcClient` and `AsyncWebsocketClient` for JSON-RPC / WebSocket connectivity. ([[xrpl-py Documentation](https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com)][2])
* “FastAPI Performance Showdown: Sync vs Async” — async version showed \~37% higher request throughput than sync under high load. ([[Medium](https://thedkpatel.medium.com/fastapi-performance-showdown-sync-vs-async-which-is-better-77188d5b1e3a?utm_source=chatgpt.com)][3])

---

### Best Practices in Your Codebase

* Use `async def` in route handlers, especially when doing I/O (DB, network, external APIs).
* Always use async-compatible clients (httpx.AsyncClient, xrpl.asyncio).
* Offload CPU-intensive or blocking operations (if any) to separate threads or background tasks.
* Use WebSocket or background tasks for continuous event subscription (transaction confirmations, address monitoring).
* Maintain clear error handling & timeouts for each awaited external call to avoid hung tasks.

---

## 4. Architecture Diagram

Local Development Architecture:

```mermaid
graph TB
    A[Telegram User] --> B[Telegram Servers]
    B <--> C[Bot Polling]
    C <--> D[Bot Handlers]
    D <--> E[Backend API :8000]
    E <--> F[SQLite DB]
    E <--> G[XRP TestNet]
```
Production Architecture:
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

## 5. Sequence Diagrams

This a high level sequence diagram that illustrates the interaction flow between the user, Telegram bot, backend services, database, wallet service, and the XRP Ledger for the main operations of the XRP Telegram Bot.

```mermaid
sequenceDiagram
    participant User as User (Telegram App)
    participant Bot as XRP Telegram Bot
    participant API as FastAPI Server
    participant DB as Database
    participant Wallet as Wallet Service (xrpl-py)
    participant XRPL as XRPL Network

    User->>Bot: /start
    Bot->>API: Send command
    API->>DB: Check user
    DB-->>API: Return user record
    API-->>Bot: Welcome message
    Bot-->>User: Show message

    User->>Bot: /create_wallet
    Bot->>API: Request wallet creation
    API->>Wallet: Generate XRPL account
    Wallet-->>API: Return account info
    API->>DB: Save encrypted account info
    DB-->>API: Confirmation
    API-->>Bot: Wallet created message
    Bot-->>User: Show message

    User->>Bot: /balance
    Bot->>API: Request balances
    API->>Wallet: Query balances
    Wallet-->>API: Return balances
    API-->>Bot: Send balances
    Bot-->>User: Show balances

    User->>Bot: /send
    Bot->>API: Send XRP transaction
    API->>Wallet: Sign & submit
    Wallet->>XRPL: Broadcast transaction
    XRPL-->>Wallet: Transaction result
    Wallet-->>API: Return result
    API-->>Bot: Transaction status
    Bot-->>User: Show transaction status
```

## 6. How it works


## 7. UI Mockups    
![alt](url)