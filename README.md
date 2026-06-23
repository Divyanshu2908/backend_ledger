# Backend Ledger

A RESTful financial ledger API built with Node.js, Express, and MongoDB. It supports user authentication, multi-account management, and double-entry bookkeeping transactions with idempotency guarantees and email notifications.

---

## Features

- **JWT Authentication** — Register, login, and logout with token-based auth. Tokens are invalidated on logout via a blacklist.
- **Multi-account support** — Each user can create and manage multiple accounts (INR currency, ACTIVE/FROZEN/CLOSED status).
- **Double-entry ledger** — Every transfer creates a paired DEBIT and CREDIT ledger entry inside a MongoDB transaction, ensuring balance integrity.
- **Idempotency** — Transactions require a unique `idempotencyKey` to prevent duplicate processing.
- **System user** — A privileged system account can seed initial funds into user accounts.
- **Email notifications** — Registration and transaction confirmation emails via Gmail OAuth2 (Nodemailer).
- **Immutable ledger** — Ledger entries cannot be modified or deleted once created (enforced at the Mongoose middleware level).

---

## Tech Stack

| Layer      | Technology                       |
| ---------- | -------------------------------- |
| Runtime    | Node.js                          |
| Framework  | Express 5                        |
| Database   | MongoDB (Mongoose 9)             |
| Auth       | JWT (`jsonwebtoken`), `bcryptjs` |
| Email      | Nodemailer (Gmail OAuth2)        |
| Dev server | Nodemon                          |

---

## Project Structure

```
backend-ledger-main/
├── server.js                          # Entry point — loads env, connects DB, starts server
└── src/
    ├── app.js                         # Express app setup, routes
    ├── config/
    │   └── db.js                      # MongoDB connection
    ├── controllers/
    │   ├── auth.controller.js         # Register, login, logout
    │   ├── account.controller.js      # Create account, list accounts, get balance
    │   └── transaction.controller.js  # Transfer funds, seed initial funds
    ├── middleware/
    │   └── auth.middleware.js         # JWT auth guard, system-user guard
    ├── models/
    │   ├── user.model.js              # User schema (email, name, password, systemUser flag)
    │   ├── account.model.js           # Account schema + getBalance() aggregation
    │   ├── transaction.model.js       # Transaction schema (PENDING/COMPLETED/FAILED/REVERSED)
    │   ├── ledger.model.js            # Immutable ledger entry schema (DEBIT/CREDIT)
    │   └── blackList.model.js         # Revoked JWT token store
    ├── routes/
    │   ├── auth.routes.js
    │   ├── account.routes.js
    │   └── transaction.routes.js
    └── services/
        └── email.service.js           # Nodemailer transporter + email templates
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- A running MongoDB instance (local or Atlas)
- A Gmail account with OAuth2 credentials for email (optional — the app will log errors and continue if email fails)

### Installation

```bash
git clone <repo-url>
cd backend-ledger-main
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
MONGO_URI=mongodb://localhost:27017/backend-ledger

JWT_SECRET=your_jwt_secret_here

# Gmail OAuth2 (for email notifications)
EMAIL_USER=your@gmail.com
CLIENT_ID=your_google_client_id
CLIENT_SECRET=your_google_client_secret
REFRESH_TOKEN=your_google_refresh_token
```

### Running the Server

```bash
# Development (with hot reload)
npm run dev

# Production
npm start
```

The server starts on **port 3000**. Visit `http://localhost:3000` to confirm it's running.

---

## API Reference

### Auth — `/api/auth`

| Method | Endpoint             | Auth          | Description                  |
| ------ | -------------------- | ------------- | ---------------------------- |
| POST   | `/api/auth/register` | None          | Register a new user          |
| POST   | `/api/auth/login`    | None          | Login and receive a JWT      |
| POST   | `/api/auth/logout`   | Cookie/Bearer | Invalidate the current token |

**Register / Login request body:**

```json
{
	"name": "Jane Doe",
	"email": "jane@example.com",
	"password": "secret123"
}
```

The token is returned in the response body and also set as a cookie (`token`).

---

### Accounts — `/api/accounts`

All routes require authentication (cookie or `Authorization: Bearer <token>`).

| Method | Endpoint                           | Description                                 |
| ------ | ---------------------------------- | ------------------------------------------- |
| POST   | `/api/accounts/`                   | Create a new account for the logged-in user |
| GET    | `/api/accounts/`                   | List all accounts for the logged-in user    |
| GET    | `/api/accounts/balance/:accountId` | Get the current balance of an account       |

Account balance is derived in real time by aggregating all CREDIT and DEBIT ledger entries for that account.

---

### Transactions — `/api/transactions`

| Method | Endpoint                                 | Auth             | Description                         |
| ------ | ---------------------------------------- | ---------------- | ----------------------------------- |
| POST   | `/api/transactions/`                     | User             | Transfer funds between two accounts |
| POST   | `/api/transactions/system/initial-funds` | System user only | Seed initial funds into an account  |

**Transfer request body:**

```json
{
	"fromAccount": "<account_id>",
	"toAccount": "<account_id>",
	"amount": 500,
	"idempotencyKey": "<unique_string>"
}
```

**Initial funds request body:**

```json
{
	"toAccount": "<account_id>",
	"amount": 10000,
	"idempotencyKey": "<unique_string>"
}
```

---

## Transaction Flow

A fund transfer follows a 10-step atomic process:

1. Validate request fields
2. Check idempotency key — return early if already processed
3. Verify both accounts are `ACTIVE`
4. Calculate sender's current balance from the ledger
5. Create transaction record with status `PENDING`
6. Create `DEBIT` ledger entry for the sender
7. Create `CREDIT` ledger entry for the receiver
8. Mark transaction as `COMPLETED`
9. Commit the MongoDB session
10. Send email confirmation to the sender

Steps 5–9 run inside a MongoDB multi-document transaction. If anything fails, the session is aborted and no balance changes are persisted.

---

## Data Models

### User

| Field        | Type    | Notes                                                            |
| ------------ | ------- | ---------------------------------------------------------------- |
| `email`      | String  | Unique, lowercase                                                |
| `name`       | String  | Required                                                         |
| `password`   | String  | Hashed with bcrypt (10 rounds), excluded from queries by default |
| `systemUser` | Boolean | Immutable flag; grants access to system-only endpoints           |

### Account

| Field      | Type            | Notes                            |
| ---------- | --------------- | -------------------------------- |
| `user`     | ObjectId → User | Required                         |
| `status`   | String          | `ACTIVE` \| `FROZEN` \| `CLOSED` |
| `currency` | String          | Default `INR`                    |

### Transaction

| Field            | Type               | Notes                                              |
| ---------------- | ------------------ | -------------------------------------------------- |
| `fromAccount`    | ObjectId → Account | Required                                           |
| `toAccount`      | ObjectId → Account | Required                                           |
| `amount`         | Number             | Non-negative                                       |
| `status`         | String             | `PENDING` \| `COMPLETED` \| `FAILED` \| `REVERSED` |
| `idempotencyKey` | String             | Unique; prevents duplicate transactions            |

### Ledger Entry

| Field         | Type                   | Notes                          |
| ------------- | ---------------------- | ------------------------------ |
| `account`     | ObjectId → Account     | Immutable                      |
| `transaction` | ObjectId → Transaction | Immutable                      |
| `amount`      | Number                 | Immutable                      |
| `type`        | String                 | `CREDIT` \| `DEBIT`; Immutable |

All ledger fields are immutable. Mongoose middleware blocks any attempt to update or delete ledger records.

---

## Notes

- **Balance calculation** is always derived from the ledger aggregation — there is no stored balance field on accounts, which prevents balance drift.
- **Token blacklist** — Logged-out tokens are stored in MongoDB. Consider adding a TTL index matching the JWT expiry (3 days) to auto-clean the collection.
- **15-second delay** — The `createTransaction` controller includes an intentional `setTimeout` of 15 seconds between the DEBIT and CREDIT entries. This appears to be a testing/simulation artifact and should be removed before production use.
- The server always listens on port **3000**. To make this configurable, replace the hardcoded value in `server.js` with `process.env.PORT || 3000`.
