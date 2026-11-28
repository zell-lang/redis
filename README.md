# redis

Redis client for Zell, in Zell (no C): RESP2/RESP3, a connection pool,
pipelines and MULTI/EXEC transactions with WATCH, Pub/Sub, Lua scripts,
Redis Cluster (MOVED/ASK, slot map reloads), Sentinel failover, replica
reads, TLS.

```toml
[dependencies]
redis = { git = "github.com/zell-lang/redis" }
```

```zell
import redis

async func main() void! {
    var c = redis.NewClient(redis.Options{Addr: "localhost:6379"})
    defer c.Close()
    await c.Set("greeting", "hello", 0)?
    var v = try await c.Get("missing") catch err {
        if errors.Is(err, redis.Nil) { "" } else { return err }
    }
    println(v)
}
```

## Status

Moved from the zell stdlib (`data.redis`): the namespace is now `redis`;
`Nil`, `ErrClosed`, `ErrTxFailed`, `ErrPoolTimeout` and `ErrCrossSlot` are
package variables (still `errors.Is` sentinels); CRC16 and the byte helpers
that came from the runtime are Zell (`src/redis_rt.zl`); pipelines and
subscriptions wait on `task.Event`, short sections use `task.SpinLock`
(zell master after 0.2.1). `zell test` runs the RESP codec, a mock-server
suite, the Cluster/Sentinel topology suite and the example; `tests/real/`
runs against a real server. On Windows the topology suite's "no sentinel"
line is flaky (a refused connect takes about 2 s there; zell-lang/zell#9).

## License

MIT
