# steady

**Zero-dependency resilience for Python.**

Retries, circuit breakers, timeouts, fallbacks, and bulkheads — clean, typed, and works with both sync and async code.

```bash
pip install steady
```

## Why steady?

Most Python projects eventually need to call something unreliable: an HTTP API, a database, an LLM, a message queue. The usual response is a messy mix of `try/except`, `time.sleep`, and ad-hoc counters.

`steady` gives you the standard resilience patterns in one small, dependency-free library:

| Pattern          | Purpose                                      |
|------------------|----------------------------------------------|
| **Retry**        | Try again with exponential backoff + jitter  |
| **Timeout**      | Fail fast when something takes too long      |
| **Circuit breaker** | Stop calling a service that is clearly down |
| **Fallback**     | Return a safe default when everything fails  |
| **Bulkhead**     | Limit concurrent calls so one slow dependency cannot exhaust your workers |

All patterns work with plain functions and with `async def`. You can use them individually or compose them into a pipeline.

## Quick start

### Decorator

```python
from steady import steady, RetryConfig, TimeoutConfig, CircuitBreakerConfig, FallbackConfig

@steady(
    retry=RetryConfig(max_attempts=5, min_delay=0.1),
    timeout=TimeoutConfig(seconds=10),
    circuit_breaker=CircuitBreakerConfig(failure_threshold=5),
    fallback=FallbackConfig(handler=lambda e: {"status": "degraded"}),
)
def fetch_user(user_id: str) -> dict:
    # your real call here
    ...
```

The same decorator works for async functions:

```python
@steady(retry=RetryConfig(max_attempts=3))
async def fetch_user_async(user_id: str) -> dict:
    ...
```

### Pipeline (functional style)

```python
from steady import ResiliencePipeline, RetryConfig, TimeoutConfig, FallbackConfig

pipeline = (
    ResiliencePipeline()
    .with_retry(RetryConfig(max_attempts=4))
    .with_timeout(TimeoutConfig(seconds=5))
    .with_fallback(FallbackConfig(handler=None))
)

result = pipeline.call(fetch_user, "42")
# or
result = await pipeline.async_call(fetch_user_async, "42")
```

### Individual building blocks

```python
from steady import retry, RetryConfig, CircuitBreaker, CircuitBreakerConfig

# One-shot retry
data = retry(load_data, config=RetryConfig(max_attempts=3))

# Circuit breaker
cb = CircuitBreaker(config=CircuitBreakerConfig(failure_threshold=5, name="payments"))
cb.call(charge_card, amount=10.0)
```

## Configuration reference

### RetryConfig

```python
RetryConfig(
    max_attempts=3,          # total tries (including the first)
    min_delay=0.1,           # initial delay in seconds
    max_delay=30.0,          # cap on delay
    multiplier=2.0,          # exponential factor
    jitter=True,             # full jitter (recommended)
    retry_on=Exception,      # which exceptions trigger a retry
    give_up=None,            # optional callable(exc) -> bool to stop early
)
```

### CircuitBreakerConfig

```python
CircuitBreakerConfig(
    failure_threshold=5,     # consecutive failures before opening
    recovery_timeout=30.0,   # seconds in OPEN before HALF_OPEN
    success_threshold=1,     # successes in HALF_OPEN needed to close
    name=None,               # optional label for errors / metrics
    exclude=(),              # exceptions that do not count as failures
)
```

### TimeoutConfig

```python
TimeoutConfig(seconds=10.0)
```

### BulkheadConfig

```python
BulkheadConfig(
    max_concurrent=10,       # max in-flight calls
    max_wait=0.0,            # seconds to wait for a slot (0 = fail immediately)
    name=None,
)
```

### FallbackConfig

```python
FallbackConfig(
    handler=lambda exc: default_value,   # or a plain value
    exceptions=Exception,                # which exceptions trigger fallback
)
```

## Design notes

- **Zero runtime dependencies** — only the standard library.
- **Python 3.10+** with full type annotations.
- **Sync and async** first-class.
- **Composable** — use one pattern or many; order is bulkhead → circuit → timeout → retry, with fallback as the outermost safety net.
- **Thread-safe** circuit breaker and bulkhead for typical synchronous use.

## Installation

```bash
pip install steady
# or
uv add steady
```

For development:

```bash
git clone https://github.com/raresmihaipop1-lab/steady.git
cd steady
pip install -e ".[dev]"
pytest
```

## License

MIT
