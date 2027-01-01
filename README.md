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

The examples below assume `db` is the database manager (a `DatabaseManager` instance, for example the one the framework registers in the container) and that the `users` and `orders` tables exist. Each block starts by resolving the default connection, so it can be copied on its own.

### `where` and chained conditions

```js
const conn = db.connection();

const adults = await conn.table('users')
    .where('age', '>=', 18)
    .where('active', true)
    .orderBy('name')
    .get();

const staff = await conn.table('users')
    .where('role', 'admin')
    .orWhere('role', 'editor')
    .get();
```

### `join` and `leftJoin`

```js
const conn = db.connection();

// Only users that have orders
const buyers = await conn.table('users')
    .join('orders', 'users.id', '=', 'orders.user_id')
    .select('users.name', 'orders.amount', 'orders.status')
    .get();

// All users, with order data when it exists
const everyone = await conn.table('users')
    .leftJoin('orders', 'users.id', '=', 'orders.user_id')
    .select('users.email', 'orders.amount')
    .get();
```

### `paginate`

```js
const conn = db.connection();

// paginate(perPage, pageName, page)
const page = await conn.table('users').orderBy('id').paginate(15, 'page', 1);

page.items();       // rows on this page
page.total();       // total number of rows
page.perPage();     // 15
page.currentPage(); // 1

// simplePaginate(perPage, page) skips the total count
const simple = await conn.table('users').orderBy('id').simplePaginate(15, 1);
```

### Transactions

`transaction()` commits when the callback resolves and rolls back when it throws.

```js
const conn = db.connection();

// Commit
await conn.transaction(async (trx) => {
    await trx.table('users').insert({ name: 'Ada', email: 'ada@example.com' });
});

// Rollback: the insert is undone because the callback throws
try {
    await conn.transaction(async (trx) => {
        await trx.table('users').insert({ name: 'Bob', email: 'bob@example.com' });
        throw new Error('Something went wrong');
    });
} catch (error) {
    // the row for Bob was not saved
}
```

[javascript-image]: https://img.shields.io/badge/JS-javascript-green
[javascript-url]:  "javascript"

[nodejs-image]: https://img.shields.io/badge/node-%3E%3D%2012.0.0-green
[npm-url]: https://npmjs.org/package/@ostro/database "npm"

[license-image]: https://img.shields.io/github/license/ostrojs/database
[license-url]: LICENSE.md "license"