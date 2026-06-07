# references/nodejs.md — Node.js One-Shot Reference

> **Scope:** Node.js applications using Express or similar HTTP frameworks, CommonJS or ESM modules, and npm as the package manager. Covers conventions, patterns, pitfalls, and testing setup as used in this framework.
> **Not covered:** Specific frontend frameworks (see `react.md`), database drivers (see `postgres.md`), or deployment (see the release engineer brief).
> **Sources:** [Node.js docs](https://nodejs.org/en/docs), [Express docs](https://expressjs.com/), [npm docs](https://docs.npmjs.com/)

---

## Project structure

```
src/
├── app.js              ← Express app setup (no server.listen here)
├── server.js           ← Entry point — binds the port, starts listening
├── config/
│   └── index.js        ← All config from environment variables, exported as one object
├── routes/
│   └── [resource].js   ← Route definitions only — no business logic
├── controllers/
│   └── [resource].js   ← Request/response handling, input validation
├── services/
│   └── [resource].js   ← Business logic — no HTTP knowledge here
├── models/
│   └── [resource].js   ← Data access layer — no business logic here
├── middleware/
│   └── [concern].js    ← Auth, logging, error handling, rate limiting
└── utils/
    └── [helper].js     ← Pure functions with no side effects
```

Keep `app.js` and `server.js` separate so the app can be imported in tests without binding a port.

---

## Configuration

All configuration comes from environment variables. Never hardcode values.

```js
// config/index.js
module.exports = {
  port: parseInt(process.env.PORT, 10) || 3000,
  nodeEnv: process.env.NODE_ENV || 'development',
  db: {
    url: process.env.DATABASE_URL,  // required — fail fast if missing
  },
  jwt: {
    secret: process.env.JWT_SECRET,
    expiresIn: process.env.JWT_EXPIRES_IN || '1h',
  },
};
```

Validate required variables at startup — fail fast with a clear message rather than failing later with a cryptic error:

```js
const required = ['DATABASE_URL', 'JWT_SECRET'];
const missing = required.filter(key => !process.env[key]);
if (missing.length) {
  console.error(`Missing required environment variables: ${missing.join(', ')}`);
  process.exit(1);
}
```

---

## Error handling

Use a centralised error handler as the last middleware in `app.js`. Never swallow errors silently.

```js
// middleware/errorHandler.js
module.exports = (err, req, res, next) => {
  const status = err.status || err.statusCode || 500;
  const message = err.expose ? err.message : 'Internal server error';

  // always log the full error server-side
  console.error({ err, req: { method: req.method, url: req.url } });

  res.status(status).json({ error: message });
};
```

Use a custom error class to carry HTTP status codes through the stack:

```js
class AppError extends Error {
  constructor(message, status = 500, expose = false) {
    super(message);
    this.status = status;
    this.expose = expose;  // true = safe to send to client
  }
}
// 400-level errors expose their message; 500-level do not
throw new AppError('Email already registered', 409, true);
```

Always pass errors to `next(err)` in async route handlers — never let unhandled promise rejections crash the process. Use a wrapper or `express-async-errors`:

```js
// Wrapper approach
const asyncHandler = fn => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

router.get('/users/:id', asyncHandler(async (req, res) => {
  const user = await userService.findById(req.params.id);
  res.json(user);
}));
```

---

## Logging

Use structured JSON logging. Never use `console.log` in production code.

```js
// utils/logger.js — minimal structured logger (or use pino/winston)
const logger = {
  info: (msg, meta = {}) => console.log(JSON.stringify({ level: 'info', msg, ...meta, ts: new Date().toISOString() })),
  warn: (msg, meta = {}) => console.warn(JSON.stringify({ level: 'warn', msg, ...meta, ts: new Date().toISOString() })),
  error: (msg, meta = {}) => console.error(JSON.stringify({ level: 'error', msg, ...meta, ts: new Date().toISOString() })),
};
```

Standard fields in every log line: `level`, `msg`, `ts`. Add `requestId`, `userId`, `method`, `url` for request-scoped logs.

---

## Input validation

Validate at the controller layer, before business logic. Use a library like `zod` or `joi` — never validate manually.

```js
// controllers/users.js (using zod)
const { z } = require('zod');

const createUserSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
  name: z.string().min(1).max(100),
});

exports.createUser = asyncHandler(async (req, res) => {
  const data = createUserSchema.parse(req.body);  // throws ZodError on failure
  const user = await userService.create(data);
  res.status(201).json(user);
});
```

Catch validation errors in the error handler and return 400 with the validation details.

---

## Authentication middleware

```js
// middleware/auth.js
const jwt = require('jsonwebtoken');
const config = require('../config');

module.exports = (req, res, next) => {
  const header = req.headers.authorization;
  if (!header?.startsWith('Bearer ')) throw new AppError('Unauthorised', 401, true);

  try {
    req.user = jwt.verify(header.slice(7), config.jwt.secret);
    next();
  } catch {
    throw new AppError('Unauthorised', 401, true);
  }
};
```

Apply auth middleware at the router level, not inside individual route handlers:

```js
router.use(authMiddleware);  // all routes below require auth
router.get('/profile', getProfile);
```

---

## Dependency management

- Pin exact versions in `package.json` (`"express": "4.18.2"`, not `"^4.18.2"`).
- Commit `package-lock.json`. Never delete it.
- Before committing new dependencies, run `npm audit` and resolve Critical/High findings.
- Separate `dependencies` from `devDependencies`. Test libraries, linters, and build tools are `devDependencies`.

---

## Testing setup

Use `jest` as the test runner. Keep test files co-located with source or in a `__tests__/` mirror of `src/`.

```js
// jest.config.js
module.exports = {
  testEnvironment: 'node',
  clearMocks: true,
  coverageThreshold: { global: { lines: 80 } },
};
```

**Unit tests:** Test services and utilities in isolation. Mock the data access layer (models), not the service under test.

**Integration tests:** Test routes end-to-end using `supertest` against the real `app.js`. Use a test database — never the production database.

```js
const request = require('supertest');
const app = require('../../src/app');

test('POST /users returns 201 with valid input', async () => {
  const res = await request(app)
    .post('/users')
    .send({ email: 'test@example.com', password: 'password123', name: 'Test' });
  expect(res.status).toBe(201);
  expect(res.body).toHaveProperty('id');
});
```

**Test database:** Use a separate `test` database or an in-memory equivalent. Run migrations before tests, truncate tables between tests.

---

## Common pitfalls

| Pitfall | Fix |
|---|---|
| `console.log` left in production code | Use the structured logger; add a lint rule to ban `console.log` |
| `app.listen()` called in `app.js` | Move to `server.js`; keeps app importable in tests |
| Catching errors but not re-throwing or passing to `next` | Always call `next(err)` or re-throw |
| Storing sessions in memory | Use Redis or a database-backed session store in production |
| `parseInt` without radix | Always pass `10`: `parseInt(str, 10)` |
| Unhandled promise rejections | Use `asyncHandler` wrapper or `express-async-errors` on every async route |
| Business logic in routes | Routes dispatch; controllers validate; services contain logic; models access data |
| Dependency injection via `require` | Fine for small projects; extract to a container if the service graph grows complex |
