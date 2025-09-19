
# Technical Specification Document

**Project:** FSE – XRP Telegram Bot\
**Group:** 3

The XRP Telegram Bot is a Python-based application designed to facilitate XRP Ledger transactions in a secure and user-friendly environment, through interaction with a Telegram Bot. The application is built with FastAPI, for API handling, telegrams python library that provides a Python interface to the Telegram Bot API, and is deployed on Render. The system integrates directly with the XRP Ledger TestNet, and provides users with a production-ready experience.

The interactive bot interface enables users to perform actions through clickable buttons rather than typing /commands, allowing them to easily navigate and execute essential functions. At its core, the bot allows users to create secure XRP wallets, send XRP to other addresses, check account balances, and view detailed transaction history, while also providing real-time price information and ensuring security through encrypted key storage, input validation, and rate limiting.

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