# Users & Groups REST API

An Express REST API with a three-layer architecture, built on PostgreSQL through Sequelize. Users belong to groups through a many-to-many relationship, with JWT authentication, schema validation, structured logging and integration tests.

Built while working through a Node.js course, with each assignment adding a layer to the same codebase.

## Architecture

The three layers are kept strictly separate, and each depends only on the one below it:

```
Controller  →  registers routes, reads the request, shapes the response
Service     →  business logic, no knowledge of HTTP
Model       →  Sequelize definitions and the database
```

Services receive their models through the constructor rather than importing them, so `new UserService(UserModel)` can be given a different model in a test without touching the service code.

## API

**Users** — all routes behind JWT auth

| Route | Method | Notes |
|---|---|---|
| `/users/:loginSubstring?/:limit?` | GET | Prefix search on login with an optional result limit |
| `/users` | POST | Validated against a Joi schema |
| `/users/:userId` | PUT | Validated against the same schema |
| `/users/:userId` | DELETE | Soft delete |

**Groups**

| Route | Method | Notes |
|---|---|---|
| `/groups` | GET, POST | Permissions are mapped from names to codes by middleware before the handler sees them |
| `/groups/:groupId` | PUT, DELETE | |
| Add users to a group | POST | Runs inside a Sequelize transaction |

**Login** — `POST /login` returns a JWT valid for ten minutes.

## Notable pieces

**Soft delete via `paranoid`.** The user model sets `paranoid: true` with `deletedAt: 'isDeleted'`, so `destroy()` marks the row instead of removing it and every subsequent query excludes it automatically. A separate `hardDelete` is available when a real removal is needed.

**Transactional group membership.** `addUsersToGroup` loads both records and creates the association inside one `sequelize.transaction`, so a partial write can't leave a dangling association.

**Async error handling.** An `asyncHandler` wrapper catches rejected promises from route handlers and forwards them to Express's error middleware, which would otherwise swallow them silently. A single error middleware then logs through Winston and returns a 500.

**Two-logger setup.** Morgan handles HTTP access logging with custom tokens; controllers attach the service name, method name and arguments to the response object so those tokens can report which service handled each request. Winston writes error logs, uncaught exceptions and unhandled rejections to separate files.

**Validation at the edge.** Joi schemas run as middleware through `express-joi-validation`, so invalid payloads are rejected before reaching a controller.

**Integration tests.** Jest with supertest exercises the controllers through the real Express app — authenticating first, then asserting on status codes, content types and response shape for each route.

## Stack

- **Node.js** with ES modules
- **Express 4**
- **PostgreSQL** via **Sequelize 6** — UUID primary keys, many-to-many through a join table, paranoid soft delete, transactions
- **jsonwebtoken** — token issuing and verification middleware
- **Joi** with **express-joi-validation** — request schema validation
- **Winston** and **Morgan** — error logging and HTTP access logging
- **Jest** with **supertest** — integration tests
- **dotenv**, **cors**, **body-parser**, **ESLint**

## Layout

```
src/
├── app.js                  # express setup and middleware chain
├── controllers/            # route registration, one module per entity
├── services/               # business logic, models injected
├── models/                 # sequelize definitions and associations
├── middlewares/            # auth, permission mapping, error handling
├── validation/             # joi schemas and validators
├── logging/                # winston + morgan, tokens and formats
├── helpers/                # async wrapper, reflection helpers
├── configs/                # port, db url, secret, route paths
└── sqlQueries/             # raw table creation and seed queries
```

## Running it

```bash
npm install
npm start
```

Needs a `.env` with `DB_CONNECTION_URL` pointing at a PostgreSQL instance, plus the port and JWT secret used in `src/configs/`.

```bash
npm test
```

Tests run against a live database and expect seeded data, so they aren't isolated unit tests.
