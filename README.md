<div align="center">
  <h1>OstroJS Framework</h1>
  
</div>
<br />

<div align="center">
  <h3>OstroJS Database</h3>
  <p>Database Module for OstroJS</p>
</div>

<br />

<div align="center">

![][javascript-image] [![license-image]][license-url] [![nodejs-image]][npm-url]

</div>

<div align="center">
  <h3>
    <a href="https://ostrojs.com">
      Website
    </a>
   
  </h3>
</div>

## Query Builder Examples

Here `db` is your application's configured `DatabaseManager` from `@ostro/database`.
Run the examples in an async function with `users(id, name, active, age)` and
`orders(id, user_id, amount)` tables. Start each query with `conn.table(...)`.

```ts
const conn = db.connection();
```

### Chain conditions

Successive `where` calls use `AND`. The two-argument form tests equality.

```ts
const adults = await conn.table('users')
    .where('active', true)
    .where('age', '>=', 18)
    .select('id', 'name')
    .orderBy('id', 'asc')
    .get();
```

### Join related rows

`join` returns one row per matching order. `leftJoin` also keeps users with
no orders, with `null` in the order columns.

```ts
const purchases = await conn.table('users')
    .join('orders', 'users.id', '=', 'orders.user_id')
    .select('users.name', 'orders.amount')
    .get();

const allUsers = await conn.table('users')
    .leftJoin('orders', 'users.id', '=', 'orders.user_id')
    .select('users.name', 'orders.amount')
    .get();
```

### Paginate in a stable order

Pass the page size, page parameter name and one-based page number to `paginate`.
Here the second page contains up to ten users.

```ts
const page = await conn.table('users')
    .orderBy('id', 'asc')
    .paginate(10, 'page', 2);

const users = page.items();
const totalUsers = page.total();
const currentPage = page.currentPage();
```

### Commit or roll back a transaction

Run every write through the transaction handle `trx`. The transaction commits
when the callback resolves. Throwing inside the callback rolls back all its
writes and rejects the returned promise.

```ts
async function addOrders(userId: number, amounts: number[]) {
    await conn.transaction(async (trx) => {
        for (const amount of amounts) {
            if (amount <= 0) {
                throw new RangeError('Order amounts must be positive');
            }
            await trx('orders').insert({ user_id: userId, amount });
        }
    });
}

await addOrders(1, [12, 18]); // Commits both orders for user 1.
```

With the same user, `await addOrders(1, [25, 0])` rejects with a `RangeError`.
The insert for 25 rolls back and the two previously committed orders remain.

[javascript-image]: https://img.shields.io/badge/JS-javascript-green
[javascript-url]:  "javascript"

[nodejs-image]: https://img.shields.io/badge/node-%3E%3D%2012.0.0-green
[npm-url]: https://npmjs.org/package/@ostro/database "npm"

[license-image]: https://img.shields.io/github/license/ostrojs/database
[license-url]: LICENSE.md "license"