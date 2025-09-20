
# Technical Specification Document
**Project:** FSE – XRP Telegram Bot\
**Group:** 3
#
The XRP Telegram Bot is a Python-based application that enables users to perform XRP Ledger transactions in a secure and user-friendly environment via a Telegram bot interface. The application is built with FastAPI for backend API handling and the `python-telegram-bot` library for seamless interaction with the Telegram Bot API, and is deployed on Render. It integrates directly with the XRP Ledger TestNet, providing users with a production-ready experience.

The interactive bot interface enables users to perform actions through clickable buttons rather than typing `/commands`, allowing them to easily navigate and execute essential functions. At its core, the bot allows users to create secure XRP wallets, send XRP to other addresses, check account balances, and view detailed transaction history, while also providing real-time price information and ensuring security through encrypted key storage, input validation, and rate limiting.

The backend architecture incorporates FastAPI for RESTful APIs, PostgreSQL for persistent storage, optional Redis caching for performance, and structured conversation handlers to manage multi-step flows. This architecture ensures reliability, scalability, and secure management of sensitive data, making the bot suitable for educational purposes and safe experimentation with XRP Ledger transactions.

## 1. Functional Requirements
1.  **User interaction**

    The user must be able to interact with a Telegram bot through the
    Telegram messaging platform, and perform a actions using simple
    commands and prompts.

    The bot supports commands:

    -   `/balance`- Check your XRP balance

    -   `/send`- Send XRP to another address

    -   `/price`- View current XRP price

    -   `/history`- View transaction history

    -   `/profile`- View your profile

    -   `/settings`- Manage preferences

    -   `/help`- Show this message

    Additionally there is an interactive, clickable menu, that allows
    users to navigate through the different command prompts more
    efficiently.

2.  **Wallet management and XRPL interaction**

    The system should abstract any interaction with the XRPL testnet
    through the bot commands, this includes:

    -   Generate XRPL accounts securely on sign-up.

    <!-- -->

    -    Encrypt and store XRPL secret keys in the database.

    <!-- -->

    -    Allocate initial XRP to new user accounts.

    <!-- -->

    -    Allow sending of XRP between users via the bot.

    <!-- -->

    -    Query balances from the XRPL TestNet.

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

---

### Conclusion

This technology stack was selected to balance:

* Developer productivity
* Performance & scalability
* Security & correctness
* Educational value (TestNet, safe experimentation)

Using this stack ensures that **XRP Wallet TestNet Bot** can deliver its core functions—wallet creation, transactions, history, notifications—with reliability, speed, and a clean maintainable codebase, while leaving room to grow more features later.

<html><head></head><body><p>Here’s a <strong>GitHub Wiki-style</strong> section with <strong>async examples</strong> and references, ready to paste. It highlights how async is used, along with concrete snippets.</p>
<hr>
<h2>⚡ Async Structure &amp; Examples</h2>
<hr>
<h3>What Is Async in FastAPI and XRPL-PY</h3>
<ul>
<li>
<p>FastAPI supports defining route handlers as <code inline="">async def</code>, letting you await I/O operations (HTTP, DB, external APIs) without blocking the event loop. (<a href="https://fastapi.tiangolo.com/async/?utm_source=chatgpt.com" title="Concurrency and async / await">FastAPI</a>)</p>
</li>
<li>
<p><code inline="">xrpl-py</code> has built-in async clients in <code inline="">xrpl.asyncio.clients</code> (e.g. <code inline="">AsyncJsonRpcClient</code>, <code inline="">AsyncWebsocketClient</code>) for interacting with XRPL via JSON-RPC or WebSockets in an async manner. (<a href="https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com" title="Async Network Clients — xrpl-py documentation">xrpl-py.readthedocs.io</a>)</p>
</li>
</ul>
<hr>
<h3>Code Examples (Adapted for XRP Wallet TestNet Bot)</h3>
<p>Here are concrete examples suited to your project, showing how async is used for key flows:</p>
<pre><code class="language-python"># Example 1: FastAPI route handler for sending XRP
from fastapi import APIRouter, HTTPException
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
    # Async client for XRPL RPC
    client = AsyncJsonRpcClient("https://s.altnet.rippletest.net:51234")
    # Prepare payment object
    payment = Payment(
        account=sender_address,
        destination=destination,
        amount=amount
    )
    # Submit transaction and wait for confirmation
    response = await submit_and_wait(payment, client)
    return {"status": "submitted", "tx_hash": response.result["hash"]}
</code></pre>
<pre><code class="language-python"># Example 2: Async external API + DB combo in `/price` endpoint
from fastapi import FastAPI
import httpx
import asyncio

app = FastAPI()

async def fetch_price():
    async with httpx.AsyncClient() as client:
        r = await client.get("https://api.coingecko.com/api/v3/simple/price?ids=ripple&amp;vs_currencies=zar,usd")
        return r.json()

@app.get("/price")
async def get_price():
    price_data = await fetch_price()
    # Assume caching layer or DB lookup could also happen, also async
    return {"price": price_data}
</code></pre>
<pre><code class="language-python"># Example 3: Monitoring incoming payments via WebSocket with xrpl-py
import asyncio
from xrpl.asyncio.clients import AsyncWebsocketClient
from xrpl.models.requests import Subscribe, StreamParameter

async def monitor_payments(address_to_watch: str):
    ws_url = "wss://s.altnet.rippletest.net:51233"
    async with AsyncWebsocketClient(ws_url) as client:
        # Subscribe to transactions affecting the address
        sub = Subscribe(streams=[StreamParameter.transactions])
        await client.request(sub)
        async for message in client:
            # process ledger messages; filter for relevant address
            if "transaction" in message:
                tx = message["transaction"]
                if tx.get("Destination") == address_to_watch:
                    print("Inbound payment:", tx)

# To run this in background (e.g. separate background worker)
asyncio.create_task(monitor_payments("rYourWalletAddressHere"))
</code></pre>
<hr>
<h3>Why Each Example Matters</h3>

Flow | Benefit from Async
-- | --
/send transaction | Waiting for XRPL confirmation (submit + wait) can take time; async ensures server can handle other requests meanwhile.
/price endpoint | Price API calls are external HTTP requests; being async avoids blocking other requests while waiting for the price API.
Real-time monitoring | Using WebSocket client async loop allows continuous ledger watching without blocking other parts of system.


<hr>
<h3>Best Practices (from FastAPI Docs and XRPL-PY)</h3>
<ul>
<li>
<p>Use <code inline="">async def</code> for endpoints that do I/O or depend on external services. (<a href="https://fastapi.tiangolo.com/async/?utm_source=chatgpt.com" title="Concurrency and async / await">FastAPI</a>)</p>
</li>
<li>
<p>Use XRPL-PY’s async clients (e.g. <code inline="">AsyncJsonRpcClient</code>, <code inline="">AsyncWebsocketClient</code>) for blockchain operations. (<a href="https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com" title="Async Network Clients — xrpl-py documentation">xrpl-py.readthedocs.io</a>)</p>
</li>
<li>
<p>For operations that are blocking (CPU-bound or non-async libraries), move them off the event loop (into thread pool or separate service).</p>
</li>
<li>
<p>Use background tasks or event loops for recurring / listening tasks (transaction confirmations, WebSocket subscriptions).</p>
</li>
</ul>
<hr>
<p>If you like, I can turn this section into LaTeX for your spec (so it matches the rest).</p></body></html>Here’s a **GitHub Wiki-style** section with **async examples** and references, ready to paste. It highlights how async is used, along with concrete snippets.

---

## ⚡ Async Structure & Examples

---

### What Is Async in FastAPI and XRPL-PY

* FastAPI supports defining route handlers as `async def`, letting you await I/O operations (HTTP, DB, external APIs) without blocking the event loop. ([[FastAPI](https://fastapi.tiangolo.com/async/?utm_source=chatgpt.com)][1])
* `xrpl-py` has built-in async clients in `xrpl.asyncio.clients` (e.g. `AsyncJsonRpcClient`, `AsyncWebsocketClient`) for interacting with XRPL via JSON-RPC or WebSockets in an async manner. ([[xrpl-py.readthedocs.io](https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com)][2])

---

### Code Examples (Adapted for XRP Wallet TestNet Bot)

Here are concrete examples suited to your project, showing how async is used for key flows:

```python
# Example 1: FastAPI route handler for sending XRP
from fastapi import APIRouter, HTTPException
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
    # Async client for XRPL RPC
    client = AsyncJsonRpcClient("https://s.altnet.rippletest.net:51234")
    # Prepare payment object
    payment = Payment(
        account=sender_address,
        destination=destination,
        amount=amount
    )
    # Submit transaction and wait for confirmation
    response = await submit_and_wait(payment, client)
    return {"status": "submitted", "tx_hash": response.result["hash"]}
```

```python
# Example 2: Async external API + DB combo in `/price` endpoint
from fastapi import FastAPI
import httpx
import asyncio

app = FastAPI()

async def fetch_price():
    async with httpx.AsyncClient() as client:
        r = await client.get("https://api.coingecko.com/api/v3/simple/price?ids=ripple&vs_currencies=zar,usd")
        return r.json()

@app.get("/price")
async def get_price():
    price_data = await fetch_price()
    # Assume caching layer or DB lookup could also happen, also async
    return {"price": price_data}
```

```python
# Example 3: Monitoring incoming payments via WebSocket with xrpl-py
import asyncio
from xrpl.asyncio.clients import AsyncWebsocketClient
from xrpl.models.requests import Subscribe, StreamParameter

async def monitor_payments(address_to_watch: str):
    ws_url = "wss://s.altnet.rippletest.net:51233"
    async with AsyncWebsocketClient(ws_url) as client:
        # Subscribe to transactions affecting the address
        sub = Subscribe(streams=[StreamParameter.transactions])
        await client.request(sub)
        async for message in client:
            # process ledger messages; filter for relevant address
            if "transaction" in message:
                tx = message["transaction"]
                if tx.get("Destination") == address_to_watch:
                    print("Inbound payment:", tx)

# To run this in background (e.g. separate background worker)
asyncio.create_task(monitor_payments("rYourWalletAddressHere"))
```

---

### Why Each Example Matters

| Flow                     | Benefit from Async                                                                                                      |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| **/send transaction**    | Waiting for XRPL confirmation (submit + wait) can take time; async ensures server can handle other requests meanwhile.  |
| **/price endpoint**      | Price API calls are external HTTP requests; being async avoids blocking other requests while waiting for the price API. |
| **Real-time monitoring** | Using WebSocket client async loop allows continuous ledger watching without blocking other parts of system.             |

---

### Best Practices (from [FastAPI](https://fastapi.tiangolo.com/async/?utm_source=chatgpt.com) Docs and XRPL-PY)

* Use `async def` for endpoints that do I/O or depend on external services. ([FastAPI][1])
* Use XRPL-PY’s async clients (e.g. `AsyncJsonRpcClient`, `AsyncWebsocketClient`) for blockchain operations. ([[xrpl-py.readthedocs.io](https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com)][2])
* For operations that are blocking (CPU-bound or non-async libraries), move them off the event loop (into thread pool or separate service).
* Use background tasks or event loops for recurring / listening tasks (transaction confirmations, WebSocket subscriptions).

---

If you like, I can turn this section into LaTeX for your spec (so it matches the rest).

[1]: https://fastapi.tiangolo.com/async/?utm_source=chatgpt.com "Concurrency and async / await"
[2]: https://xrpl-py.readthedocs.io/en/stable/source/xrpl.asyncio.clients.html?utm_source=chatgpt.com "Async Network Clients — xrpl-py documentation"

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