# Sequelize Interview Prep — Practical Node.js Backend

Focus on the Sequelize concepts a Node.js interviewer is most likely to test: models, queries, associations, transactions, safe writes, and performance. Answers are intentionally short; explain the example if asked.

## Q1. What is an ORM? Why use Sequelize? `[Critical]`

**Answer:** An ORM maps database tables to JavaScript models. Sequelize lets me query and update SQL data using model methods, define relationships, manage transactions, and run migrations. I can still use parameterized raw SQL for complex queries.

## Q2. What is a Sequelize model?

**Answer:** A model represents a database table. It defines the columns, data types, constraints, and table options.

```js
const User = sequelize.define('User', {
  email: { type: DataTypes.STRING, allowNull: false, unique: true },
}, { tableName: 'users', timestamps: true });
```

## Q3. How do you create, read, update, and delete records? `[Critical]`

**Answer:** Use `create` to insert, `findByPk/findOne/findAll` to read, `update` to modify, and `destroy` to delete. Always apply a specific `where` condition to update/delete queries.

```js
const user = await User.create({ email: 'a@example.com' });
const found = await User.findByPk(user.id);
await User.update({ active: true }, { where: { id: user.id } });
await User.destroy({ where: { id: user.id } });
```

## Q4. What is the difference between `findOne`, `findAll`, and `findByPk`?

**Answer:** `findByPk` searches by primary key; `findOne` returns the first matching row or `null`; `findAll` returns an array of matching rows. Use `attributes` to fetch only the columns you need.

## Q5. What are Sequelize associations? `[Critical]`

**Answer:** Associations describe relationships between models:
- `hasOne`: one-to-one
- `belongsTo`: this model holds the foreign key
- `hasMany`: one-to-many
- `belongsToMany`: many-to-many through a join table

```js
User.hasMany(Order, { foreignKey: 'userId', as: 'orders' });
Order.belongsTo(User, { foreignKey: 'userId', as: 'user' });
```

## Q6. What is the difference between eager and lazy loading? What is N+1? `[Critical]`

**Answer:** Eager loading fetches related data using `include`. Lazy loading fetches it later, often one query per parent. N+1 happens when one query loads N users and then N more queries load each user's orders. Use `include` or batch the child query.

```js
const users = await User.findAll({
  include: [{ model: Order, as: 'orders' }],
});
```

## Q7. What is a transaction? How do you use one in Sequelize? `[Critical]`

**Answer:** A transaction groups related queries so they all commit or all roll back. In Sequelize, a managed transaction commits when the callback succeeds and rolls back if it throws. Pass the same transaction object to every query in that operation.

```js
await sequelize.transaction(async (t) => {
  await Account.decrement('balance', {
    by: 100,
    where: { id: fromId },
    transaction: t,
  });
  await Account.increment('balance', {
    by: 100,
    where: { id: toId },
    transaction: t,
  });
  await Transfer.create({ fromId, toId, amount: 100 }, { transaction: t });
});
```

**Follow-up:** A transaction alone does not prevent every race condition. Use a suitable lock or conditional update when concurrent requests can change the same data.

## Q8. Managed vs unmanaged transactions?

**Answer:** Managed transactions use a callback; Sequelize commits/rolls back automatically. Unmanaged transactions require me to call `commit()` or `rollback()` manually. I prefer managed transactions unless I need manual control.

## Q9. How do you prevent two requests from updating the same balance incorrectly? `[Critical]`

**Answer:** Put the read/check/write inside a transaction and lock the row with `SELECT FOR UPDATE`, or use a conditional atomic update. Check the affected-row count; never rely only on a balance read done before the transaction.

```js
await sequelize.transaction(async (t) => {
  const account = await Account.findByPk(id, {
    transaction: t,
    lock: t.LOCK.UPDATE,
  });
  if (!account || account.balance < amount) throw new Error('Insufficient funds');
  await account.decrement('balance', { by: amount, transaction: t });
});
```

## Q10. What are migrations? Why not use `sync({ alter: true })` in production? `[Critical]`

**Answer:** Migrations are version-controlled scripts that change the schema in a repeatable way. They let the team review and deploy database changes safely. `sync({ alter: true })` guesses schema changes from models and is not a controlled production migration strategy.

## Q11. What is the difference between `sync` and migrations?

**Answer:** `sync` compares models with tables and may create or alter schema. Migrations explicitly describe each change and can be reviewed, ordered, and rolled back. Use migrations in shared environments and production.

## Q12. How do you prevent SQL injection with Sequelize? `[Critical]`

**Answer:** Use Sequelize's `where` objects or bind/replacement parameters for raw SQL. Never concatenate request input into SQL. Dynamic column names and sort directions cannot usually be parameterized, so validate them against an allowlist.

```js
await User.findAll({ where: { email: req.query.email } });

await sequelize.query(
  'SELECT * FROM users WHERE email = $email',
  { bind: { email: req.query.email } }
);
```

## Q13. How do you run raw SQL safely?

**Answer:** Use `sequelize.query` with bind parameters or replacements. Raw SQL is useful for complex reports or database-specific features, but values must never be concatenated from user input.

## Q14. What is connection pooling?

**Answer:** Sequelize keeps a reusable pool of database connections instead of opening a new connection for every query. Set pool limits based on the total number of application instances and the database connection limit.

```js
const sequelize = new Sequelize(url, {
  pool: { max: 10, min: 0, acquire: 30000, idle: 10000 },
});
```

**Senior follow-up:** If there are 5 app instances with `pool.max = 10`, they may request up to 50 connections. Include every instance when sizing the pool.

## Q15. How do you improve a slow Sequelize endpoint? `[Critical]`

**Answer:** Check the generated SQL and query timings first. Fetch only required columns, add indexes for real filter/join patterns, avoid N+1 queries, paginate results, and use raw SQL when it gives a clearer or faster query. Confirm the database plan with `EXPLAIN`.

## Q16. What is soft delete (`paranoid`)?

**Answer:** With `paranoid: true`, `destroy()` sets a deletion timestamp instead of physically removing the row. Normal queries hide those rows; `paranoid: false` includes them. Remember that uniqueness rules must account for soft-deleted records.

## Q17. What is `bulkCreate`? When would you use it?

**Answer:** `bulkCreate` inserts multiple rows with fewer database round trips. Use it for imports or batch inserts. For large datasets, split the input into batches and be aware that bulk hooks/validation differ from individual creates.

## Q18. What should you watch for when using `include`?

**Answer:** Include only the associations and columns needed. Multiple one-to-many joins can multiply rows and make pagination/counts incorrect or expensive. Check the generated SQL and consider separate/batched queries for large associations.

## Quick recall

- Model = table mapping.
- Association = relationship between models.
- `include` = eager loading.
- N+1 = one parent query plus one query per parent.
- Transaction = all related writes commit or roll back together.
- Lock/conditional update = protect concurrent writes.
- Migration = controlled schema change.
- Bind parameters = safe values in raw SQL.
- Pool = reusable DB connections.
- Measure SQL before optimizing.
