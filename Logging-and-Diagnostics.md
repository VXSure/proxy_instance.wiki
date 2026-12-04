# Logging and Diagnostics

1. <a href="#triage">Symptom-to-log triage</a>
1. <a href="#logs">Logs and diagnosis</a>
1. <a href="#headers">Debug response headers</a>
1. <a href="#tools">Tools and reports</a>

<a name="triage" />

## Symptom-to-log triage

| Symptom | Open first |
|---|---|
| One user or one URL blocked or allowed unexpectedly | **Reports → Detailed logs** |
| Login, Kerberos, PAM, or LDAP trouble | Detailed logs, then the matching Native log family |
| "It worked yesterday, now it doesn't" | **Reports → Config logs**, to see who changed policy and when |
| Unsure which Access Profile or filter actually matched | Detailed logs together with Debug response headers on a test client |

For worked examples ("I cannot browse at all", "Only one site is blocked", "Login keeps asking for a password") see [Logs and diagnosis](#logs).

<a name="logs" />

## Logs and diagnosis

### Overview

When something goes wrong — a user is blocked who should not be, a site loads that should have been denied, or a login keeps failing — logs are how an administrator proves what vxsure actually did, as opposed to what policy was only intended to do. vxsure keeps several distinct log families, each answering a different question. The habit worth building early is to start with **Detailed logs** for almost any user-facing complaint, and only turn on a specific Native log family once Detailed logs has already pointed at which module is responsible.

### Which log should I open first?

| Symptom | Open first |
|---|---|
| One user or one URL blocked or allowed unexpectedly | **Reports → Detailed logs** |
| Login, Kerberos, PAM, or LDAP trouble | Detailed logs, then the matching Native log family |
| "It worked yesterday, now it doesn't" | **Reports → Config logs**, to see who changed policy and when |
| Unsure which Access Profile or filter actually matched | Detailed logs together with Debug response headers on a test client |

### The log families

- **Detailed logs** — one entry per client transaction. This is the single most useful log for day-to-day troubleshooting: it records the username, URL, outcome, which module made the decision and why, the Access Profiles and Categories that applied, and the User-Groups the connection carried. Start here for essentially any user-facing complaint.
- **Native logs** — the appliance's internal diagnostic stream. Each line is timestamped and tagged by subsystem — for instance a security-related line, an LDAP-related line, or a caching-related line — and the level of detail is governed by the log-level setting described below. Use this once Detailed logs has already told you which area to look at, rather than as a first stop.
- **Config logs** — an audit trail of changes made through the Web UI: which section, what action, what was changed, and (when supplied) why. This is the first place to look whenever something that used to work suddenly stopped, since it shows exactly what changed and when, independent of any traffic at all.
- **Performance log** — resource and throughput statistics for the appliance itself; useful for capacity and performance investigations rather than for troubleshooting a single request.
- **Syslog** — native diagnostic messages are also mirrored to the appliance's own system log under certain conditions, such as when running in foreground mode or if the normal logger is unavailable, alongside the service's own start and stop messages.

### Viewing logs in the Web UI

Everything above is reachable from **Reports**:

- **Native logs** — a live tail of diagnostic messages.
- **Detailed logs** — searchable by user, URL, filter/module, and date range.
- **Config logs** — the configuration audit trail.
- **Dashboard / Statistics** — a traffic overview, useful for spotting a broad problem versus one affected user.
- **Active Connections, Password Cache, SSL Certs/Cache** — live appliance state alongside the historical logs, useful for confirming what is happening right now rather than only what already happened.

### Log level — how much detail Native logs record

Native log verbosity is controlled by a log-level setting that works as a set of independently combinable families: turning on more than one at a time adds their detail together rather than replacing it. The families that matter most day to day:

- **Security** — access decisions, authentication attempts, and blocks; the essential family for anything involving logins or the network perimeter.
- **LDAP** — directory lookups and LDAP-based authentication attempts.
- **Profiles** — Access Profiles evaluation and profile-matching activity.
- **Request / Network** — request flow and connection-level activity.
- **Warn / Error** — worth reviewing on every incident, regardless of which other families are enabled.
- **Debug** — extremely verbose, and excluded from the level the appliance ships with by default. Turn it on only temporarily, for the specific incident being chased, and only for as long as reproducing that one incident takes.

Additional families exist for specific modules — header handling, cookie filtering, redirect, content rewriting, caching, forwarding, TLS, categorisation, antivirus, ICAP, and general module activity — each matching the module that Detailed logs already named as responsible for a given request. Enable the one family that matches, rather than turning everything on at once.

> [!WARNING]
> Do not leave full Debug logging on in production. It fills disk quickly, and makes it harder — not easier — to find the one line that actually matters. Turn it on for the reproduction, then turn it back off immediately afterward.

### Detailed logs — the fields that matter most

Each entry in Detailed logs is one client transaction, and carries, among others:

- **Client and request identifiers** — correlate every log entry belonging to one client, and match a specific entry to a header capture taken from the same request (see Debug response headers).
- **Client IP, username, interface** — who connected, from where, and through which listener.
- **Method, URL, status, size** — the request itself and its outcome.
- **Filter and filtering reason** — which module actually decided the outcome for this request, and why. This is usually the single most useful pair of values on the entry: it tells you exactly where to look next — which section's configuration to open — instead of having to guess.
- **Profiles, User-Groups, Categories, Request Types, Application Signatures** — the full set of values the connection carried by the time it was decided, letting you confirm whether policy actually saw what you expected it to see.
- **Bypass status** — whether a Bypass exemption was active for this specific request.

### Examples

#### "I cannot browse at all"

- **Configuration:** Confirm the proxy address and port, and the listener configuration the client is supposed to be using. Search Detailed logs for the client's IP address.
- **Result:** if no entries appear at all for that IP, the request never reached vxsure in the first place — the problem is upstream of the proxy (a firewall, a wrong proxy address configured on the client, or the service simply not running), not a policy problem. If entries do appear showing an access denial, the fix belongs in Access restrictions (subnet, Interface, or Default Access Policy), not somewhere further down the pipeline.

#### "Only one site is blocked"

- **Configuration:** Find the specific URL in Detailed logs.
- **Result:** the filter and filtering-reason pair on that entry names the responsible module directly — commonly Access Profiles, a redirect rule, or a content scanner. Check the Profiles and Categories recorded on the same entry, then adjust the matching rule in that module, or turn on Trace Entry on the specific rule under suspicion and reproduce, for direct confirmation of which rule actually fired.

#### "Login keeps asking for a password"

- **Configuration:** Confirm whether Kerberos / SSO or System authentication is the mechanism in play for this client (see Authentication). Watch Native logs with the Security family enabled, alongside LDAP if directory authentication is involved.
- **Result:** the Native log lines around the failed attempt usually name the specific step that failed — the cache, the local system check, or the directory bind. After fixing the underlying credential or directory problem, clear **Reports → Password Cache** so a previously cached failure is not still being replayed against the now-correct credential.

### Rotation and remote copy

- Logs rotate automatically once they reach a configured maximum size, keeping any single log file from growing without bound.
- A rotated log can be handled in one of three ways depending on appliance configuration: deleted outright, compressed and retained, or simply closed off in place for an administrator to archive manually — the last of these is the appliance's own default.
- Optionally, copies of Native, Detailed, and Config log traffic can be forwarded over the network to a remote collector — for example a central SIEM — as each entry is written, independent of local rotation and retention.

### Debug response headers

For live, per-request policy visibility without opening any log at all, System configuration's **Send Debugging Headers To** setting, set to CLIENT on a test network only, attaches the same profile, category, user, and module information directly onto the HTTP response, visible in the browser's own developer tools. See Debug Response Headers for the full header reference.

### Policy trace

Rather than turning on broad Native log detail, a single Access restrictions entry (or an equivalent entry elsewhere) can have **Trace Entry** switched on directly. This logs specifically when that one entry is evaluated and what it produces — a far more targeted way to confirm one specific rule is, or is not, the one matching, without the noise a global Debug level would add.

### Troubleshooting workflow

1. Note the time, client IP, username, and URL involved.
2. Search **Detailed logs** for that request; read its filter and filtering-reason fields.
3. Enable the one Native log family that matches — Security is the most common starting point — and reproduce the request once.
4. For authentication problems specifically, look for the Security and LDAP family lines around the same timestamp.
5. For an unexplained change in behaviour, check **Config logs** across the same time window for a policy change that predates the symptom.
6. Turn Debug-level logging and CLIENT debug headers back off once the incident is resolved — neither one is meant to stay on afterward.

### How to verify

1. Reproduce the issue once and confirm a corresponding entry appears in Detailed logs with the timestamp, client, and URL expected.
2. Confirm the filter and filtering-reason on that entry names the module actually under suspicion before changing that module's configuration.
3. If a Native log family or Trace Entry was enabled for the investigation, confirm the expected line appears, then turn it back off.
4. After a configuration change intended to fix the issue, reproduce again and confirm the new Detailed logs entry shows the expected outcome.

<a name="headers" />

## Debug response headers

### Overview

When a request behaves unexpectedly — blocked when it should be allowed, categorised differently than expected, or picking up the wrong Access Profile — the fastest way to see exactly what vxsure decided is often not the logs but the HTTP traffic itself. vxsure can attach a set of diagnostic `X-vxsure-*` headers (plus a handful of module-specific ones) directly onto the request or response it is already handling, so a single browser request reveals the username, User-Groups, Access Profiles, categories, and which filters ran — all without opening a report.

This behaviour is controlled by one global setting, **Send Debugging Headers To**, in System configuration.

> [!WARNING]
> These headers can reveal usernames, User-Groups, categories, and policy decisions to anyone who can see the HTTP traffic. Send headers to the client only on a test profile or an isolated management network — never broadly in production.

### How it works — step by step

1. **Send Debugging Headers To**, a global field in System configuration, is set to one of **NONE**, **CLIENT**, **SERVER**, or **BOTH**.
2. As a request moves through the pipeline, each section or filter that reaches a decision about the connection records its own outcome as a candidate for inclusion.
3. When the connection is about to send a request onward to the origin (or an upstream proxy), and/or send a response back to the browser, vxsure checks the setting and acts accordingly:
   - **NONE** — nothing is added in either direction. This is the production default.
   - **CLIENT** — the full set of diagnostic headers is added to the response sent back to the browser.
   - **SERVER** — the same set is added to the request sent onward to the origin or upstream proxy instead.
   - **BOTH** — added in both directions at once.
4. The headers reflect the state of the connection at the point they are attached — the identity, categorisation, and policy results already resolved earlier in the pipeline for this same request.
5. An administrator reads the headers directly off the live traffic — the browser's own developer tools, or a packet capture — with no separate report needing to be opened at all.

### Schema Fields

- **Send Debugging Headers To (`dheaders`)** — System configuration, global field. **NONE** (default; no headers sent), **CLIENT** (added to responses toward the browser), **SERVER** (added to requests toward the origin or upstream proxy), **BOTH** (both directions at once).

### Headers always included when enabled

These appear on essentially every request once sending is turned on, regardless of which filters happened to run:

- **`X-Powered-By`** — identifies vxsure as the product handling the request.
- **`X-vxsure-Client-ID`** — a per-connection identifier; matching this value against Detailed logs is the most reliable way to find the exact log entry for the request you are looking at in the browser.
- **`X-vxsure-User`** — the authenticated username for the connection (blank for an anonymous connection).
- **`X-vxsure-User-Groups`** — the User-Groups assembled for this connection by Access restrictions.
- **`X-vxsure-Profiles`** — the Access Profiles currently applied to the connection.
- **`X-vxsure-Categories`** and **`X-vxsure-Ref-Categories`** — the category result for the requested page, and for the page that referred to it.
- **`X-vxsure-Request-Types`** / **`X-vxsure-Response-Types`** — the Request Types and Response Types currently on the connection.
- **`X-vxsure-Application-Signatures`** — the client application(s) identified for the connection.
- **`X-vxsure-Time-Profiles`** — which Time Profiler windows are currently active for the connection.

### Module and policy headers

Beyond the always-included set, individual sections and filters attach their own named header describing what they specifically did with the request — but only when that module actually ran and had something worth reporting. Which of these appear on any given request therefore depends entirely on which filters that particular request passed through. Commonly seen examples include:

- **`X-vxsure-Instance`**, **`X-vxsure-Subscription`**, **`X-Registered-Domain`** — appliance and licensing identity.
- **`X-vxsure-Access-Policy`** — the reason Access Profiles reached its decision.
- **`X-vxsure-Template`** — the block or informational template that was served, if one was.
- **`X-Cookie-Filter`**, **`X-Text-Analyzer`**, **`X-DNSBL-Filter`** — outcomes from Cookie filter, Text analyzer, and DNS Blacklist respectively.
- **`X-Clam-AV`**, **`X-Virus-Scan`**, **`X-DLP-Check`**, **`X-Image-Filter`** — outcomes from Clam antivirus, SqScan, DLP, and Image analyzer respectively.
- **`X-Elevated-Privacy`**, **`X-URL-Cat`**, **`X-REF-Cat`** — outcomes from Elevated Privacy and URL/referrer categorisation.

For example: a request blocked by DLP typically shows `X-DLP-Check` describing the match, alongside `X-vxsure-Template` naming the block page that was actually returned to the browser.

### Relationship to Bypass

Debug headers only report what happened — they do not change policy on their own. To actually skip filters for a role, use the Access restrictions **Bypass** field on the matching entry; to permit a temporary override of an Access Profiles DENY, grant that same entry the **Allow bypassing** Access right. Turning on debug headers alongside a Bypass configuration is a good way to confirm the bypass is genuinely taking effect: the relevant module's header will simply be absent from a request that was correctly skipped.

### Examples

#### Diagnose an unexpected block on a test client

- **Configuration:** Set **Send Debugging Headers To** to **CLIENT**, temporarily, on a test or management network only. Reproduce the blocked request from the affected client's own browser.
- **Result:** the browser's developer tools show the response headers, including `X-vxsure-Profiles`, `X-vxsure-Categories`, `X-vxsure-User-Groups`, and `X-vxsure-Template` — together these usually identify exactly which Access Profile and which category decided the block, without needing to search Detailed logs at all.

#### Correlate a header capture with Detailed logs

- **Configuration:** Capture the response headers for one specific request and note its `X-vxsure-Client-ID` value.
- **Result:** searching **Reports → Detailed logs** for that same client identifier returns the exact log entry for that request, confirming the header capture and the log record describe the same transaction.

### How to verify

1. Set **Send Debugging Headers To** to **CLIENT** on a test profile or management network.
2. Reproduce the request in question and inspect the response headers in the browser's developer tools (or a packet capture).
3. Note `X-vxsure-Client-ID` and cross-check it against **Reports → Detailed logs** to confirm both views describe the same request.
4. Once diagnosis is complete, set **Send Debugging Headers To** back to **NONE** — leaving it enabled outside a controlled test exposes policy and identity information on every single response.

<a name="tools" />

## Tools and reports

### Overview

Alongside the policy sections that decide what happens to traffic, the Web UI ships a set of Reports views and Support utilities that are not policy at all — they exist to tell you what the appliance is doing right now and historically, and to help you operate it: renew a license, refresh a signature feed, recover diagnostic information for support, encrypt a password for a policy field, or install a custom block page. This topic maps what is available and what each one is for; the sections it touches in more depth (Logging, Subscription, feeds, Categorize Web-Sites) each have their own topic.

### Reports

#### Live and historical state

- **Dashboard and Statistics** — a traffic overview: request volume, and per-module counters such as DLP blocks and scan totals. This is the first place to look for "is the appliance under unusual load" or "did a scanning module actually process anything today" questions.
- **Active Connections** and **Connection Pool** — currently open client connections and the pool of reusable connections to origin servers or upstream proxies. Useful when diagnosing a specific client's session in real time, or when suspecting connection exhaustion under heavy load.
- **DNS Cache** — resolved hostnames currently cached by the appliance. Check here before assuming a stale DNS answer is a resolver problem outside vxsure — the appliance's own cache may be the one serving the stale answer.
- **Password Cache** — recently cached authentication results, both successes and failures. Clear this when troubleshooting a credential change that does not seem to take effect, since a cached failure or a cached stale success can otherwise mask the real state for the remainder of the cache's expiry window.
- **SSL Certs / Cache** — certificates generated and cached for HTTPS Inspection. Relevant when a client reports certificate errors that persist even after you believe you have fixed the underlying HTTPS Inspection configuration.

#### Logs

- **Native logs**, **Detailed logs**, and **Config logs** — the primary transaction and audit trail. Detailed logs is where you confirm what happened to any single request (username, URL, outcome, and which filter decided it); Config logs is the audit trail of who changed policy and when; Native logs is the raw diagnostic stream, most useful once you already suspect which module is involved. See the Logging and troubleshooting topic for the full workflow.

#### License, subscription, and directory state

- **License/Users Info** — current subscription validity and licensed user count; the first place to check when signature-dependent behaviour or feed updates appear to have stopped.
- **Modules Status** — load status and timestamps for signature and categorisation modules (Application Signatures, Content Signatures, and related feeds). Use this to confirm a feed actually refreshed after a subscription renewal, rather than assuming an upload succeeded means the data is already live.
- **LDAP Entries** — a browse view of the directory users and groups vxsure has synchronised, available once Integrate LDAP is configured and enabled. Use it to confirm a directory sync actually populated the expected users and groups before writing Access restrictions or Access Profiles rules that depend on them.

### Support utilities

- **Support** — generates a support archive bundling diagnostic information for escalation to vendor support, and also offers a license refresh helper for re-checking subscription state on demand rather than waiting for the next scheduled cycle.
- **password** — a small utility for producing an encrypted form of a password intended for a policy field that stores one — for example, a cached certificate password used by HTTPS Inspection, or an encrypted packet-authentication password on a WCCP policy entry. Fields that accept an encrypted password value show a dedicated button in the Web UI that opens this tool, rather than expecting you to type or paste an already-encrypted value by hand.
- **Upload templates** — uploads custom block and information page templates, which any policy section's Template field (Access Profiles DENY actions, ClamAV, DNS Blacklist, and others) can then reference by name. Use this to replace the built-in block page with one carrying your organisation's branding and messaging.
- **Subscription** — activation key upload and license status view; see the Integrations topic and the Subscription topic for how license validity gates feed updates and signature processing.
- **Categorize Web-Sites** — a Web UI application, not a policy entry list like most other sections, for maintaining local category overrides that take precedence over cloud categorisation results for the hosts you specify.

### Command line and file layout

The appliance service is controlled through its init script, which accepts start, stop, restart, and status commands, plus a foreground mode useful for interactive debugging — it prints startup output to the console instead of only to log files — and a maintenance mode for reclaiming disk space. Manual pages are installed alongside the package for the daemon itself and for each major policy section, useful as an offline quick reference on the appliance host when the Web UI is not the fastest way to check a field's exact behaviour.

Policy configuration and process tunables live in two separate places on the appliance: the policy configuration the Web UI edits, and startup.ini for process-level tunables — see the startup.ini tunables topic for the full list of what lives there instead of in a Web UI section.

### Examples

#### Confirm signature feeds after a subscription renewal

For example: upload the new activation key under **Subscription**, then open **Modules Status** — the Application Signatures and Content Signatures timestamps should advance after the next scheduled update cycle runs, not immediately on upload. Reproduce a test request afterward; Detailed logs should show application signature matching resume on that connection, confirming the renewal actually took effect end to end rather than just being accepted by the upload form.

#### Recover a forgotten encrypted cache-certificate password

For example: you need to set the same cached-certificate password on a replacement HTTPS Inspection entry but only have the plaintext value written down. Open the **password** utility, enter the plaintext, and paste the resulting encrypted value directly into the policy field's encrypted-password field — do not attempt to hand-construct an encrypted value or reuse one copied from a different password.

#### Ship a branded block page

For example: use **Upload templates** to add a new template with your organisation's logo and support contact details, then set that template's name in the Template field of the Access Profiles DENY entry — or any other section's Template field — that should use it. Trigger the block and confirm the new page, not the built-in default, is what the client actually sees.

### How to verify

1. After any Support-utility action (key upload, template upload), confirm the change is visible where it is supposed to take effect — Modules Status for a key upload, the actual block page for a template upload — rather than trusting the upload confirmation alone.
2. When troubleshooting with Reports, start with Detailed logs for a single-request question and only move to Native logs, with the matching log family enabled, once you know which module is involved — Native logs without a specific family enabled are a poor first stop.
3. Cross-check LDAP Entries against Integrate LDAP configuration whenever a directory-dependent policy field appears not to match — an empty or stale LDAP Entries view, not the policy field, is the more common root cause.
4. Treat Active Connections and Connection Pool as point-in-time snapshots — refresh and re-check rather than diagnosing a live capacity issue from a single stale view.
