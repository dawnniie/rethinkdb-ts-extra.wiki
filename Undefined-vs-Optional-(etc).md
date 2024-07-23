One caveat of RethinkDB is that it has no undefined type. A value can be `null`, or just not exist in an object at all, but it can't be set to undefined. If you pass undefined in a query, it usually won't do anything (I think in the js package it throws an error, which was really annoying - thankfully rethinkdb-ts doesn't do that).

For this reason, when I'm using TS `exactOptionalPropertyTypes`, I don't type anything in my database types as undefined at all. Just null, optional, or both.

The way to remove a property from an object entirely is, instead of setting it to undefined, to set it to `r.literal()` which resolves to `RDatum`. But rethinkdb-ts previously wouldn't be happy with this, because it doesn't recognise `RDatum` as an allowed type for that property. So, we need something in rethinkdb-ts-extra to solve this.

## Solution: Empty Type

We have a distinct type called `Empty`, and overwrite `r.literal()` to return `Empty` (note that `r.literal<T>(v: T): RDatum<T>` still works, it only returns `Empty` when you pass no arguments).

We then do some tricky type transformation in the `update` method. First, we do a deep type replacement so that any optional values also accept the `Empty` type in a union, and then we make all object properties optional (because it's a deep partial). Here's a basic illustration of this.

```ts
type Before = {
  a: string,
  b?: number | undefined
}

type After = {
  a?: string | undefined,
  b?: number | Empty | undefined
}
```

This way, any optional properties can be set to `r.literal()` which will remove them with correct typing. Setting anything to undefined will still do nothing, as the behaviours themselves don't change, just the types.

## 'Previous' Types

If you're writing queries to migrate data with `update` or `replace`, you might find yourself with a problem where the old data has additional properties that need to be referenced in the update, but aren't present in the new data type. To support this pattern, both of these methods (when used with a mapping function) support a 'Previous' generic type to describe how the old data looks.

```ts
type MyTableData = {
  a: string
}

type MyTableDataOld = MyTableData & {
  b: string
}

// assume that my_table has data typed 'MyTableData'
await r.table('my_table').update<MyTableDataOld>(row => ({ a: row('b'), b: r.literal() }))
```

This works just fine now. The `row` argument allows you to refer to any properties in the old type, but you'll be required to set these values to `r.literal()` (ie remove them) in the data you return.


