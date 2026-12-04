# Microservices & Backend Implementation — Important FAQs

Focused interview questions based on the implementation topics shared for this role. Answers are intentionally short, practical, and suitable for explaining aloud. Examples use **Express + TypeScript + Sequelize**.

> Existing topic files cover the fundamentals in more depth: [Node.js](./01-nodejs.md), [TypeScript](./03-typescript.md), [Express & REST](./04-express-rest.md), [Async & Errors](./05-async-errors.md), [Sequelize](./06-sequelize.md), [SQL](./07-sql.md), and [Security](./08-security.md). This section connects those concepts into a working service.

## 1. Microservices and application structure

### Q1. What is a microservice?
**Answer:** A microservice is a small, independently deployable service responsible for a specific business capability. It owns its logic and usually its data boundary, and communicates with other services through APIs or messaging.

**Example:** In a banking application, Account Service manages account details, Payment Service processes payments, and Notification Service sends alerts.

**Follow-up:** Microservices are not automatically better than a monolith. They add network failures, deployment complexity, observability needs, and data-consistency challenges.

### Q2. How would you structure an Express + TypeScript microservice?
**Answer:** I separate routing, request handling, business logic, data access, and cross-cutting middleware. This keeps controllers thin and makes services easier to test.

```text
src/
  app.ts
  server.ts
  routes/
    user.routes.ts
  controllers/
    user.controller.ts
  services/
    user.service.ts
  models/
    user.model.ts
  middlewares/
    auth.middleware.ts
    error.middleware.ts
  config/
    database.ts
    env.ts
  migrations/
```

- **Route:** maps HTTP method and URL to a handler.
- **Controller:** reads request data, calls the service, and sends the HTTP response.
- **Service:** contains business rules and coordinates operations.
- **Model / repository:** interacts with the database.
- **Middleware:** handles shared request concerns such as authentication and logging.

### Q3. What is the difference between a monolith and microservices?
**Answer:** A monolith is deployed as one application, often with modules inside it. Microservices are independently deployed services communicating over the network. A monolith is simpler to develop and operate initially; microservices allow independent scaling and deployment but require stronger operational practices.

### Q4. How do microservices communicate?
**Answer:** Mainly in two ways:
- **Synchronous:** HTTP/REST or gRPC when the caller needs an immediate response.
- **Asynchronous:** a message broker or event stream when the caller can continue without waiting.

For example, Payment Service can publish a `PaymentCompleted` event, and Notification Service can consume it to send an SMS.

### Q5. Should every microservice have its own database?
**Answer:** Each service should own its data and expose it through an API or events. Other services should not directly update its tables. The database server may be shared in some deployments, but ownership and access boundaries should remain clear.

## 2. Controllers, services, and middleware

### Q6. What is the responsibility of a controller?
**Answer:** A controller handles the HTTP layer. It reads parameters, query strings, and validated request bodies; calls the service; and returns the appropriate status code and response. It should not contain complex business logic or raw database queries.

```ts
// user.controller.ts
import { Request, Response, NextFunction } from "express";
import { UserService } from "../services/user.service";

export async function getUser(
  req: Request,
  res: Response,
  next: NextFunction
) {
  try {
    const user = await UserService.findById(Number(req.params.id));

    if (!user) {
      return res.status(404).json({ message: "User not found" });
    }

    return res.status(200).json({ data: user });
  } catch (error) {
    next(error);
  }
}
```

### Q7. What is the responsibility of the service layer?
**Answer:** The service layer contains business rules and coordinates data access or calls to other services. It should not depend on Express objects such as `req` and `res`, so the same logic can be reused from different entry points.

```ts
// user.service.ts
import { User } from "../models/user.model";

export class UserService {
  static findById(id: number) {
    return User.findByPk(id);
  }

  static async createUser(name: string, email: string) {
    const existing = await User.findOne({ where: { email } });

    if (existing) {
      throw new Error("Email already exists");
    }

    return User.create({ name, email });
  }
}
```

### Q8. What is middleware in Express?
**Answer:** Middleware is a function that runs during the request-response cycle. It can inspect or modify the request, perform a task, send a response, or pass control using `next()`. If it calls `next(error)`, Express forwards the error to error-handling middleware.

```ts
import { Request, Response, NextFunction } from "express";

function requestLogger(
  req: Request,
  res: Response,
  next: NextFunction
) {
  console.log({
    method: req.method,
    path: req.path,
    time: new Date().toISOString(),
  });

  next();
}
```

### Q9. What is the difference between authentication and authorization?
**Answer:**
- **Authentication (AuthN):** verifies who the user is. Example: validating a JWT.
- **Authorization (AuthZ):** checks what that authenticated user is allowed to do. Example: only an admin can delete a user.

Authentication should happen before authorization.

### Q10. How would you implement authentication and authorization middleware?
**Answer:** Authentication validates the token and attaches trusted user identity to the request. Authorization checks the user's role or permission for the requested action.

```ts
import { Request, Response, NextFunction } from "express";
import jwt from "jsonwebtoken";

interface AuthRequest extends Request {
  user?: { id: number; role: string };
}

function authenticate(
  req: AuthRequest,
  res: Response,
  next: NextFunction
) {
  try {
    const header = req.headers.authorization;
    const token = header?.startsWith("Bearer ")
      ? header.slice(7)
      : undefined;

    if (!token) {
      return res.status(401).json({ message: "Unauthorized" });
    }

    req.user = jwt.verify(token, process.env.JWT_SECRET!) as {
      id: number;
      role: string;
    };

    next();
  } catch {
    return res.status(401).json({ message: "Invalid or expired token" });
  }
}

function authorize(requiredRole: string) {
  return (req: AuthRequest, res: Response, next: NextFunction) => {
    if (req.user?.role !== requiredRole) {
      return res.status(403).json({ message: "Forbidden" });
    }
    next();
  };
}
```

**Remember:** 401 means valid authentication is missing or failed; 403 means the identity is known but lacks permission. In production, validate JWT claims and use a typed request extension rather than trusting an unchecked cast.

### Q11. Where should logging middleware be placed?
**Answer:** Register request logging early so it records incoming requests, and use a centralized error handler to log failures. Include a request or correlation ID so logs from the same request can be connected. Do not log passwords, access tokens, OTPs, or sensitive personal data.

### Q12. What is the correct Express middleware order?
**Answer:** A common order is:
1. Security and CORS middleware.
2. Body parsing.
3. Request ID and request logging.
4. Public routes.
5. Authentication and protected routes.
6. 404 handler.
7. Central error handler (last).

Middleware runs in registration order, so order matters.

## 3. Sequelize ORM and database mapping

### Q13. What is an ORM?
**Answer:** An Object-Relational Mapper maps database tables and rows to application models and objects. Instead of writing SQL for every basic operation, we use model methods. Sequelize is an ORM for relational databases.

### Q14. What is a Sequelize model?
**Answer:** A model represents a table. Its attributes map to table columns, and its methods let us create, read, update, and delete records.

```ts
import { DataTypes, Model } from "sequelize";
import { sequelize } from "../config/database";

class User extends Model {
  declare id: number;
  declare name: string;
  declare email: string;
}

User.init(
  {
    id: { type: DataTypes.INTEGER, autoIncrement: true, primaryKey: true },
    name: { type: DataTypes.STRING(100), allowNull: false },
    email: { type: DataTypes.STRING(255), allowNull: false, unique: true },
  },
  {
    sequelize,
    tableName: "users",
    timestamps: true,
  }
);

export { User };
```

### Q15. How does Sequelize map a model to a database table?
**Answer:** We define model attributes and their database types in `init()`, then associate the model with a Sequelize connection. Sequelize maps model operations to SQL queries. Explicitly set `tableName`, column names, nullability, and constraints when the database schema requires them.

### Q16. What are Sequelize associations?
**Answer:** Associations describe relationships between models:
- `hasOne`: one record has one related record.
- `belongsTo`: this model holds the foreign key.
- `hasMany`: one record has multiple related records.
- `belongsToMany`: many-to-many through a junction table.

```ts
User.hasMany(Order, { foreignKey: "userId" });
Order.belongsTo(User, { foreignKey: "userId" });
```

A user can have many orders. The `orders.userId` column is the foreign key in this example.

### Q17. What is eager loading in Sequelize?
**Answer:** Eager loading fetches associated records as part of the query using `include`. It can reduce repeated database calls and help avoid the N+1 query problem.

```ts
const users = await User.findAll({
  include: [{ model: Order, attributes: ["id", "total"] }],
});
```

### Q18. What is the N+1 query problem?
**Answer:** It happens when we execute one query to fetch a list and then one additional query for every item. For 100 users, that can mean 101 queries. Use eager loading, a join, or a batched query where appropriate.

### Q19. What is the difference between `findOne`, `findByPk`, and `findAll`?
**Answer:**
- `findByPk(id)`: fetches a record using its primary key.
- `findOne({ where })`: fetches the first matching record.
- `findAll({ where })`: fetches all matching records.

Use `findAll` with pagination for potentially large result sets.

### Q20. How do you run a raw SQL query in Sequelize?
**Answer:** Use `sequelize.query()`. Bind values rather than concatenating user input into SQL.

```ts
import { QueryTypes } from "sequelize";

const users = await sequelize.query(
  "SELECT id, name FROM users WHERE status = $status",
  {
    bind: { status: "ACTIVE" },
    type: QueryTypes.SELECT,
  }
);
```

### Q21. What is the difference between model validation and database constraints?
**Answer:** Model validation runs in the application before a query is sent. Database constraints are enforced by the database and protect data even when writes come from another application or direct SQL. Use both for important rules such as required fields, uniqueness, and foreign keys.

## 4. Database migrations

### Q22. What is a database migration?
**Answer:** A migration is a version-controlled change to the database schema, such as creating a table, adding a column, or adding an index. It lets developers apply the same schema changes consistently across environments.

### Q23. Why use migrations instead of `sync({ alter: true })`?
**Answer:** Migrations are explicit, reviewable, and repeatable. Automatic schema alteration can make unexpected changes and is risky in production. Use migrations for controlled schema evolution; avoid using destructive sync options in production.

### Q24. What are `up` and `down` in a migration?
**Answer:** `up` applies the change; `down` attempts to reverse it.

```js
module.exports = {
  async up(queryInterface, Sequelize) {
    await queryInterface.addColumn("users", "phone", {
      type: Sequelize.STRING(20),
      allowNull: true,
    });
  },

  async down(queryInterface) {
    await queryInterface.removeColumn("users", "phone");
  },
};
```

### Q25. How do you safely add a required column to a large production table?
**Answer:** Avoid adding a non-null column without a value for existing rows. Use an expand-and-contract approach:
1. Add the column as nullable.
2. Deploy code that writes the new column.
3. Backfill old rows in batches.
4. Verify all rows have values.
5. Add the NOT NULL constraint in a later migration.

This reduces deployment risk and long table locks.

### Q26. What precautions do you take before running a production migration?
**Answer:** Review the SQL and locking impact, take or verify backups, test against production-like data, use a deployment plan, and monitor execution. For large tables, prefer batched backfills and additive changes. Have a rollback or forward-fix plan; some data changes cannot be safely reversed.

## 5. SQL queries and relationships

### Q27. How do you fetch a user by email using Sequelize?
**Answer:**
```ts
const user = await User.findOne({
  where: { email: "user@example.com" },
});
```

### Q28. How do you fetch a user and their orders?
**Answer:** Define the association and use `include`.

```ts
const user = await User.findByPk(10, {
  include: [{ model: Order }],
});
```

### Q29. How do you count records by status?
**Answer:** Use SQL `GROUP BY`; with Sequelize, use aggregation and grouping.

```sql
SELECT status, COUNT(*) AS total
FROM orders
GROUP BY status;
```

### Q30. What is the difference between INNER JOIN and LEFT JOIN?
**Answer:** INNER JOIN returns only rows with a match in both tables. LEFT JOIN returns every row from the left table and matching rows from the right; unmatched right-side columns are NULL.

```sql
SELECT u.id, u.name, o.id AS order_id
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;
```

### Q31. How do you prevent SQL injection when using Sequelize?
**Answer:** Use Sequelize's structured query methods or parameterized raw queries with bind parameters/replacements. Never concatenate user-provided values into SQL strings. Also validate the input and allowlist dynamic identifiers such as sort column names, because identifiers cannot generally be parameterized like values.

### Q32. What is a transaction, and when would you use one?
**Answer:** A transaction groups related database operations so they commit together or roll back together. Use it when a business operation changes multiple rows or tables that must stay consistent.

```ts
await sequelize.transaction(async (transaction) => {
  const order = await Order.create(
    { userId: 10, total: 500 },
    { transaction }
  );

  await Payment.create(
    { orderId: order.id, amount: 500 },
    { transaction }
  );
});
```

If an operation throws, the managed transaction rolls back. Pass the transaction to every query that must participate.

### Q33. How do you debug a slow SQL query?
**Answer:** Identify the actual slow query and its parameters, inspect the execution plan using `EXPLAIN` / `EXPLAIN ANALYZE`, check filters and joins, and verify whether suitable indexes are used. Avoid adding indexes without checking query patterns and write overhead.

## 6. REST APIs and pagination

### Q34. How would you design a paginated REST endpoint?
**Answer:** Accept validated pagination parameters, apply them to the database query, and return the records plus pagination metadata.

```ts
const page = Math.max(1, Number(req.query.page) || 1);
const limit = Math.min(100, Math.max(1, Number(req.query.limit) || 20));
const offset = (page - 1) * limit;

const result = await User.findAndCountAll({
  limit,
  offset,
  order: [["createdAt", "DESC"], ["id", "DESC"]],
});

res.json({
  data: result.rows,
  pagination: {
    page,
    limit,
    total: result.count,
    totalPages: Math.ceil(result.count / limit),
  },
});
```

### Q35. What is offset-based pagination?
**Answer:** It uses `LIMIT` and `OFFSET`. For page 3 with 20 records per page, offset is 40. It is simple and useful for small or moderate datasets, but large offsets can become slow and concurrent inserts can shift records between pages.

### Q36. What is cursor-based pagination?
**Answer:** It uses the last seen sort key (for example, `createdAt` plus a unique `id`) to fetch the next page. It is usually more stable and efficient for large or frequently changing datasets. The ordering must be deterministic, and the cursor should encode all sort fields.

### Q37. Why is a unique tie-breaker needed in pagination?
**Answer:** If multiple rows have the same `createdAt`, sorting only by that column can produce an unstable order. Add a unique key such as `id` so page boundaries are deterministic.

### Q38. Should pagination happen in the API or in the database?
**Answer:** In the database. Fetching every row into Node.js and slicing the array wastes memory, network bandwidth, and database-client resources. Apply `limit` and `offset` or cursor conditions in the query itself.

### Q39. How do you validate pagination input?
**Answer:** Convert query parameters to numbers, reject non-integers or invalid values, set a default, and cap the maximum page size. Do not let a client request an unlimited number of rows.

## 7. Secrets and configuration management

### Q40. Where should application secrets be stored?
**Answer:** Keep secrets outside source code and version control. Use environment variables injected by the deployment platform or a secret manager such as AWS Secrets Manager or a managed vault. Use separate credentials for each environment and restrict access.

### Q41. How do you manage configuration across development, staging, and production?
**Answer:** Keep environment-specific values outside the code, validate required configuration at startup, and use separate credentials and resources per environment. Avoid silently falling back to development defaults in production.

```ts
function requiredEnv(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing required environment variable: ${name}`);
  return value;
}

export const config = {
  port: Number(process.env.PORT ?? 3000),
  databaseUrl: requiredEnv("DATABASE_URL"),
  jwtSecret: requiredEnv("JWT_SECRET"),
};
```

### Q42. Why validate environment variables at startup?
**Answer:** It makes the service fail fast with a clear configuration error instead of starting successfully and failing later when a request needs a missing secret or connection string.

### Q43. How do you rotate a secret safely?
**Answer:** Support a controlled transition: provision the new secret, update consumers, verify successful use, then revoke the old one. For signing keys, the service may need to accept both old and new verification keys temporarily while issuing tokens with the new key.

## 8. TypeScript features used in backend services

### Q44. Why use TypeScript in an Express backend?
**Answer:** TypeScript catches many type mistakes during development, improves refactoring, and makes request, response, and service contracts clearer. It does not validate incoming JSON at runtime, so request data still needs schema validation.

### Q45. What is an interface?
**Answer:** An interface describes the shape of an object. It is useful for defining service contracts, DTOs, and request-related types.

```ts
interface CreateUserDto {
  name: string;
  email: string;
}
```

### Q46. What is a class?
**Answer:** A class is a runtime JavaScript construct for creating objects with shared fields and methods. In TypeScript, it can also implement an interface and express access modifiers.

```ts
interface Repository<T> {
  findById(id: number): Promise<T | null>;
}

class UserService {
  constructor(private readonly repository: Repository<User>) {}

  getUser(id: number) {
    return this.repository.findById(id);
  }
}
```

### Q47. What are generics?
**Answer:** Generics let us write reusable functions, classes, and interfaces while preserving the type supplied by the caller. For example, `Repository<User>` represents a repository that works with users, while `Repository<Order>` works with orders.

```ts
interface ApiResponse<T> {
  data: T;
  message: string;
}

function success<T>(data: T): ApiResponse<T> {
  return { data, message: "Success" };
}
```

### Q48. What is the difference between `any` and `unknown`?
**Answer:** `any` disables type checking for that value. `unknown` requires us to check or narrow the value before using it. Prefer `unknown` for untrusted input and caught errors.

### Q49. What is a DTO?
**Answer:** A Data Transfer Object defines the data accepted or returned at an application boundary. It prevents internal database models from becoming the public API contract and helps control which fields clients may send or see.

### Q50. Does TypeScript validate an API request body?
**Answer:** No. TypeScript types are erased at runtime. Use runtime validation (for example Zod, Joi, or express-validator) to check the actual incoming payload, then use the validated result in typed code.

## 9. Async/await, Promises, callbacks, and errors

### Q51. What is `async/await`?
**Answer:** `async` makes a function return a Promise. `await` pauses that function until the Promise settles, without blocking the Node.js event loop. It makes asynchronous code easier to read.

```ts
async function getUser(id: number) {
  const user = await User.findByPk(id);
  return user;
}
```

### Q52. Does `await` block Node.js?
**Answer:** It pauses the current async function, not the entire Node.js thread. Other callbacks and requests can continue while the awaited I/O is pending. CPU-heavy synchronous work still blocks the event loop.

### Q53. What is a Promise?
**Answer:** A Promise represents the eventual result of an asynchronous operation. Its states are pending, fulfilled, or rejected. We handle fulfillment with `.then()` and rejection with `.catch()`, or use `await` with `try/catch`.

### Q54. What is the difference between callbacks and Promises?
**Answer:** A callback is a function passed to another function to be called later. Promises provide a standard way to represent asynchronous completion and chain operations, making error propagation and composition easier.

```ts
// Callback style
fs.readFile("file.txt", "utf8", (error, data) => {
  if (error) return console.error(error);
  console.log(data);
});

// Promise style
const data = await fs.promises.readFile("file.txt", "utf8");
```

### Q55. How do you handle errors with async/await in Express?
**Answer:** Catch errors in the controller and pass them to centralized error middleware using `next(error)`, or use a properly typed async-handler wrapper. Express 5 forwards rejected route-handler Promises automatically; in Express 4, use explicit forwarding or a wrapper.

```ts
app.get("/users/:id", async (req, res, next) => {
  try {
    const user = await User.findByPk(Number(req.params.id));
    res.json({ data: user });
  } catch (error) {
    next(error);
  }
});
```

### Q56. What is the difference between `Promise.all` and `Promise.allSettled`?
**Answer:** `Promise.all` rejects as soon as one input rejects, while `Promise.allSettled` waits for every input and returns each outcome. Use `all` when all results are required; use `allSettled` when independent tasks should all be reported.

### Q57. How do you run independent asynchronous operations in parallel?
**Answer:** Start the operations and await them together with `Promise.all`. Do not await each one sequentially unless the next operation depends on the previous result. Use a concurrency limit when processing a large number of tasks.

### Q58. What is an unhandled Promise rejection?
**Answer:** It is a rejected Promise for which no rejection handler is attached. It can cause warnings or process-level failure depending on Node.js version and runtime settings. Handle errors close to the operation and use process-level handlers for logging and controlled shutdown—not as a substitute for normal error handling.

## 10. Node.js process and event-loop behavior

### Q59. What is `process.nextTick()`?
**Answer:** It schedules a callback in Node.js's next-tick queue. Node runs that queue after the current JavaScript operation completes and before it continues to the next event-loop phase. It has priority over Promise microtasks in normal Node.js callback processing.

```js
console.log("start");

process.nextTick(() => console.log("nextTick"));
Promise.resolve().then(() => console.log("promise"));

console.log("end");

// start
// end
// nextTick
// promise
```

### Q60. What is the difference between `process.nextTick()` and `setImmediate()`?
**Answer:** `process.nextTick()` runs before the event loop continues to another phase. `setImmediate()` schedules a callback for the check phase, after poll. Repeatedly scheduling next-tick callbacks can starve I/O; use `setImmediate` when you need to yield to the event loop.

### Q61. What is event-loop starvation?
**Answer:** It happens when the event loop is continuously occupied and cannot process I/O or timers on time. For example, recursively scheduling `process.nextTick()` or running a long synchronous loop can delay all requests handled by that process.

### Q62. What is the difference between `process.exit()` and graceful shutdown?
**Answer:** `process.exit()` terminates the process immediately and can interrupt pending work. Graceful shutdown stops accepting new requests, finishes or times out in-flight work, closes database and other connections, and then exits.

## 11. Practical end-to-end questions

### Q63. Explain the complete flow when a request reaches an Express microservice.
**Answer:** The request reaches the server, passes through registered middleware (logging, parsing, authentication, validation), matches a route, and invokes the controller. The controller calls the service; the service applies business rules and calls the Sequelize model or repository. Sequelize executes SQL against the database. The result returns through the service and controller as an HTTP response. Errors go to centralized error middleware.

### Q64. Where should database queries be written: controller or service?
**Answer:** For a simple application, a service can call Sequelize models directly. In a larger codebase, a repository/data-access layer can isolate database queries. Avoid putting complex SQL in controllers; keep the design consistent and do not add layers without a reason.

### Q65. How would you prevent two requests from creating duplicate users with the same email?
**Answer:** Add a UNIQUE constraint on the email column in the database. An application-level lookup can provide a friendly error, but it cannot prevent a race where two requests both check before either inserts. Catch the database unique-constraint error and return a suitable conflict response (usually 409).

### Q66. How would you handle a failure when calling another microservice?
**Answer:** Set connection and request timeouts, handle network errors, and return a controlled response. Retry only transient failures and only when the operation is safe to retry; use idempotency keys for retryable writes. For workflows that cannot complete synchronously, consider messaging and eventual consistency.

### Q67. How would you make a money-related operation safe?
**Answer:** Validate the request, use an idempotency key to prevent duplicate processing, perform related database writes in a transaction, and use appropriate locking or concurrency control for balance updates. Enforce important invariants in the database and record an auditable transaction history.

### Q68. How do you test controllers and services?
**Answer:** Unit-test services by mocking repositories or model dependencies. Test controllers for status codes and response shape. Add integration tests using a test database for important Sequelize queries, associations, migrations, and transactions. Test failure paths as well as success paths.

### Q69. How would you debug an API returning 500 errors?
**Answer:** Start with the request ID and timestamp, inspect structured application logs and the stack trace, identify whether the failure is validation, application logic, database, or downstream-service related, and reproduce it safely. Check recent deployments and database changes. Fix the root cause and add a regression test; do not expose internal stack traces to clients.

### Q70. What should you monitor in a production microservice?
**Answer:** Monitor request rate, latency (especially p95/p99), error rate, CPU and memory, event-loop lag, database connection-pool usage, slow queries, and downstream dependency failures. Use correlation IDs and distributed tracing to follow a request across services.

---

## Last-minute revision

| Topic | Remember |
|---|---|
| Microservice | Independent business capability, deployment, and data ownership |
| Controller | HTTP request/response only |
| Service | Business rules and orchestration |
| Middleware | Shared request pipeline; order matters |
| AuthN | Who are you? |
| AuthZ | What can you do? |
| Sequelize model | Maps application attributes to a database table |
| Association | Defines model relationship and foreign key behavior |
| Migration | Version-controlled schema change |
| Transaction | Commit all related writes or roll them all back |
| Eager loading | Fetch associations together; reduce N+1 |
| Pagination | Apply limit/cursor in the database, not in memory |
| TypeScript generic | Reusable type-safe code |
| DTO | Explicit API boundary shape |
| Promise | Pending, fulfilled, rejected |
| `async/await` | Readable Promise handling; does not block the event loop |
| `process.nextTick` | Runs before the next event-loop phase; avoid recursive starvation |
| Secrets | Environment injection or secret manager; never commit them |
| Microservice failure | Timeouts, safe retries, idempotency, observability |

## Important implementation cautions

- TypeScript types do not validate untrusted request data at runtime.
- A Sequelize model validation is not a replacement for database constraints.
- Do not use `sync({ alter: true })` as a production migration strategy.
- Always pass the same transaction object to every query that must commit or roll back together.
- Do not concatenate user input into raw SQL.
- Never paginate by loading every row into Node.js memory.
- Do not retry non-idempotent writes blindly.
- Do not use `process.nextTick` recursively for background processing.
