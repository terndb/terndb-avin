# terndb-avin

A TernDB client for Avin, written in Avin: TernDB's native wire protocol over a Unix-domain socket
or TCP with direct TLS 1.3 (ALPN `terndb`), SCRAM-SHA-256(-PLUS), token and peer authentication, tree, SQL
and prepared requests with typed parameters, the nested columnar result format decoded into values
and derived row types, transactions with savepoints, cancellation and credit, and a connection pool
for servers whose handlers run on many lightweight threads.

The module is **`org.terndb.client`**. Depend on it in `avin.hocon`:

```hocon
dependencies {
  terndb { git = "github.com/terndb/terndb-avin", version = "0.0.2" }
}
```

```avin
import org.terndb.client
import org.terndb.client.{TernConfig, TernError}

data User(id: long, name: string) derives FromRow

main() -> Result[unit, TernError]
  val db = client.connect(TernConfig(socket = Some("/run/terndb.sock"), password = Some("secret")))?
  val users = db.sql("select id, name from users where id > $1", 100)?
  for row in users.rows
    val u = row.decode[User]()?
    println(s"${u.id} ${u.name}")
  db.close()
```

## Connecting

`client.connect(TernConfig(...))` opens a connection and runs the handshake. With `socket` set it
connects to that Unix-domain socket; otherwise to `host:port` (default port 7365) over TLS 1.3,
trusting the machine's authorities and `trustedPem`. `methods` lists the authentication methods
offered, most preferred first: `scram-sha-256-plus` (TLS only: the exchange is bound to the
connection by its RFC 9266 `tls-exporter` channel binding), `scram-sha-256` (each with
`password`), `token` (with `token`) and `peer` (Unix only). The default is
`["scram-sha-256-plus", "scram-sha-256"]`: a password login over TLS is bound to its channel, and
one over a Unix socket, which leaves `-plus` out of what it offers, is plain SCRAM. Over TLS, a
server that answers an offered `-plus` by choosing `scram-sha-256` is refused with `W3002`, unless
`allowDowngrade` is set. `defaults` sets the connection's isolation, durability and timeouts. The
client offers wire 1.2; where a server negotiates 1.0 or 1.1, the SQL text calls fail with `C0010`
before anything is sent.

A TernDB server listens for TLS with
`terndb serve --listen host:port --tls-cert chain.pem --tls-key key.pem`:

```avin
val config = TernConfig(host = "db.example.com", password = Some(pw), trustedPem = Some(pem))
val c = client.connect(config)?
```

## Requests

| Call | Sends |
|---|---|
| `c.execute(envelope, params*)` | `Execute` of a query-tree envelope; the parameters are encoded by the types the envelope declares |
| `c.sql(text, params*)` | `ExecuteSql` (wire 1.2); with parameters, a `PrepareSql` with handle 0 on the same transaction first, whose `Prepared.params` gives the types they are encoded by |
| `c.prepare(envelope)`, `c.prepareSql(text)` | `Prepare` / `PrepareSql` (wire 1.2, txn 0: the newest committed catalog) under a new handle |
| `c.executePrepared(stmt, params*)`, `c.closePrepared(stmt)` | `ExecutePrepared` / `ClosePrepared` |
| `c.begin(options)` then `t.execute`, `t.sql`, `t.prepareSql`, `t.executePrepared`, `t.savepoint`, `t.rollbackTo`, `t.release`, `t.commit`, `t.rollback` | an explicit transaction |
| `c.transaction(t -> ...)` | commits where the body succeeds, rolls back where it fails |
| `c.transactionStatus(txid)` | resolves an unknown commit outcome |
| `c.ping()` | `Ping`, waiting for its `Pong` |
| `c.start(message)` | a `Cursor`: `nextBatch()`, `grant(octets)` for credit, `cancel()` |

A `QueryResult` holds the transaction id and snapshot, the shape digest, the result type, the rows,
one count per parameter tuple, and the commit number of an implicit transaction that wrote.

## Values and rows

Each column arrives as a `TernValue`: `Null`, `Bool`, `Int` (8 to 64-bit and unsigned up to 32),
`BigInteger` (`int128`, `uint64`), `Float`, `Decimal`, `Text`, `Bytes`, the date and time kinds as
the protocol's numbers (so `infinity` stays itself), `Interval`, `Uuid`, `Money`, `Inet`,
`MacAddress`, `Bits`, `DecFloat`, `Record`, `Variant` (a union), `Relation` (a nested bag, list,
array or multirange), `Range`, and `Raw` for a kind this client does not know. `row.get[T](name)`
reads a column as any `FromTern` type, `Option[T]` for a nullable one; `row.decode[T]()` reads a row
into a type that `derives FromRow`, a field's column renamed with `@TernColumn("name")`.

## Errors

Every `TernError` has a stable `code`: the server's (`T1001`, `W2004`, ...) for `Server`, the broken
rule's (`W1001`, `W1007`, `W1008`) for `Protocol`, `W3001`/`W3002` for `Auth`, and `C0001` and up for
the client's own failures (I/O, TLS, a closed connection, a bad parameter or column, the pool).
`retryable` says whether the request had no effect.

## The pool

```avin
val db = TernPool.open(TernConfig(socket = Some(path), password = Some(pw)), maxSize = 8)
val n = db.use(c -> c.sql("select count(*) as n from orders").map(r -> r.rows.length))?
db.ping()?
db.close()
```

A `TernPool` is sendable and shared by every handler. `use(f)` lends a connection; a broken one is
let go. `ping()` is a readiness probe. `close()` refuses new callers and waits for the connections
lent out, and so for the queries in flight on them, to come back.

## Testing

`avin test .` runs the unit tests and the wire golden vectors (vendored under
`tests/vectors/wire` from the TernDB repository, MIT). The live tests run when `TERNDB_BIN` names a
`terndb` executable; each starts its own `terndb serve` on a socket in `TERNDB_TEST_DIR`.

## Not yet

- Compressed batches (`zstd`) are never asked for.
