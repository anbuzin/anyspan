# anyspan

Spans, events, sinks, and adapters for Python 3.11+.

```sh
pip install anyspan
```

## Pick one world

`anyspan` is async. `anyspan.sync` is blocking, with the same names.
Pick one world; mixing is a type error or a `TypeError`.
Each world has its own spans, registry, sinks, and current span.
Only records, IDs, the clock, and parent metadata are shared.

```python
import anyspan as telemetry
from anyspan.utils.console import ConsoleAdapter

telemetry.register(ConsoleAdapter())
async with telemetry.span("search") as span:
    span.set_attrs(query="hello")
    span.add_event("results_ready", count=3)
    await span.push()
```

```python
from anyspan import sync as telemetry
from anyspan.sync.utils.console import ConsoleAdapter

telemetry.register(ConsoleAdapter())
with telemetry.span("search") as span:
    span.set_attrs(query="hello")
    span.add_event("results_ready", count=3)
    span.push()
```

A span opened inside the other world's span inherits only its parent metadata;
`current_span()` still returns only the current span of its own world.

## Move stored spans as data

```python
from anyspan import sync

stored = async_span.model_dump()
restored = sync.Span.model_validate(stored)
restored.push()
sync.push_all([stored])
```

## Write an adapter

Use an async generator in the async world and a generator in the blocking world.
Register the decorated function or an instance of a decorated generator class.

```python
@telemetry.adapter
async def vendor(span):  # use `def vendor(span)` in the blocking world
    while (event := (yield)) is not None:
        print(event.name)
    print(span.name, span.ended_at)

telemetry.register(vendor)
```

For OpenTelemetry, install `pip install 'anyspan[otel]'` and register
`anyspan.otel.OtelAdapter()` or `anyspan.sync.otel.OtelAdapter()`
from the matching world. Console and OTel adapters retain their subclass hooks.
