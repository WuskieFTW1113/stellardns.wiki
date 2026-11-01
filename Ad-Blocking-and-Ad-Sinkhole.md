# Ad Blocking and the Sinkhole

Two separate questions, often confused:

1. **Does the name get blocked?** Blocklists, allowlist, categories, pause.
2. **What does a blocked client see?** `blockedResponse` — four modes, different trade-offs.

This page covers both, and then the part most projects leave out: what the sinkhole cannot do.

## Blocklists

Any of these formats, mixed freely:

```
# hosts file
0.0.0.0 ads.example.com

# domain per line
ads.example.com

# Adblock-style
||ads.example.com^
```

Add them in the console's Blocking tab (one URL per line) or in `blocklists`. Refresh runs
every `blocklistRefreshHours` (24 by default), and a failed refresh keeps the previous set
rather than emptying your blocking.

### Allowlist, pause, and "why"

- **Allowlist** (`blockAllowlist`) overrides every list for a domain *and its subdomains*.
  One-click from the query log. It does not edit the downloaded list, so a refresh can't
  undo it.
- **Pause** stops blocking for a bounded time (up to 7 days). Useful when a site breaks and you
  need to know whether blocking is the cause.
- **Why** answers "why is this blocked?" for a single domain, including which rule matched, or
  which of the four reasons applied instead:

```sh
curl -s -H "x-api-token: $TOKEN" \
  'http://127.0.0.1:5380/api/blocking/why?domain=ads.example.com'
```

## Response modes

| Mode | Answer | What the client sees | Use when |
|---|---|---|---|
| `nxdomain` | NXDOMAIN | "This domain does not exist" | Default. Fastest, smallest, most cacheable |
| `zeroip` | `0.0.0.0` / `::` | A connection refused instantly | The client handles null routes gracefully |
| `sinkhole` | A real address on your LAN | A connection that hangs or resets | You want blocking to look like an ordinary network |
| `blockpage` | An address serving HTTP 200 | A page explaining the block | You want the user to know *why* |

### Why `sinkhole` is the interesting one

Blocklist detectors — the scripts sites run to notice you're blocking their ads — mostly ask
"did DNS fail?" NXDOMAIN and `0.0.0.0` both answer yes, loudly. `sinkhole` answers with an
address that belongs to your own network, so the response is indistinguishable from any other
LAN host from the client's point of view.

The address is **discovered, not configured**. At boot the resolver reads the default route,
probes candidate addresses on it, and picks one that answers. `sinkholeIP` exists to override
that, and `sinkholeIPv6` for the v6 side.

When sinkhole mode is active the resolver also runs a stub HTTP server on port 80 so the
connection completes rather than timing out. It echoes CORS headers, so an XHR that expects a
response gets one instead of hanging until it gives up. That's what makes the mode behave like
a network rather than a black hole.

### What each mode costs you

- `nxdomain` is the most cache-friendly and the most obvious.
- `zeroip` sometimes leaks into client diagnostics as "0.0.0.0" and confuses users.
- `sinkhole` needs port 80 free on the resolver host, and a LAN address that isn't already
  serving something you care about.
- `blockpage` needs `blockPageIP` set and `blockPagePort` (8053) reachable; it makes the block
  explicit, which is exactly what a detector wants to see.

## The honest ceiling

A sinkhole defeats "did DNS fail?" detection. It does not defeat:

- **Certificate checks.** If the stub answers TLS, the certificate belongs to your host, not
  the requested domain. Anything validating it will notice.
- **Pinned clients.** An app with a pinned certificate doesn't care what DNS says.
- **In-page verification.** A script that fetches a resource through a path DNS doesn't control
  — a hard-coded IP, a proxy, a Service Worker cache — never asks the resolver at all.
- **DoH/DoT on the client.** A browser with its own secure DNS bypasses the resolver entirely.
  This is the single most common reason "blocking stopped working", and no resolver-side
  setting fixes it. See [Troubleshooting](Troubleshooting#blocking-stopped-working).

The design goal is narrower and achievable: a blocked name should look like a normal name, and
the resolver should be zero-config to set up. It is not invisibility, and treating it as such
will produce a network you can't debug.

## Verifying

```sh
# 1. Is it blocked at all?
curl -s -H "x-api-token: $TOKEN" 'http://127.0.0.1:5380/api/blocking/why?domain=ads.example.com'

# 2. What does the answer look like?
dig @127.0.0.1 ads.example.com A +noall +answer

# 3. Which address is the sinkhole using?
curl -s -H "x-api-token: $TOKEN" http://127.0.0.1:5380/api/stats | grep -o '"sinkholeIP":"[^"]*"'
```

In `sinkhole` mode, step 2 should return an address on your LAN and nothing else — no
NXDOMAIN, no `0.0.0.0`.

## Throughput and memory

Blocklists are held as a normalized set, indexed by suffix, so a lookup costs a few string
operations regardless of list size. `/api/stats` reports `memory.blockReasons` and
`memory.memEvictions`; if the latter climbs steadily, `cache.maxHeapMB` is the setting to raise.

## Categories, briefly

Categories are a separate mechanism from blocklists: they *rewrite* a domain to a local cache
(games via LANCache, for example) rather than blocking it. A disabled category falls through to
normal resolution and is logged as `launcher-off`. The console's import helper builds one from
the uklans list if you passed `SD_CACHE_IP` during install, or from the API:

```sh
curl -s -X POST -H "x-api-token: $TOKEN" -H 'Content-Type: application/json' \
  -d '{"defaultTarget":"192.168.9.20"}' \
  http://127.0.0.1:5380/api/import-uklans
```
