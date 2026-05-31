# throttlekit-py

Python client for [**ThrottleKit**](https://github.com/AmeyaBorkar/throttlekit) — distributed rate limiting against the **one** Node core, reached through either of two pluggable backends and proven against the **same** golden vectors.

> Installed as **`throttlekit-py`**, imported as **`throttlekit`** (PyPI's `throttlekit` is an unrelated project).

## The one invariant

The whole design rests on it: **exactly one thing computes a `Decision`** — the Node core, directly or as Lua-in-Redis. Neither backend re-implements an algorithm, so there is no second rate limiter to keep in sync and no float-determinism risk. The client transports decisions; it never derives them.

## Two backends

| Backend | Path | Decision computed in | Use it when |
|---|---|---|---|
| `ServiceBackend` | gRPC → [`throttlekit-server`](https://github.com/AmeyaBorkar/throttlekit/tree/main/server) | the service (= the core) | you want the **full** surface (rate · cost · concurrency · unified) and never to touch the raw wire |
| `RedisBackend` | vendored Lua → the **same Redis** a Node fleet uses | Lua-in-Redis (the core's script) | you already run Redis and want one hop, no extra service — `check` only |

## Install

```bash
pip install throttlekit-py            # the gRPC ServiceBackend
pip install "throttlekit-py[redis]"   # + a redis client for the direct RedisBackend
```

## 30 seconds

```python
from throttlekit import ServiceBackend

with ServiceBackend("localhost:50051") as rl:
    d = rl.check("api", api_key)
    if not d.allowed:
        ...  # 429 — retry after d.retry_after_ms
```

A *denial* is a normal `Decision` (`allowed is False`), never an exception; gRPC faults map to `PolicyNotFoundError` / `OperationNotSupportedError` / `ServiceUnavailableError`.

## Guides

| Page | What's in it |
|---|---|
| [Getting Started](Getting-Started) | Install, the two backends, the `Decision` object, errors |
| [The axes](The-Axes) | Every axis from Python: `check` (rate), `debit` (cost), leased two-tier, `admit` (concurrency / unified) |
| [Conformance & development](Conformance-and-Development) | How it stays in lock-step with the core, and how to develop / contribute |

## Status

**Experimental (alpha).** The contract (`throttlekit.proto`, the golden vectors, the extracted Lua) is vendored and checksum-pinned from the frozen `throttlekit` 1.0 core; this client tracks it. The `.proto` is the additive, comfortable contract; the raw Lua wire ships `frozen: false`, so the `RedisBackend` is explicitly experimental and may change with the core's scripts.

## See also

- [throttlekit-py on PyPI](https://pypi.org/project/throttlekit-py/) · [repository](https://github.com/AmeyaBorkar/throttlekit-py)
- [ThrottleKit (the Node core)](https://github.com/AmeyaBorkar/throttlekit) · its [**Polyglot & Python**](https://github.com/AmeyaBorkar/throttlekit/wiki/Polyglot-and-Python) wiki page
- [`throttlekit-server`](https://github.com/AmeyaBorkar/throttlekit/tree/main/server) — the gRPC service the `ServiceBackend` talks to
