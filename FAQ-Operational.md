# FAQ: Operational

1. <a href="#mistake">What is the number one configuration mistake?</a>
1. <a href="#logfirst">Which log should I open first?</a>
1. <a href="#problems">Common problems</a>
1. <a href="#caveats">Verified caveats</a>

<a name="mistake" />

## What is the number one configuration mistake?

In Access restrictions, the single most common way to break this section is to build a perfectly correct entry and place it in the wrong position relative to a broader one already in the same list. The entry itself can be flawless — right Access Profiles, right LDAP Profiles, right User name pattern — and still never fire, because something above it in the same list already claims every connection it was meant to catch.

**Ordering rule, in order of priority:**

1. Entries that require no authentication (System authentication off, User name blank) before entries that do require it.
2. Within the no-authentication entries, IP- or Interface-restricted entries before entries with no restriction at all.
3. LDAP Profiles entries before User-name-pattern entries, so directory group membership is checked before a username pattern.
4. A fully open, authenticated catch-all (blank IP, System authentication on, blank User name) must be last in the Allow list — it is the widest possible match and will claim everything placed below it, but nothing placed above it.

General form: **put specific rules (one user, one IP) above broad rules (a group, an IP range, or no restriction at all)** — in both the Allow list and the Deny list independently, since each list is its own top-to-bottom walk.

See [Config-Access-Restrictions](Config-Access-Restrictions).

<a name="logfirst" />

## Which log should I open first?

| Symptom | Open first |
|---|---|
| One user or one URL blocked or allowed unexpectedly | **Reports → Detailed logs** |
| Login, Kerberos, PAM, or LDAP trouble | Detailed logs, then the matching Native log family |
| "It worked yesterday, now it doesn't" | **Reports → Config logs**, to see who changed policy and when |
| Unsure which Access Profile or filter actually matched | Detailed logs together with Debug response headers on a test client |

See [Logging-and-Diagnostics](Logging-and-Diagnostics).

<a name="problems" />

## Common problems

### Service and daemon

- **The service shows stopped, but was not deliberately stopped.** Check status first, then start it. If it will not stay running, use Foreground mode instead of the background service so the actual startup error is visible directly, rather than only a generic failure summary.
- **A Web UI change does not seem to take effect.** First confirm the change was actually saved, not just entered into a field. Most sections apply live; a restart is a reasonable next step only for the small set of settings that specifically require one — restarting to "fix" a section that should already apply live usually just masks the real problem.
- **Need to confirm exactly which build is installed.** Use the version flag rather than inferring it from the Web UI, especially when comparing two appliances or preparing a support request.
- **Suspected conflicting or unexpected policy.** Check Config logs (see Logs and Diagnosis) for the most recent changes and who made them before assuming the daemon itself is misbehaving — most "the daemon is acting strangely" reports turn out to be an unnoticed policy change.

### Authentication

- **Repeated login prompts.** Confirm Kerberos / SSO is actually enabled and the keytab is present and valid; check that the appliance's clock is not skewed relative to the domain controller, since Kerberos tickets are time-sensitive and skew alone can cause silent, repeated failures. Clearing Password Cache is worth trying if a stale failed attempt appears to be getting replayed.
- **A user is denied even though their login clearly succeeded.** Identity resolved correctly, but no Access entry actually matches this user's IP, Interface, LDAP Profiles, or User name once identity is known. Walk the Allow list top to bottom exactly as described for Access restrictions — a broader entry positioned above the one you expect can still be intercepting the connection.
- **PAM keeps failing for a known-good account.** Confirm the account is actually usable for a login on the appliance itself, not only for some other interactive purpose elsewhere — a valid desktop account is not automatically a valid PAM account on this appliance.
- **LDAP-based logins fail even though PAM succeeds.** Confirm Integrate LDAP is actually configured, the directory server is reachable, and the user's entry has already been synced — a missing directory sync looks identical to a bad password from the browser's point of view, and is a much more common cause.

<a name="caveats" />

## Verified caveats

Warnings collected from the section references:

* Turning on HTTPS Inspection before clients trust the certificate breaks HTTPS browsing for everyone behind it, not just for one site. Test with one machine that already trusts the certificate before enabling it network-wide. — [Browser configuration](Getting-Started)
* **Important — read before relying on this section for policy.** The entries you add here (Content Signatures List, Content File Extensions) are stored and offered as autocomplete suggestions elsewhere, but in the current build they are **not applied to live traffic**. Adding an entry here does not label, block, or categorize any actual request or response. For live, request-time detection and labeling by MIME type, use **Response Types** instead — that section implements the equivalent matching against real traffic. — [Content Signatures](Config-Content-Signatures)
* **Order matters, but the winner is different from most other sections.** Because the *last* matching entry in a list pass wins (not the first), put your broadest catch-all near the **top** of the list and your specific exceptions **below** it — the opposite placement from Header filter or Access restrictions, where the first match wins. — [Cookie Filter](Config-Cookie-Filter)
* These headers can reveal usernames, User-Groups, categories, and policy decisions to anyone who can see the HTTP traffic. Send headers to the client only on a test profile or an isolated management network — never broadly in production. — [Debug Response Headers](Logging-and-Diagnostics)
* **A blank Proxy field on a matching entry is a stop signal, not a skip signal.** It halts candidate collection at that point in the list — any entry below it, even a perfectly valid one, is never reached for that connection. Place a deliberate "go direct from here down" entry carefully, and keep more specific upstream entries above it. — [Proxy Chain](Config-Proxy-Chain)
* **Send Debugging Headers To** exposes internal information — matched profiles, categories, user identity, and filter results — in HTTP headers. Keep this **NONE** in production. If you must use **CLIENT** or **BOTH** for troubleshooting, do it only on an isolated test network or a single test profile, then turn it back off. — [System Configuration](Config-System-Configuration)
* **Order matters within each list pass.** Put a specific pattern (an exact header name, a narrow value regex) above a broad one in the same list — the first match wins per field, so a broad entry sitting above a specific one will always claim the field first. — [Header Filter](Config-Header-Filter)
* **Action does nothing.** Each entry has an **Action** field (Allow / Deny) in the Web UI, and it is saved with your configuration, but it has no effect on enforcement. Speed Limits only ever blocks a connection because a numeric cap (Request limit, or a transfer limit reaching zero) was exceeded — never because of this field. Do not rely on Action to permit or exempt a connection; use **Profiles** to control which entries a connection matches instead. — [Speed Limits](Config-Speed-Limits)
* Do not leave full Debug logging on in production. It fills disk quickly, and makes it harder — not easier — to find the one line that actually matters. Turn it on for the reproduction, then turn it back off immediately afterward. — [Logs and Diagnosis](Logging-and-Diagnostics)
* **Order matters.** Put specific URL patterns above broad catch-alls — the first enabled entry that matches wins, and every entry below it is skipped for that request. — [Redirect](Config-Redirect)
* Do not assume an expired subscription silently blocks all traffic the way an Access restrictions denial does. What actually stops is Application Signatures, Header filter, and the update paths listed above — everything else continues to function, aside from the occasional renewal-notice interruption in step 4. — [Subscription](Config-Subscription)
* **The Weekday range field is always active, even when its on/off switch in the Web UI is turned off.** A day range left at its default can quietly narrow an entry to a single day without any visible warning — always set an explicit weekday range on every entry, rather than relying on it being ignored. — [Time Profiler](Config-Time-Profiler)
* **A backwards hour range matches nothing.** If the configured start hour is later than the end hour (for example, 17 to 9, intending "evening through morning"), the resulting time-of-day window can end up empty rather than wrapping past midnight — the entry silently never matches. Split an overnight window into two entries instead: one from the start hour to 23:59, and one from 00:00 to the end hour. — [Time Profiler](Config-Time-Profiler)
* **WCCP redirection is not reliable in the current build. Do not depend on it for transparent traffic delivery.** Until this is resolved, use explicit proxy configuration on clients, or another network-level redirection mechanism, for transparent delivery instead. The schema and mechanism below are documented in full because the configuration entries still exist in the Web UI and because understanding them matters for when this is resolved — but treat any WCCP deployment today as unverified, and confirm actual traffic delivery with the router or switch team rather than assuming configuration alone means traffic is flowing. — [WCCP](Config-WCCP)
* Given the current build's WCCP issue, treat the following as configuration-completeness checks, not confirmation that transparent redirection is actually working end to end. Confirm real traffic delivery with explicit proxy configuration or another redirection mechanism until the underlying issue is resolved. — [WCCP](Config-WCCP)
