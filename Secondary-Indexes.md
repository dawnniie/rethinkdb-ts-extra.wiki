When you're configuring tables, you can also describe and configure the indexes that exist on each table. This is not only powerful for autocomplete and keeping track of your indexes, but we do some extra magic too.

In `getAll` and `between`, we look at the index you're using and the type of the data in your table to infer the exact type that the index expects, and validate your arguments against that. This works for ALL types of rethinkdb secondary indexes, even complicated custom ones. Here's a real example that I use.

```ts
import { extra, table } from 'rethinkdb-ts-extra/future'
import { MetricPoint } from './types'

const r = await extra({
  ...: {
    // in MetricPoint, 'metric_id' is a string and 'interval' & 'collected_at' are numbers
    'metric-points': table<MetricPoint>()({
      metric_id_interval_collected_at: { compound: ['metric_id', 'interval', 'collected_at'] }
    }),
  }
}, ...)

export default r

// In another file...
const points = await r.table('metric-points').between(
  [config.id, 1000 * 60 * 5, time - DAY],
  [config.id, 1000 * 60 * 5, r.maxval],
  { index: 'metric_id_interval_collected_at' }
)('value').run()
```

Because this `.between` query specifies the 'metric_id_interval_collected_at' index, typescript requires that the first two arguments be length-3 tuples with a string and two numbers. Any other arguments would raise an error. How fancy!

Now, let's look at how to configure different secondary indexes.

## Simple Index

```ts
const r = await extra({
  my_db: {
    my_table: table<T>()({
      my_simple_index: {}, // simple index on 'my_simple_index' field
      my_simple_multi_index: { multi: true } // simple multi index on 'my_simple_multi_index' field
    }),
  }
}, ...)
```

## Compound Index

```ts
const r = await extra({
  my_db: {
    my_table: table<T>()({
      // compound index named 'my_compound_index' on two fields, which must be keys in the table's data type
      my_compound_index: { compound: ['a_field', 'another_field'] }
    }),
  }
}, ...)
```

## Custom Index

Custom indexes are kind of neat, because the type of the argument in your lambda function will be set correctly. However, for some reason this breaks when writing your configuration directly in the `extra()` call, so you'll need to put it in a variable and then pass that through. If you know how to fix this, please let me know!

```ts
const config = {
  my_db: {
    my_table: table<T>()({
      // custom index named 'my_custom_index' which will infer to accept boolean values
      my_custom_index: { custom: row => row('name').downcase().ne(row('name')) }
    }),
  }
}

const r = await extra(config, ...)
```

### Multi Custom Index

It's the exact same as above, but also pass `multi: true` like we did with the simple index.

## Other Notes

Some of this typing is tricky, so if you encounter problems, please create an issue with some code to reproduce the error. I have most things ironed out, but I suspect there's still some weirdness hiding, especially in the custom indexes with more complicated expressions.

The `orderBy` function also autocompletes with the indexes you configure. These functions are supported because they're the ones I always find myself using. If there's somewhere else I should be trying to support indexes too, let me know!
