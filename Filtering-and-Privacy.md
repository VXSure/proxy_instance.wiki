# Filtering and Privacy

Cookie, header and keyword filtering, redirection, content rewriting, elevated privacy, and external applications shape what passes between client and server.

## Contents

* [Cookie Filter](#cookie-filter) — full reference: [Config-Cookie-Filter](Config-Cookie-Filter)
* [Header Filter](#header-filter) — full reference: [Config-Header-Filter](Config-Header-Filter)
* [Text Analyzer](#text-analyzer) — full reference: [Config-Text-Analyzer](Config-Text-Analyzer)
* [Redirect](#redirect) — full reference: [Config-Redirect](Config-Redirect)
* [Content Modifier](#content-modifier) — full reference: [Config-Content-Modifier](Config-Content-Modifier)
* [Elevated Privacy](#elevated-privacy) — full reference: [Config-Elevated-Privacy](Config-Elevated-Privacy)
* [External Applications](#external-applications) — full reference: [Config-External-Applications](Config-External-Applications)

## Cookie Filter

**Cookie filter** removes `Cookie` and `Set-Cookie` header fields that match your policy before they cross vxsure — stopping a browser from sending its cookies to a site, or stopping a site from setting new ones. It is a direct lever against session hijacking, persistent tracking, and undesired "stay signed in" behavior on sites you would rather users not remain authenticated to.

Two entry lists carry the actual configuration: **Allow list** and **Deny list**. The section's **Policy** setting decides which list is checked first, the same Allow/Deny relationship used in Header filter. Cookie filter is skipped entirely when the section is disabled, or when the matching Access entry's **Bypass** grants **Cookie filtering**. Whenever any cookie is dropped from a connection, vxsure also adds `Clear-Site-Data: "*"` to that connection, which asks the browser to clear its stored site data — a stronger cleanup than simply not forwarding the one cookie field.

**Full reference:** [Config-Cookie-Filter](Config-Cookie-Filter) — step-by-step behaviour, schema fields, examples, and how to verify.

## Header Filter

**Header filter** removes or adds HTTP header fields on the traffic passing through vxsure — on the client's request going out to a website, on the website's response coming back, or on both. It works one header field at a time: each field on a message (`Referer`, `User-Agent`, `Server`, `Content-Security-Policy`, and so on) is tested independently against the configured entries.

Three entry lists carry the actual configuration:

- **Allow list** and **Deny list** — together they decide which header fields are allowed through and which are stripped. The section's **Policy** setting decides which list is checked first.
- **Insert list** — independent of Allow/Deny, it adds brand-new header fields to the stream (for example, tagging outbound requests with the signed-in username).

Header filter is a different control from Access Profiles and Data Loss Prevention. Access Profiles decides whether a destination is reached **at all**; DLP inspects what a user **uploads**. Header filter — specifically its Insert entries — can also shape what an **already-allowed** page is permitted to **do** once it has loaded, by writing a Content-Security-Policy (CSP) onto the response. That makes it a meaningful defense even for destinations you have chosen to allow: a legitimate site can still be abused to run injected scripts, load a tracking pixel from a third-party host, or exfiltrate data to an unexpected destination, and a well-built CSP narrows that room to maneuver. See "Content-Security-Policy tiers" below.

**Full reference:** [Config-Header-Filter](Config-Header-Filter) — step-by-step behaviour, schema fields, examples, and how to verify.

## Text Analyzer

**Text analyzer** reads the actual text content of a response body and blocks the page once enough matched keywords add up to a configured threshold. Unlike the block/allow filters elsewhere in vxsure, it does not stop at the first match — every enabled entry that matches the body contributes its own score to a running total for that response, and the page is only blocked once the total reaches the **Threshold**. This makes it well suited to catching content that no single keyword proves is a problem on its own, but that becomes clearly objectionable once several related terms appear together on the same page — useful for enforcing acceptable-use policy against gambling, adult content, extremist material, or other content categories that are easier to describe as a pattern of language than as a single blocked word.

**Full reference:** [Config-Text-Analyzer](Config-Text-Analyzer) — step-by-step behaviour, schema fields, examples, and how to verify.

## Redirect

**Redirect** intercepts requests for specific URLs and sends the client somewhere else — either by fetching a different destination internally and serving that content back to the client transparently, or by sending the browser an HTTP 302 response so it navigates there itself. Typical uses include enforcing a search engine's safe-search mode, sending users away from a decommissioned internal site, or rewriting an insecure link a server returned into its secure equivalent before it reaches the browser.

A single list, **Redirection policies**, carries the configuration. Entries are checked top to bottom, and the first one that matches wins — later entries are never reached for that request.

**Full reference:** [Config-Redirect](Config-Redirect) — step-by-step behaviour, schema fields, examples, and how to verify.

## Content Modifier

**Content modifier** performs search-and-replace on HTTP headers and bodies using regular expressions. Use it to inject or strip cookies, remove sensitive header values before they reach a client or origin server, or modify page content in real time — for example, stripping a script tag or a tracking parameter out of a response before it reaches the browser.

**Full reference:** [Config-Content-Modifier](Config-Content-Modifier) — step-by-step behaviour, schema fields, examples, and how to verify.

## Elevated Privacy

**Elevated Privacy** reduces cross-site tracking of user activity by stripping third-party cookies and selected tracking-related headers from web traffic. Without it, third-party cookies and related trackers can follow a user from site to site across the network — Elevated Privacy is how an administrator curbs that kind of tracking for some or all users.

**Full reference:** [Config-Elevated-Privacy](Config-Elevated-Privacy) — step-by-step behaviour, schema fields, examples, and how to verify.

## External Applications

**External applications** lets vxsure hand off request or response content to an outside program or script — for custom authentication, logging, or content rewriting that isn't built into any other section. vxsure pipes the relevant HTTP content (headers, body, or both, depending on configuration) to the program, then acts on what the program returns based on its exit code.

This is a genuine extension point into content you don't otherwise control from the Web UI, so treat every executable referenced here as trusted code running with vxsure's own privileges: it sees live request and response traffic, and — depending on how it exits — can replace that traffic outright or inject a username and additional Access Profiles into the connection.

**Full reference:** [Config-External-Applications](Config-External-Applications) — step-by-step behaviour, schema fields, examples, and how to verify.
