# XNYS exchange_calendars adapter

This leaf owns only XNYS trading-session semantics for the bounded P1 domain.
It pins `exchange_calendars==4.13.2` and exposes ISO-string primitives for
session membership, directional date resolution, adjacent sessions, and
inclusive session ranges.

The adapter deliberately exposes no pandas or upstream calendar objects. Its
calendar construction uses fixed `2000-01-01` through `2035-12-31` bounds so
results do not depend on the wall clock. Invalid dates, unsupported directions,
non-session inputs where a session is required, and dates outside that range
fail closed with `ValueError`.

This leaf does not own index membership, security identity, market data,
certification, portfolio logic, execution, or trading. The current PIT runtime
contains no custom session-conversion logic to replace, so integration is
intentionally deferred until a real consumer requires this contract.

Install the exact leaf dependency in an isolated environment and run:

```text
python -m unittest discover -s tests -v
```

## Continuous integration

[`pr-ci.yml`](../../../../.github/workflows/pr-ci.yml) runs the same command on
every pull request that targets `main`. It uses an official GitHub-hosted
Ubuntu runner with Python 3.11 and this leaf's pinned `exchange_calendars`
dependency, holds read-only `contents: read` permissions, reads no secrets,
uses no self-hosted runner, fails the job after 10 minutes, and cancels a
superseded run for the same pull request.

The job passes only when every test passes; a failing test turns the pull
request check red and its log names the failing test method.
