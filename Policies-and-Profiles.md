# Policies and Profiles

Access Profiles is where site and content policy is decided; the rest of this group builds the labels it reads (request and response types, time windows, application and content signatures, categories), the pages users see when blocked (templates), and rate limits. Overviews are below; each links to its full reference.

## Contents

* [Access Profiles](#access-profiles) — full reference: [Config-Access-Profiles](Config-Access-Profiles)
* [Request Types](#request-types) — full reference: [Config-Request-Types](Config-Request-Types)
* [Response Types](#response-types) — full reference: [Config-Response-Types](Config-Response-Types)
* [Time Profiler](#time-profiler) — full reference: [Config-Time-Profiler](Config-Time-Profiler)
* [Categorize Web-Sites](#categorize-web-sites) — full reference: [Config-Categorize-Web-Sites](Config-Categorize-Web-Sites)
* [Application Signatures](#application-signatures) — full reference: [Config-Application-Signatures](Config-Application-Signatures)
* [Content Signatures](#content-signatures) — full reference: [Config-Content-Signatures](Config-Content-Signatures)
* [Suggested Profiles](#suggested-profiles) — full reference: [Config-Suggested-Profiles](Config-Suggested-Profiles)
* [Templates](#templates) — full reference: [Config-Templates](Config-Templates)
* [Speed Limits](#speed-limits) — full reference: [Config-Speed-Limits](Config-Speed-Limits)

## Access Profiles

**Access Profiles** is vxsure's content-policy engine — the section that decides *what* an already-connected client may fetch. **Access restrictions** decides *whether* a client may connect to vxsure at all; Access Profiles only ever sees connections that have already been let through. This is the section a security administrator uses to actually block phishing, malware, data exfiltration, and general misuse of web access, because it is the one place that pulls together every other signal — who the user is, what time it is, what kind of request or response this is, and what category the destination belongs to — into a single Allow/Deny decision.

Access Profiles reads labels produced by other sections (Time Profiler, Request Types, Response Types, domain Categories, and the User-Groups built by Access restrictions), and can add its own **Profile** labels on top. Every entry that matches also sets an **Action**: ALLOW, DENY, DO NOT BYPASS, or INHERIT.

**The single most important fact about this section:** unlike Access restrictions (first match in a list wins), Access Profiles evaluation is **cumulative**. Every enabled entry — in both Default Policies and Secondary Policies — is tested in order, and every one that matches is applied. A later entry can add to, remove from, or override what an earlier entry set. This means a broad DENY early in the list is not necessarily final: a later, more specific ALLOW can still override it. The reverse pattern — a broad ALLOW being narrowed by a later DENY — also works, but the practical, recommended shape almost always runs the other way: deny broadly first, then carve out specific exceptions after.

**Full reference:** [Config-Access-Profiles](Config-Access-Profiles) — step-by-step behaviour, schema fields, examples, and how to verify.

## Request Types

**Request Types** labels each request with values describing how the client is talking to the destination — based on the method, protocol, host, URL path, headers, and upload content of the request itself. It does not block anything on its own; it only adds or removes labels for other sections (most importantly Access Profiles, but also cache and redirect handling) to match on.

Request Types only ever inspects the **request** side of a connection — what the browser or client sent. It has no visibility into what the destination server actually sends back; that is the job of the Response Types section. This matters for a security administrator because it draws a firm line between what these two sections can and cannot answer: Request Types can tell you what destination and what kind of activity a client is attempting, but it cannot tell you what was actually delivered, and it should not be relied on to determine that.

Request Types also supports a second, more specific pattern that a flat site-category allow/deny cannot express: a Request Types entry can inspect the URL path of a connection that has *already* been tagged by an earlier Request Types entry, and apply a more specific label only when a particular activity is detected within that already-tagged destination — for example, distinguishing "browsing and searching a video site" from "actually playing a video on it," by checking whether the URL path contains the internal call the site's player fires only on playback. Access Profiles can then allow the broad label while denying the narrower one, or the reverse.

**Full reference:** [Config-Request-Types](Config-Request-Types) — step-by-step behaviour, schema fields, examples, and how to verify.

## Response Types

**Response Types** labels each response with values describing what the destination server actually sent back — based on the response's Content-Type header, the file extension in the request URL, response size, whether it is chunked, and the raw response headers. Like Request Types, it does not block anything on its own; it only produces labels for other sections, most importantly Access Profiles, to match on.

This is the only section that can answer the question "is this response actually an executable, an archive, an image, and so on" — Request Types, which only ever sees the outbound request, cannot determine that, because the true nature of a response is only knowable once the destination has replied. A security administrator who wants to block downloads by actual file type — not by what the URL merely suggests — depends on Response Types to establish that label before Access Profiles or a scanner acts on it.

Because a response only exists once the destination has replied, Response Types entries are tested twice for the same connection where relevant: once as soon as the response headers arrive, and again if the response body is buffered and a more specific type can be detected from the buffered content that the headers alone did not reveal.

**Full reference:** [Config-Response-Types](Config-Response-Types) — step-by-step behaviour, schema fields, examples, and how to verify.

## Time Profiler

**Time Profiler** labels each connection with **Time Profile** tags based on the appliance's own local clock — for example `business-hours`, `after-hours`, or `weekend`. It does not block or allow anything by itself; it only attaches labels. Other sections, most notably Access Profiles' **Time Schedule** matching, then read those labels to make time-gated decisions — for example, denying social-media Categories only outside `business-hours`, or granting an exception Profile only during a scheduled maintenance window. Time Profiler runs early in request processing, before Request Types and Access Profiles, so its labels are already available by the time those sections evaluate the connection.

**Full reference:** [Config-Time-Profiler](Config-Time-Profiler) — step-by-step behaviour, schema fields, examples, and how to verify.

## Categorize Web-Sites

**Categorize Web-Sites** is the Web UI tool for reviewing and correcting website category assignments locally — search a site, see what categories it currently carries, and add, remove, or change those category links. Use it whenever a cloud-provided category is wrong for your organization, or when you need an internal-only category name to reference from Access Profiles.

Categories assigned here are stored locally and feed the same in-memory categorization vxsure uses on the request path, alongside categories arriving from cloud feeds and DNS-zone-based category lookups. A local override made in this editor takes precedence over the cloud/DNS-zone value for that site.

**Full reference:** [Config-Categorize-Web-Sites](Config-Categorize-Web-Sites) — step-by-step behaviour, schema fields, examples, and how to verify.

## Application Signatures

**Application Signatures** identifies which client application is actually generating a request — for example Skype, BitTorrent, or a specific webmail provider — by testing the request against a list of match conditions (method, protocol, host, MIME type, headers, and similar) and attaching Application Signature values to the connection when an entry's conditions are met. Other sections — Access Profiles, Request Profiles, Refresh, and similar — then match on those same signature values with an exact string comparison, the same mechanism used for Access Profiles.

**Full reference:** [Config-Application-Signatures](Config-Application-Signatures) — step-by-step behaviour, schema fields, examples, and how to verify.

## Content Signatures

**Content Signatures** maintains vxsure's MIME-type detection database and lets you catalog MIME types, file extensions, and category names for reuse elsewhere in the product — most notably as autocomplete suggestions in DLP and profile-related fields.

> [!WARNING]
> **Important — read before relying on this section for policy.** The entries you add here (Content Signatures List, Content File Extensions) are stored and offered as autocomplete suggestions elsewhere, but in the current build they are **not applied to live traffic**. Adding an entry here does not label, block, or categorize any actual request or response. For live, request-time detection and labeling by MIME type, use **Response Types** instead — that section implements the equivalent matching against real traffic.

**Full reference:** [Config-Content-Signatures](Config-Content-Signatures) — step-by-step behaviour, schema fields, examples, and how to verify.

## Suggested Profiles

**Suggested Profiles** is a curated catalog of ready-made names and short descriptions that the Web UI offers as autocomplete suggestions whenever you're filling in a Profiles-style field elsewhere in the product — an Access Profiles entry's Profiles field, an Access restrictions entry's Add to User-Groups field, a Domains and Urls entry's Request Types field, and similar fields across HTTPS Inspection, ClamAV, Text analyzer, Redirect, Image analyzer, DLP, Time Profiler, Cookie Filtering, Header Filtering, Elevated Privacy, and Speed Limits.

**Suggested Profiles is not itself policy.** Picking (or typing) a suggested name here does nothing on its own — it only becomes real behavior once you configure the matching section's entries to actually key off that name. The catalog exists purely to standardize naming across your configuration, so that a value you add to one entry's "produces this profile" field lines up exactly with what another entry's "requires this profile" field expects, without typos or inconsistent capitalization creeping in between sections.

Suggested Profiles is organized into **fourteen separate suggestion lists**, each aimed at a different part of the product. Thirteen of them are simple flat lists; the fourteenth — user/group suggestions — is itself split into three distinct sub-lists (organizational roles, permissions, and operational access) that appear together in the Web UI but serve different purposes.

**Full reference:** [Config-Suggested-Profiles](Config-Suggested-Profiles) — step-by-step behaviour, schema fields, examples, and how to verify.

## Templates

**Templates** are the named pages and files vxsure serves whenever it needs to show something other than the requested content — a block page, an error page, a placeholder image, or a notice. Other sections never embed page content themselves; they simply ask for a template **by name** (for example, a block page named `blocked`, or an error page named `error`), and this section resolves that name to an actual file. That indirection is what lets you replace vxsure's default block pages with your own branded versions without touching the sections that trigger them.

Beyond mapping names to files, Templates is also the last step of a three-part mechanism for sending a denied user into an isolated browsing session instead of a dead-end block page — see "Routing a block into an isolated session" below.

**Full reference:** [Config-Templates](Config-Templates) — step-by-step behaviour, schema fields, examples, and how to verify.

## Speed Limits

**Speed Limits** shares bandwidth fairly and stops any single user or profile from consuming too much capacity. It constrains download speed, upload speed, request counts, and total transfer volume, scoped to whichever connections a given entry's **Profiles** field matches.

Unlike Access restrictions (first-match-wins) or System configuration's Compression and buffering policies (also first-match-wins), **Speed Limits is cumulative**: every enabled entry whose Profiles condition is satisfied applies to the connection, not just the first one. When several entries match the same connection, their effects combine — see the step-by-step section for exactly how each kind of limit combines.

**Full reference:** [Config-Speed-Limits](Config-Speed-Limits) — step-by-step behaviour, schema fields, examples, and how to verify.
