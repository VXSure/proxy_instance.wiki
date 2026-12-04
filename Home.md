# VxSure Secure Web Gateway

1. <a href="#what">What Is VxSure SWG?</a>
1. <a href="#purpose">What Is VxSure For?</a>
1. <a href="#problem">What Problem Does VxSure Solve?</a>
1. <a href="#principles">What Design Principles Underlie VxSure?</a>
1. <a href="#how">How Does VxSure Accomplish Its Goals?</a>

<a name="what" />

## What Is VxSure SWG?

VxSure is a secure web gateway: a proxy that sits between client browsers (or other HTTP, HTTPS and FTP clients) and the Internet, or an upstream proxy. Every connection is handled by a worker that processes one HTTP transaction at a time; for HTTPS, a CONNECT tunnel that may or may not be decrypted for inspection, depending on [HTTPS Inspection](Config-HTTPS-Inspection).

It is administered through a Web UI whose sections make up a layered policy: who may connect, what they may reach, and what is inspected on the way. Process-level settings live separately in `startup.ini` (see [Operations](Operations)).

```mermaid
flowchart LR
    C["Clients<br/>browsers, HTTP/HTTPS/FTP"] --> G
    subgraph G["VxSure SWG"]
        direction TB
        A["Access restrictions<br/>who may connect"] --> P["Access Profiles<br/>which sites and content"]
        P --> I["Inspection and filtering<br/>HTTPS Inspection, scanners, filters"]
        I --> K["Caching and Proxy chain"]
    end
    K --> O["Internet or upstream proxy"]
    G -.-> L["Logs and reports"]
```

<a name="purpose" />

## What Is VxSure For?

* Controlling **who** may use the proxy, with IP, interface, LDAP and Kerberos/SSO identity: [Access-and-Authentication](Access-and-Authentication).
* Controlling **what** they may reach and with what limits: [Policies-and-Profiles](Policies-and-Profiles).
* Inspecting HTTPS and scanning content for malware and data loss: [HTTPS-Inspection-and-Security](HTTPS-Inspection-and-Security).
* Filtering cookies and headers, redirecting and rewriting traffic: [Filtering-and-Privacy](Filtering-and-Privacy).
* Accelerating traffic with caching and prefetching: [Performance-and-Caching](Performance-and-Caching).
* Diagnosing what happened to any request: [Logging-and-Diagnostics](Logging-and-Diagnostics).

<a name="problem" />

## What Problem Does VxSure Solve?

Administrators need to answer, for every request, "why was this blocked, and by which section?" and "why didn't my rule fire?" In a gateway with many policy sections this is hard unless the order of evaluation is explicit. VxSure documents a precise, step-by-step request pipeline, a small set of evaluation styles (dual lists, first match, all matches, last match), and diagnostic aids (detailed logs, config logs, debug response headers, policy trace) so each decision can be traced. See [How-It-Works](How-It-Works).

<a name="principles" />

## What Design Principles Underlie VxSure?

* **Layered gating.** Access restrictions runs first and decides whether a client may connect at all; Access Profiles, categories, DLP and every filter only ever see connections it has let through.
* **Labels, then decisions.** Time Profiler, Application Signatures, Request Types, Categorize Web-Sites and SSqore attach labels; Access Profiles reads them and decides.
* **Two configuration layers.** Policy XML in the Web UI applies mostly live; `startup.ini` process tunables are read at start and need a restart.
* **Explicit evaluation styles.** Every section is one of: dual allow/deny lists, first match, all matches, or last match. Order within a list matters more than content: [the number one mistake](FAQ-Operational#mistake).
* **Inspection depth is a choice.** Streamed responses get only a basic Access Profiles check; buffered responses are fully scanned. See [buffered versus streamed](How-It-Works#buffering).

<a name="how" />

## How Does VxSure Accomplish Its Goals?

1. [Network settings](Config-Network-Settings) accepts the connection and the request headers are read.
2. A host check blocks unsafe, internal or malformed destinations.
3. Labels are attached (time, application, request type, category), and Access Profiles records its verdict.
4. [Authentication](Access-and-Authentication) establishes identity, and Access Profiles is re-checked.
5. Speed limits, external applications and ICAP act on the request; HTTPS is decrypted or relayed according to HTTPS Inspection.
6. Caching, DNS Blacklist, Proxy chain and the outgoing-header filters run, then the response is fetched.
7. The response is checked, scanned if buffered, sent to the client, and the request is logged.

The full flow is in [How-It-Works](How-It-Works). To get a working proxy quickly, start with [Getting-Started](Getting-Started). Every Web UI section has a reference in [Configuration](Configuration), and the shipped manual pages are indexed in [Man-Pages-Index](Man-Pages-Index).
