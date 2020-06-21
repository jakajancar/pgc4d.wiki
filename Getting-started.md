## Connecting to a database

Use [`connectPg()`](https://doc.deno.land/https/raw.githubusercontent.com/jakajancar/pgc4d/master/src/mod.ts#connectPg) by providing a URL:

```ts
import { connectPg } from 'https://deno.land/x/pgc4d/src/mod.ts'

const db = await connectPg('postgres://username:password@hostname/database')
```

... or individual configuration options:

```ts
const db = await connectPg({
    hostname: 'hostname',
    username: 'username',
    password: 'password',
    database: 'database',
})
```

For a full list of options, see [`ConnectPgOptions`](https://doc.deno.land/https/raw.githubusercontent.com/jakajancar/pgc4d/master/src/mod.ts#ConnectPgOptions).

The recommended pattern to ensure the connection is closed is to use `try..finally`:

```ts
const db = await connectPg(...)
try {
    ...
} finally {
    db.close()
}
```

## Querying

### Simple queries

```ts
const result = await db.query('SELECT generate_series(1,100)')
for await (const row of result.rows) {
    console.log(row)
}
```

`result` is an instance of [`BufferedQueryResult`][BQR].

### Streaming queries

```ts
const result = await db.queryStreaming('SELECT generate_series(1,100)')
for await (const row of result.rowsIterator) {
    console.log(row)
}
```

`result` is an instance of [`StreamingQueryResult`][SQR].

### Prepared statements

```ts
const stmt = await db.prepare('SELECT $1 + 100')
const result1 = (await stmt.execute([1])).value
const result2 = (await stmt.execute([2])).value
const result3 = (await stmt.execute([3])).value
```

There is also `stmt.executeStreaming()` to mirror `db.queryStreaming()`.

## Query results

[`BufferedQueryResult`][BQR] provides a set of accessors that help you get the result in the shape you need:

<table style="white-space: nowrap">
    <tr><td></td>                   <th>1 column</th>                               <th>Any number of columns<br>(keyed rows)</th> <th>Any number of columns<br>(indexed rows)</th></tr>
    <tr><th>0-1 rows</th>           <td><code>maybeValue: ColumnValue?</code></td>  <td><code>maybeRow: KeyedRow?</code></td> <td><code>maybeIndexedRow: IndexedRow?</code></td></tr>
    <tr><th>Exactly 1 row</th>      <td><code>value: ColumnValue</code></td>        <td><code>row: KeyedRow</code></td>       <td><code>indexedRow: IndexedRow</code></td></tr>
    <tr><th>Any number of rows</th> <td><code>column: ColumnValue[]</code></td>     <td><code>rows: KeyedRow[]</code></td>    <td><code>indexedRows: IndexedRow[]</code></td></tr>
</table>

`KeyedRow` are rows in the shape of JavaScript objects with column names as keys:

```ts
{ first_name: 'John', last_name: 'Doe', age: 33 }
```
`IndexedRow` are rows in the shape of JavaScript arrays, without column names:

```ts
[ 'John', 'Doe', 33 ]
```

If the result set is not of the expected shape (number of rows and columns), an exception will be thrown.

Additionally Both [`StreamingQueryResult`][SQR] and [`BufferedQueryResult`][BQR] expose iterators:

  * `indexedRowsIterator: AsyncIterableIterator<IndexedRow>`
  * `rowsIterator:        AsyncIterableIterator<KeyedRow>`
  * `columnIterator:      AsyncIterableIterator<ColumnValue>`

In the case of the streaming response, the rows may only be iterated over once.

## Data types

<table>
    <tr><th>PostgreSQL type</th>    <th>Output</th>                                     <th>Accepted inputs</th>                 <th>Comment</th></tr>
    <tr><td>boolean</td>            <td>boolean</td>                                    <td>boolean</td>                <td></td></tr>
    <tr><td>int2</td>               <td>number</td>                                     <td>number</td>                 <td></td></tr>
    <tr><td>int4</td>               <td>number</td>                                     <td>number</td>                 <td></td></tr>
    <tr><td>int8</td>               <td>bigint</td>                                     <td>bigint, number</td>         <td></td></tr>
    <tr><td>float4</td>             <td>number</td>                                     <td>number</td>                 <td></td></tr>
    <tr><td>float8</td>             <td>number</td>                                     <td>number</td>                 <td></td></tr>
    <tr><td>bytea</td>              <td>UInt8Array</td>                                 <td>UInt8Array</td>             <td></td></tr>
    <tr><td>timestamp</td>          <td>Date</td>                                       <td>Date</td>                   <td></td></tr>
    <tr><td>timestamptz</td>        <td>Date</td>                                       <td>Date</td>                   <td></td></tr>
    <tr><td>date</td>               <td>string (<code>yyyy-MM-dd</code>)</td>           <td>string (<code>yyyy-MM-dd</code>)</td>                   <td></td></tr>
    <tr><td>json</td>               <td>object, array, string, number, boolean</td>     <td>object, array, string, number, boolean</td>           <td>'null'::json is not representable</td></tr>
    <tr><td>jsonb</td>              <td>object, array, string, number, boolean</td>     <td>object, array, string, number, boolean</td>           <td>'null'::json is not representable</td></tr>
    <tr><td>oid</td>                <td>number</td>                                     <td>number</td>                 <td></td></tr>
    <tr><td>text</td>               <td>string</td>                                     <td>string</td>                 <td></td></tr>
    <tr><td>name</td>               <td>string</td>                                     <td>string</td>                 <td></td></tr>
    <tr><td>void</td>               <td>undefined</td>                                  <td>any</td>                    <td></td></tr>
</table>

Arrays of the above types are supported where applicable.

Unsupported types will throw an exception. You can work around this by casting them to a known type, e.g. `$1::text` or `$1::int`. This works for both input parameters as well as output column values.

[BQR]: https://doc.deno.land/https/raw.githubusercontent.com/jakajancar/pgc4d/master/src/mod.ts#BufferedQueryResult
[SQR]: https://doc.deno.land/https/raw.githubusercontent.com/jakajancar/pgc4d/master/src/mod.ts#StreamingQueryResult
