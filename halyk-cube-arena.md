# Halyk StudentCTF — Cube Arena

**Competition:** Halyk StudentCTF, November 2026
**Team:** obsessed
**Category:** Misc
**Points:** 1000

## Challenge

A game server exposed an action endpoint that was rate-limited: each
player could only perform the scoring action a fixed number of times
within a time window. The flag required reaching a score that wasn't
achievable within that limit if requests were sent one at a time.

## Approach

Rate limiters are usually implemented as a check-then-increment on a
shared counter: read the current count, compare it to the limit, and
only then write the incremented value back. If that read-check-write
sequence isn't atomic, sending many requests at (almost) the same
instant lets several of them read the counter before any of them
finishes writing it back — so more than the intended number of actions
get accepted before the limit catches up.

I fired the scoring request many times in parallel using `asyncio` and
`aiohttp`/`requests` with a thread pool, rather than sequentially:

```python
import asyncio, aiohttp

async def fire(session, url):
    async with session.post(url) as resp:
        return await resp.text()

async def main(url, n):
    async with aiohttp.ClientSession() as session:
        tasks = [fire(session, url) for _ in range(n)]
        return await asyncio.gather(*tasks)
```

Sending bursts of concurrent requests let the score counter race past
the limit the server intended to enforce, since the limiter's
check-then-increment wasn't synchronized against concurrent requests.
Enough actions landed in the race window to reach the score needed for
the flag.

## Takeaway

Rate limiting (and any other counter-based access control) needs an
atomic increment — or a lock around the check-and-write — or it only
holds under sequential load, not concurrent load. This is the same
class of bug as a TOCTOU (time-of-check to time-of-use) race in other
contexts.
