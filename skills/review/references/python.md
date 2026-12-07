# Python

Baseline: ruff recommended rules, mypy strict on new code. Assume Python 3.10 or later unless pinned.

## Correctness
- Mutable default arguments. Late-binding closures in loops. `is` only for `None` and sentinels. Mutating a collection while iterating it.
- Bare `except:` or `except Exception: pass`. Re-raise with `raise ... from err`.
- Resources through `with`.
- In server code, no `time.sleep`, `requests` or sync DB calls inside `async def`. Prefer `asyncio.TaskGroup` (3.11+) over loose `create_task`.
- `requests` / `httpx` calls need `timeout=`.
- `subprocess` with `shell=True` and interpolated input is a BLOCK. `pickle`, or `yaml.load` without `SafeLoader`, on untrusted data is a BLOCK.
- Tests: pytest fixtures, `parametrize`, patch where the name is used, no sleeps.

## Readability and slop
- Public functions untyped in a typed codebase. `Any` contained at the boundary, not spread through the call chain.
- `Optional[...]` on values that are never `None`, followed by `if x is None` checks that can't fire.
- A class with one method and no state where a function does the job. `@staticmethod`-only classes used as namespaces.
- `try/except Exception` that logs and returns a default, so the caller can't tell failure from an empty result.
- Docstrings that repeat the signature. `# type: ignore` or `# noqa` with no reason.
- `isinstance` ladders where the types are already known from annotations.
