# pgc4d - PostgreSQL client for Deno

## Connecting to a database

Use `connectPg()` which has the following signature:

```ts
import { connectPg } from 'https://deno.land/x/pgc4d/src/mod.ts'

function connectPg(url: string, options?: ConnectPgOptions): Promise<PgConn>
function connectPg(options: ConnectPgOptions): Promise<PgConn>
```

Options are the following:

```ts
export interface ConnectPgOptions {
    transport?: 'tcp' | 'unix',

    /** A literal IP address or host name that can be resolved to an
     * IP address. If not specified, defaults to `127.0.0.1`. */
    hostname?: string

    /** The port to connect to. Defaults to 5432. */
    port?: number

    path?: string,
    
    username?: string

    /** Required for anything but trust auth method. */
    password?: string

    /** Defaults to username */
    database?: string

    /** Only applies to tcp transport. Defaults to 'verify-full'.
     * 'verify-full' requires deno to be run with --unstable.
     * This means pgc4d requires --unstable by default, but hopefully
     * not for long.
     * https://www.postgresql.org/docs/12/libpq-ssl.html#LIBPQ-SSL-SSLMODE-STATEMENTS
     */
    sslMode?: 'disable' | 'verify-full'
    certFile?: string

    connectionParams?: { [name: string]: string | undefined }

    /** Notice received from server.
     *  Default implementation writes to `console.log`. */
    onNotice?: (notice: PgNotice) => Promise<void>

    /** Notification received from server as a result of LISTEN.
     *  Default implementation writes a reminder using `console.warn`. */
    onNotification?: (n: Notification) => Promise<void>

    /** Log debugging messages using `console.log`.
     *  Defaults to false. */
    debug?: boolean
}
```

The recommended pattern to ensure the connection is closed is:


```ts
import { connectPg } from 'https://deno.land/x/pgc4d/src/mod.ts'

const db = await connectPg('postgres://username:password@hostname/database')
try {
    ...
} finally {
    db.close()
}
```

## Querying

Simple query:

```ts
const result = await db.query('SELECT generate_series(1,100)') // result is BufferedQueryResult
for await (const row of result.rows) {
    console.log(row)
}
```

Streaming query:

```ts
const result = await db.queryStreaming('SELECT generate_series(1,100)') // result is StreamingQueryResult
for await (const row of result.rowsIterator) {
    console.log(row)
}
```

Prepared statement:

```ts
const stmt = await db.prepare('SELECT $1 + 100')
const result1 = (await stmt.execute([1])).value
const result2 = (await stmt.execute([2])).value
const result3 = (await stmt.execute([3])).value
```

There is also `stmt.executeStreaming()` to mirror `db.queryStreaming()`.

## Query results

To establish the vocabulary:

```ts
// Column/field values are untyped and depend on PostgreSQL-reported data type
type ColumnValue = any

// Indexed rows are e.g. ['John', 'Doe', 33]
type IndexedRow = ColumnValue[]

// Keyed rows are e.g. {first_name: 'John', last_name: 'Doe', age: 33}
type KeyedRow = { [key: string]: ColumnValue }
```

Both `StreamingQueryResult` and `BufferedQueryResult` expose the following:

```ts
// Metadata about the result columns, available immediately
columns: ColumnMetadata[]

// Completion info contains number of affected rows, available after query completes.
completed: boolean
completionInfo: CompletionInfo | undefined

// Iterators over the result set in various shapes
indexedRowsIterator: AsyncIterableIterator<IndexedRow>
rowsIterator():      AsyncIterableIterator<KeyedRow>
columnIterator():    AsyncIterableIterator<ColumnValue>
```

Additionally, `BufferedQueryResult` exposes a bunch of other accessors that help you get the result in the shape you need:

<table>
    <tr><td></td>                   <th>1 column</th>                               <th>Any number of columns (keyed rows)</th> <th>Any number of columns (indexed rows)</th></tr>
    <tr><th>0-1 rows</th>           <td><code>maybeValue: ColumnValue?</code></td>  <td><code>maybeRow: KeyedRow?</code></td> <td><code>maybeIndexedRow: IndexedRow?</code></td></tr>
    <tr><th>Exactly 1 row</th>      <td><code>value: ColumnValue</code></td>        <td><code>row: KeyedRow</code></td>       <td><code>indexedRow: IndexedRow</code></td></tr>
    <tr><th>Any number of rows</th> <td><code>column: ColumnValue[]</code></td>     <td><code>rows: KeyedRow[]</code></td>    <td><code>indexedRows: IndexedRow[]</code></td></tr>
</table>

If the result set is not of the expected shape, an exception will be thrown.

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
    <tr><td>json</td>               <td>object, array, string, number, boolean</td>     <td>object, array, string, number, boolean</td>           <td>'null'::json is not representable</td></tr>
    <tr><td>jsonb</td>              <td>object, array, string, number, boolean</td>     <td>object, array, string, number, boolean</td>           <td>'null'::json is not representable</td></tr>
    <tr><td>oid</td>                <td>number</td>                                     <td>number</td>                 <td></td></tr>
    <tr><td>text</td>               <td>string</td>                                     <td>string</td>                 <td></td></tr>
    <tr><td>name</td>               <td>string</td>                                     <td>string</td>                 <td></td></tr>
    <tr><td>void</td>               <td>undefined</td>                                  <td>any</td>                    <td></td></tr>
</table>

Arrays of the above types are supported where applicable.

Unsupported types will throw an exception. You can work around this by casting them to a known type, e.g. `$1::text` or `$1::int`. This works for both input parameters as well as output column values.
