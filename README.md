# redis

A [Redis](https://redis.io/) client for [qiq](https://qiq-lang.com/), written in qiq on top of `std/net`. It speaks the Redis protocol itself, so it needs no C library, and it works with Valkey and other servers that speak RESP2.

```qiq
import Redis from "github.com/qiq-dev/redis";

Redis redis = Redis::connect("redis://localhost:6379");
redis->set("greeting", "hello", ex: 60);
print(redis->get("greeting"));          // hello
print(redis->incr("visits"));           // 1, 2, 3, ...
```

## Install

```sh
qiq get github.com/qiq-dev/redis
```

## Connecting

```qiq
Redis redis = Redis::connect("redis://:password@cache.internal:6379/2", poolSize: 20, timeout: 5);
```

| URL | Meaning |
| --- | --- |
| `redis://localhost:6379` | The default |
| `redis://:password@host:6379` | With a password (`AUTH password`) |
| `redis://user:password@host` | With an ACL user (`AUTH user password`) |
| `redis://host/2` | Database 2 |
| `rediss://host:6380` | Over TLS, checking the server's certificate |

A `Redis` is a pool of connections that tasks share safely. Each command takes a connection that isn't in use, opens a new one if fewer than `poolSize` are open, or waits for one to be free. `timeout` is how many seconds each connect, read, and write may wait. `connect` opens the first connection straight away, so a wrong address or password throws there rather than at the first command.

Call `close()` when you're done with it.

## Commands

The common commands have methods that take and return qiq types:

```qiq
redis->hsetMap("user:1", {"name" => "Ada", "born" => "1815"});
map[string, string] user = redis->hgetAll("user:1");

redis->rpush("queue", "a", "b", "c");
string[] items = redis->lrange("queue", 0, -1);

redis->zadd("scores", 98.5, "ada");
?double score = redis->zscore("scores", "ada");    // null when the member isn't there

foreach (redis->scan("session:*") as key) {
    redis->expire(key, 3600);
}
```

Missing values are `null`. `get` of a key that doesn't exist returns null, and so do `hget` and `lpop` with nothing to give. Methods that may find no number return `?int` or `?double`.

| Area | Methods |
| --- | --- |
| Strings | `get` `set` (with `ex`, `px`, `nx`, `xx`, `keepTtl`) `getBytes` `setBytes` `mget` `mset` `getDel` `incr` `incrBy` `incrByFloat` `decr` `decrBy` `append` `strlen` |
| Keys | `del` `unlink` `exists` `expire` `pexpire` `expireAt` `ttl` `pttl` `persist` `type` `rename` `renameNx` `keys` `scan` |
| Hashes | `hget` `hset` `hsetMap` `hsetNx` `hmget` `hgetAll` `hdel` `hexists` `hincrBy` `hincrByFloat` `hkeys` `hvals` `hlen` |
| Lists | `lpush` `rpush` `lpop` `rpop` `lrange` `llen` `lindex` `lset` `lrem` `ltrim` `blpop` `brpop` |
| Sets | `sadd` `srem` `smembers` `sismember` `scard` `spop` `sinter` `sunion` `sdiff` |
| Sorted sets | `zadd` `zaddMap` `zscore` `zincrBy` `zrem` `zcard` `zcount` `zrank` `zrevrank` `zrange` `zrevrange` `zrangeWithScores` `zrevrangeWithScores` `zrangeByScore` |
| Scripts | `eval` `evalSha` `scriptLoad` |
| Server | `ping` `echo` `dbSize` `flushDb` `info` `publish` |

You can send any other command with `command`, which returns the raw `Reply`:

```qiq
Reply reply = redis->command("OBJECT", "ENCODING", "greeting");
print(reply->asString());               // embstr
print(reply);                           // "embstr", as redis-cli shows it
```

To read a `Reply`, use the method for the type you expect: `asString()`, `asInt()`, `asIntOrNull()`, `asDouble()`, `asDoubleOrNull()`, `asBool()`, `asBytes()`, `asArray()`, `asStrings()`, or `asMap()` (for name/value replies such as `HGETALL` and `CONFIG GET`). A reply that can't be read that way throws `RedisException`. `type()` gives its `ReplyType`, and `isNull()` and `isError()` check for those two cases.

### Binary values

qiq strings are UTF-8 text and can't contain a 0 byte. To store binary data, use `setBytes` and `getBytes`, or `commandBytes` for any command:

```qiq
redis->setBytes("thumbnail", file_get_bytes("thumb.png"));
byte[] image = redis->getBytes("thumbnail");
```

## Errors

If Redis replies with an error, the call throws `RedisException`. Its `kind()` is the first word of the error, such as `WRONGTYPE`, `NOAUTH`, or `NOSCRIPT`:

```qiq
try {
    redis->evalSha(sha, ["key"]);
} catch (RedisException e) {
    if (e->kind() != "NOSCRIPT") {
        throw e;
    }
    redis->eval(script, ["key"]);
}
```

A connection that can't be made, or that drops, throws `NetworkException`. That connection is then closed rather than reused, and the next command opens a new one. Commands aren't retried, because a command whose reply was lost may still have run.

## Pipelines

A pipeline sends several commands in one write and then reads all their replies, which saves a round trip per command. `command` returns a `Reply` straight away, and you can read it once `exec()` has run:

```qiq
Pipeline pipe = redis->pipeline();
Reply visits = pipe->command("INCR", "visits");
pipe->command("EXPIRE", "visits", "3600");
pipe->exec();
print(visits->asInt());
```

An error reply in a pipeline doesn't throw. Check `isError()`, or read the reply, which throws at that point.

## Transactions

`multi()` gives a pipeline that runs as a transaction (`MULTI` … `EXEC`): its commands run together, with no other client's commands in between.

```qiq
Pipeline tx = redis->multi();
tx->command("DECRBY", "stock:42", "1");
tx->command("RPUSH", "orders", "42");
tx->exec();
```

For optimistic locking with `WATCH`, take a connection of your own from the pool with `connection()`, so the watch and the transaction run on the same connection. `exec()` returns null, and runs nothing, if a watched key changed in the meantime:

```qiq
Connection c = redis->connection();
try {
    while (true) {
        c->watch("balance");
        int balance = to_int(c->get("balance") ?? "0");
        Pipeline tx = c->multi();
        tx->command("SET", "balance", to_string(balance + 10));
        if (tx->exec() != null) {
            break;
        }
    }
} finally {
    c->close();                         // back to the pool
}
```

A `Connection` has the same command methods as `Redis`.

## Blocking commands

`blpop` and `brpop` wait up to `timeout` seconds (0 means forever) for an element. They return `[key, element]`, or null if the time runs out. The wait may be longer than the client's `timeout`: the connection waits longer for that one reply. While it waits, it's busy, so give the pool enough connections for your blocking calls as well as your other commands:

```qiq
while (true) {
    string[] job = redis->blpop(0.0, "jobs:high", "jobs:low");
    handle(job[1]);
}
```

## Pub/sub

`subscribe` and `psubscribe` open a connection of their own for listening. `foreach` gives each `Message` in turn, and ends once nothing is subscribed:

```qiq
Subscription news = redis->subscribe("news", "alerts");
foreach (news as message) {
    print(message->channel, message->payload());
    if (message->payload() == "shutdown") {
        news->unsubscribe();            // from every channel: the loop ends
    }
}
news->close();
```

A `Message` has `channel`, `pattern` (the pattern that matched, for `psubscribe`, otherwise null), `payload()`, and `payloadBytes()`. While listening, you can change what it listens to with `subscribe`, `unsubscribe`, `psubscribe`, and `punsubscribe`. `receive()` reads one message at a time, and returns null once nothing is subscribed. `receive(timeout)` waits at most `timeout` seconds, and returns null if no message arrives in that time. The subscription keeps working afterwards, so a loop can do other work between messages:

```qiq
while (running) {
    Message message = news->receive(5);
    if (message != null) {
        handle(message);
    }
}
``` To publish, call `redis->publish(channel, message)` on the client.

## Running the tests

```sh
qiq test
```

The tests that need a server use `REDIS_URL` (by default `redis://localhost:6379`) and are skipped when it can't be reached. They only touch keys that start with `qiqtest:`, and delete them afterwards.

## License

MIT
