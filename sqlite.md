It use sqlite from https://www.sqlite.org/index.html on top or layer for bun runtime javascript.
Note some features I have not tested.

```js
import { Database } from "bun:sqlite";
```
Read from https://github.com/oven-sh/bun#bunsqlite-sqlite3-module

```js

db = new Database("mydb.sqlite");

db.run(
      `CREATE TABLE IF NOT EXISTS user (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        userId TEXT,
        alias TEXT,
        passphrase TEXT,
        email TEXT,
        salt TEXT,
        date TEXT
      )`);
```
Note it follow the sql script to create table. Note they are case sensitive when naming the table.

```js
db.run(`DROP TABLE IF EXISTS user;`);
```
Delete table check.


```js
const stmt = db.query("SELECT * FROM user WHERE alias = ?");
console.log(stmt.get('name'));
```
This get one row. The "?" is input for get alias variable.

```js

const SALT = crypto.randomBytes(16).toString('hex');
const _hash = generateHashPassword(pass,SALT);
db.run(
  "INSERT INTO user (userId, alias, passphrase, salt) VALUES (?, ?, ?, ?)",
  randomUUID(),
  name,
  _hash,
  SALT
);
```
run ("Query SQL data row with string", ...parms)


Note there many ways to add, update, delete and other things.