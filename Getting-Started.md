> Note: this documentation applies to the 'future' version of rethinkdb-ts-extra, currently available and in development under the `/future` import path. Import statements in code snippets don't show this, but you'll need to add the `/future` suffix unless version 0.3.

This library is designed to be an almost drop-in replacement for `rethinkdb-ts`. The only difference is that the `r` object is not exported, because we need to attach some types to it before we can re-export and use it throughout your project.

All you really need to do is call the exported `extra` function, and this will return a Promise with the `r` object, which you can use however you normally would - it's completely backwards compatible. The first argument is required, but you can pass an empty object.

```ts
import { extra, table } from 'rethinkdb-ts-extra'

const r = await extra({})
await r.connect() // or .connectPool(), however you would with rethinkdb-ts

export default r
```

You can then import this file to access rethinkdb everywhere in your project. From here, you can start looking at and trying the additional features that rethinkdb-ts-extra offers.

## Instant Table Types

Specifying the types for data in tables is already kind of supported in rethinkdb-ts if you pass a generic type to `table<T>('my_table')`. But what if we could do that automatically with some centralised configuration? This is the original and main purpose of rethinkdb-ts-extra.

```ts
import type { User, Post } from './types'
import { extra } from 'rethinkdb-ts-extra'

const r = await extra({
  my_database: {
    users: table<User>()({}),
    posts: table<Post>()({})
  }
})

await r.connect()

const user = await r.db('my_database').table('users').get('some-user-id').run()
console.log(user) // type: User | null - it's like magic!
```

The first argument of the `extra` function is to pass your 'configs' - this is an object representing your structure of databases and tables within rethinkdb, and the type of the data within that table. The first level of the object is the databases, each mapped to another object with the tables in that database, and each table mapped in turn to a call to the exported `table` function.

The `table` function takes a single generic type `T`, which should fully encompass any type of data that will be stored in the table. The only constraint to this type is that it must have an `id` field, typed to any of the types that rethinkdb allows for primary keys (string, number, boolean, or an array of those).

> By the way: the `table` function takes a single optional argument, but this isn't used yet, and is a placeholder for passing the table options in the future. For now, you can just call the function with no arguments.

Thanks to some quirky typing necessities, `table<T>()` actually returns another function that you need to call as well. This results in an odd sort of double-call, but I haven't been able to figure out any other way to make it work otherwise. This second function is for describing indexes, which I'll explain in the next section, but if you have none of those you can just pass an empty object.

When a table is configured this way, we actually return an 'extra' version of the `RTable` type, called `RTableExtra`. There are multiple of these 'extra' types building on top of what rethinkdb-ts already provides, and they give some general improvements as well as fixing a few bugs I've run into in the original typings.

## An Alternative Syntax

In case you find `.db().table()` to be tedious to write out over and over again, I added a slightly more compact syntax.

```ts
r.$('my_database', 'my_table')
```

This works in the exact same way, and both versions can have the database omitted to target the default database (all correctly typed, of course).

> By the way: if you need to change your default database, you can update the typings to match by passing the database name as the second argument to the `extra` function.

## Auto Connection (and URLs)

If you're obsessed with saving lines, we can start your rethinkdb connection in the `extra` function for you. The second argument of the `extra` function will accept an object of connection options, which will be validated and then passed to `r.connectPool`. You can also just pass `true`, which will default the options to connect to `localhost:28015`. These options are the same as the usual `r.connect`/`r.connectPool` options, but with an extra one, `url` - this accepts a connection URL string, which is formatted almost identically to PostgreSQL.

```
[rethinkdb:]//[user[:password]@][host][:port][/db]
```

This is mostly useful to do the following:

```ts
const r = await extra({
  ...
}, {
  url: process.env.RETHINKDB_URL
})
```

Once the promise resolves, you can be content knowing you're all ready and connected. If you'd like to use a connection URL outside of the `extra` function call (ie initialising the connection later in your code), you can pass these exact same options to the function `r.extra.connect`.

> Note: if you're already using the second argument of `extra` to pass a different default db option, you can just pass this inside the connection options as 'db' (like normal) and it will still be inferred correctly.

## Bonus: Explicit Resource Management!

```ts
import { extra, table } from 'rethinkdb-ts-extra'

type User = {
  id: string,
  username: string
}

await using r = await extra({
  mydb: {
    users: table<User>()({})
  }
}, {
  url: process.argv[2],
  db: 'mydb'
})

await r.table('users').update(user => ({ username: user('username').downcase() })).run()
```

And it cleanly disconnects rethinkdb once it's done! That's all just a bit fancy, innit?

## Read On...

- Strictly typed indexes are really really cool: [Secondary Indexes](https://github.com/dawnniie/rethinkdb-ts-extra/wiki/Secondary-Indexes)
- If we're writing all this configuration, why don't we automatically update the structures too? [Structure Sync](https://github.com/dawnniie/rethinkdb-ts-extra/wiki/Structure-Sync)
- But how do we deal with optional vs undefined properties? [Undefined vs Optional (etc)](https://github.com/dawnniie/rethinkdb-ts-extra/wiki/Undefined-vs-Optional-(etc))