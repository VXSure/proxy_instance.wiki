# Performance and Caching

Caching and prefetching accelerate repeat traffic; Proxy chain selects upstream peers; FTP browsing covers FTP access through the proxy.

## Contents

* [Caching](#caching) — full reference: [Config-Caching](Config-Caching)
* [Prefetching](#prefetching) — full reference: [Config-Prefetching](Config-Prefetching)
* [Proxy Chain](#proxy-chain) — full reference: [Config-Proxy-Chain](Config-Proxy-Chain)
* [FTP Browsing](#ftp-browsing) — full reference: [Config-FTP-Browsing](Config-FTP-Browsing)

## Caching

**Caching** keeps a copy of HTTP responses in memory, keyed by URL, so a repeat request for the same object is served instantly instead of being re-fetched from the origin server — cutting bandwidth use and speeding up browsing for every user behind vxsure. When global **Enabled** is off, caching is skipped entirely: every request goes straight to the origin, and nothing is stored.

Three parts work together: global limits (memory ceiling, object size bounds, ICP settings used by Proxy chain's peer selection), **Refresh** entries (which decide, per connection, whether a new response is cacheable and how long it stays fresh), and **Store** entries plus **Manage cached objects** for inspecting and purging what's cached.

**Disk caching is currently disabled in this build.** Store entries can be defined, but every newly cached object is kept in memory only — the disk path, quota, and integrity-check settings on a Store entry have no effect on new writes regardless of what's configured. This section documents Store fields as they exist in the configuration for completeness, but administrators should not expect disk persistence from them today.

**Full reference:** [Config-Caching](Config-Caching) — step-by-step behaviour, schema fields, examples, and how to verify.

## Prefetching

**Prefetching** improves page load time by fetching linked content — stylesheets, scripts, images, and similar linked resources — into cache early, while the main HTML page is still being delivered to the client. When the browser later requests those linked resources itself, they can already be sitting in cache, ready to serve instantly. Prefetching depends on Caching being enabled to have any real benefit — a prefetched object that can't be cached provides no speed-up on the next request.

Work happens on a background queue, separate from the connection serving the original page, so prefetching does not hold up delivery of the page itself.

**Full reference:** [Config-Prefetching](Config-Prefetching) — step-by-step behaviour, schema fields, examples, and how to verify.

## Proxy Chain

**Proxy chain** sends matching traffic through one or more upstream proxies instead of connecting directly to origin servers — an HTTP proxy, a SOCKS4/SOCKS5 proxy, or an upstream reached via HTTP CONNECT. It is infrastructure routing, not a security control: it decides *where a request goes next* on its way out, not whether it is allowed.

Two selection mechanisms exist for choosing among multiple candidate upstreams: **CARP** (Cache Array Routing Protocol — a deterministic hash so the same URL consistently picks the same peer, useful for spreading cache ownership across an array of proxies) and **ICP** (Internet Cache Protocol — priorities driven by live hit/miss queries to peer proxies). Only one is in effect at a time, controlled by the global **Enable CARP** switch.

**Full reference:** [Config-Proxy-Chain](Config-Proxy-Chain) — step-by-step behaviour, schema fields, examples, and how to verify.

## FTP Browsing

**FTP browsing** lets vxsure act as an HTTP-to-FTP gateway: a client whose browser or application only knows how to speak HTTP to a proxy can still open `ftp://` URLs, with vxsure handling the actual FTP conversation to the origin server on its behalf. This is entirely global configuration — there is no list of entries or rules here, and every `ftp://` request handled by vxsure shares the same settings.

Whether a client is allowed to use FTP browsing at all is decided by Access restrictions (the connection needs the appropriate proxy rights), not by anything in this section — this section only controls *how* an already-permitted FTP request is carried out.

**Full reference:** [Config-FTP-Browsing](Config-FTP-Browsing) — step-by-step behaviour, schema fields, examples, and how to verify.
