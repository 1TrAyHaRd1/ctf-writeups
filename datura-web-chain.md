# Datura CTF — Web Exploitation Chain

**Competition:** Datura CTF, November 2026
**Team:** lycoris
**Category:** Web

Three related web challenges from the same competition, chained together
below by vulnerability class.

---

## 1. Public Portal — Git disclosure → leaked credential → upload bypass → RCE → SUID privesc

**Target:** a company holding portal with an employee login form.

### Recon

Directory discovery turned up an open `/admin/` path and an exposed `.git`
directory on the web root — the repository had never been removed from the
deployed site.

### Source disclosure via exposed `.git`

A `.git` folder reachable over HTTP means the full repository history is
downloadable object-by-object. I wrote a small Python script to walk the
`.git/objects` tree, pull each object via HTTP, and decompress it (zlib),
reconstructing the working tree without needing `git clone` support on the
server.

```python
import requests, zlib, os

BASE = "http://target/.git/"

def fetch_object(sha):
    path = f"objects/{sha[:2]}/{sha[2:]}"
    r = requests.get(BASE + path)
    r.raise_for_status()
    return zlib.decompress(r.content)
```

Walking the commit → tree → blob graph this way recovered the full
application source.

### Leaked credential

Reading the recovered source, the admin panel's login handler contained a
hardcoded administrator password left in a code comment — a leftover from
development that was never removed before deployment.

### Upload filter bypass → RCE

The admin panel exposed a file upload feature intended for document
attachments. It blocked `.php` by extension, but not `.phtml`, which most
default Apache/PHP configurations still execute as PHP. Uploading a
`.phtml` web shell and requesting it directly from the uploads directory
got command execution on the server.

### Privilege escalation

Enumerating `sudo -l` and SUID binaries turned up a SUID-root binary that
shelled out to another program by name rather than by absolute path. Placing
a malicious binary of the same name earlier in `$PATH` and invoking the
SUID binary got root, from which the flag was readable.

**Chain:** `.git` disclosure → recovered source → hardcoded credential →
admin access → extension-filter bypass → RCE → `$PATH` hijack on a SUID
binary → root.

---

## 2. Volt Park — Mass assignment → SSRF

**Target:** a monitoring dashboard for EV charging stations, with a
self-registration flow that granted a low-privilege "host" role by default.

### Mass assignment

The profile-update endpoint accepted a JSON body that included a `role`
field:

```
POST /api/me
{"role": "operator"}
```

The backend trusted whatever fields the client sent and wrote them
directly onto the user record, rather than restricting which fields a
self-service endpoint may update. Sending that body silently upgraded my
account from `host` to `operator`.

### SSRF via an internal diagnostics feature

The `operator` role unlocked a network diagnostics tool intended for
pinging charging-station hardware on the internal network. The tool took
a target address as user input and fetched it server-side with no
restriction on the destination. Pointing it at an internal flag-service
address made the server fetch that address on my behalf and return the
response — a classic server-side request forgery, reached only because
the mass-assignment bug unlocked the feature that exposed it.

---

## 3. SolarGrid — SQL injection

**Target:** a public monitoring site for solar generation stations, with a
search form.

### Injection

The search endpoint concatenated user input directly into a SQL query
against a SQLite backend. A UNION-based injection let me pull data from
tables outside the intended query:

```
' UNION SELECT username, token, NULL FROM users--
```

This returned an administrator authentication token from the `users`
table. Using that token against the same SSRF-reachable diagnostics path
described above (shared backend infrastructure across the challenge set)
retrieved the flag.

---

## Takeaways

- Build artifacts (`.git`, backup files) left on production web roots are
  a recurring, high-impact misconfiguration — always worth checking first.
- Extension-based upload filters need an explicit allowlist, not a
  denylist; alternate executable extensions are a common bypass.
- Mass assignment on self-service endpoints is still common where request
  bodies are deserialized straight onto a model without field restrictions.
- SSRF often hides behind a feature that looks like "just a ping tool" —
  any server-side fetch of a user-supplied address needs to be scoped.
