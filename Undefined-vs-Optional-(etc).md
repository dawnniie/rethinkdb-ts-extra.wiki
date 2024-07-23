One caveat of RethinkDB is that it has no undefined type. A value can be `null`, or just not exist in an object at all, but it can't be set to undefined. If you pass undefined in a query, it usually won't do anything (I think in the js package it throws an error, which was really annoying - thankfully rethinkdb-ts doesn't do that).

For this reason, when I'm using TS `exactOptionalPropertyTypes`, I don't type anything in my database types as undefined at all. Just null, optional, or both.

The way to remove a property from an object entirely is, instead of setting it to undefined, to set it to `r.literal()` which resolves to `RDatum`. But rethinkdb-ts previously wouldn't be happy with this, because it doesn't recognise `RDatum` as an allowed type for that property. So, we need something in rethinkdb-ts-extra to solve this.

## Introducing: Empty

