# CTF Writeups

Writeups from CTF competitions I've participated in as a 2nd-year Information
Security student at AUPET (Almaty University of Power Engineering and
Telecommunications).

## Competitions

- **Datura CTF** (November 2026) — team `lycoris`, Web category
- **Halyk StudentCTF** (November 2026) — team `obsessed`, Misc / Reverse
  Engineering / OSINT

## Writeups

| Challenge | Category | Competition | Summary |
|---|---|---|---|
| [Web Exploitation Chain](datura-web-chain.md) | Web | Datura CTF | Git source disclosure → leaked credential → upload filter bypass → RCE → SUID privesc; plus mass assignment → SSRF, and SQL injection |
| [Cube Arena](halyk-cube-arena.md) | Misc | Halyk StudentCTF | Race condition in a server-side rate limiter |
| [ghostthread](halyk-ghostthread.md) | Reverse Engineering | Halyk StudentCTF | Reversed a custom hash construction and executed a length-extension attack |

## Tools used across these challenges

Python (`requests`, `asyncio`, `socket`/`struct`), `curl`, `ffuf`,
`objdump`, manual Git object inspection, PowerShell/Bash.

## Note

These are educational CTF challenges solved in authorized competition
environments. No real-world systems were targeted.
