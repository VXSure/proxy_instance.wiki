# Getting Started

This page takes a new administrator from a freshly installed appliance to a working, verified proxy. It is assembled from the product guides *Installation and setup*, *First configuration*, and *Browser configuration*.

1. <a href="#install">Installation and setup</a>
1. <a href="#first">First configuration</a>
1. <a href="#browser">Browser configuration</a>

<a name="install" />

## Installation and setup

### Overview

This page covers getting a vxsure appliance from nothing to a running service you can log into. For configuring policy once it's already running, start at [Access restrictions](Config-Access-Restrictions) instead — this page stops at the point where the Web UI first becomes reachable.

> [!NOTE]
> **Current distribution channel (confirmed as of August 2026, re-check before relying on it):** vxsure is currently distributed as the **vxsure ISO** — a bootable appliance image. A directly installable package repository and a cloud-init provisioning image are both in progress but not yet publicly available. If you were expecting to install vxsure through your system's package manager or launch it from a cloud-init template, that path isn't ready yet — use the ISO for now. This is a point-in-time operational fact about how the product is currently shipped, not something that changes with the software itself, so confirm it is still current before treating it as settled.

### How it works — step by step

1. **Obtain the current vxsure ISO** through your usual vxsure distribution channel, and boot it — either as a virtual machine, with the ISO attached as install media, or on dedicated hardware. Follow the on-screen installer through to completion.
2. **Once installation finishes and the appliance reboots, vxsure's own post-install setup runs automatically**, with no further action needed from you. This automated setup is confirmed to run fully on a Debian-based system; on a Red Hat–based system, only the dependency-package installation step runs automatically — the DNS resolver and DNS Blacklist setup described below is not configured for you on that path, and needs to be done separately.
3. **The automated setup does the following**, in order, on a Debian-based system:
   - Suspends any process-monitoring service temporarily, if one is already present, so it doesn't interfere with the install.
   - Detects which Linux distribution family it's running on, to decide which of the remaining steps apply.
   - Creates a dedicated **`vxs`** service account and adds it to the system's `root` group. vxsure itself runs as this account, not as `root`.
   - Removes any leftover files recorded from a previous installation on the same machine, if one existed.
   - Installs every supporting system package vxsure depends on, including:
     - Kerberos and SASL components, which is why **Kerberos / SSO** and **LDAP** authentication work without any extra package installation on your part — see [Integrate LDAP](Config-Integrate-LDAP).
     - OCR components, which is why **DLP** and **Image analyzer** can extract and score text from images without any extra setup — see [DLP](Config-DLP).
     - A set of general-purpose system utilities the appliance relies on internally.
   - Stops the vxsure service if it happens to already be running (relevant on a re-install or upgrade).
   - Configures a local DNS resolver on the appliance itself, tuned for appliance use, with IPv6 disabled and the zone data that **DNS Blacklist** depends on already in place.
   - Copies the full appliance file tree into place on the system.
   - Stands up a local DNS blacklist server bound only to the appliance's own loopback address, feeding the **DNS Blacklist** zone.
   - Enables the vxsure service so it starts automatically on every subsequent boot, and starts it immediately.
4. **Confirm the service is actually running** by checking its status through your system's standard service-management command (for example, `systemctl status vxsure` or the equivalent for your distribution). If it isn't running, start it the same way.
5. **Open the Web UI.** Browse to `http://vxsure.cfg/` from a machine that can reach the appliance's network interface. From this point on, all policy configuration happens through the Web UI, not through anything installed automatically above.

### Not verified — do not assume

- The ISO installer's own on-screen wizard (partitioning choices, network prompts, disk-space requirements) has not been separately walked through and verified for this documentation — don't describe specific installer screens as fact without checking them yourself against the current ISO.
- No specific public download location for the ISO is documented here — obtain it through your usual vxsure distribution channel rather than assuming a particular URL.

### What to do next

- [Access restrictions](Config-Access-Restrictions) — lock down who may connect before opening the appliance up further.
- [Browser configuration](Getting-Started) — point client browsers at the appliance.
- [Network settings](Config-Network-Settings) — confirm or change the listen address if it isn't already what you expect.
- [Subscription](Config-Subscription) — activate or renew the license.

### How to verify

1. After installation, confirm the vxsure service reports a running state through your system's service-management command.
2. Confirm `http://vxsure.cfg/` loads the Web UI from a machine on the appliance's network.
3. If Kerberos/SSO or LDAP authentication doesn't work as expected, confirm you're on the fully-automated (Debian-based) installation path rather than one where only dependency packages were installed automatically.
4. If DNS Blacklist doesn't appear to be resolving anything, confirm the local DNS resolver and blacklist server were actually set up during installation — on a Red Hat–based install, this step needs to be done manually rather than assumed.
5. Check **Subscription** and activate the appliance before relying on any subscription-dependent feature — see [Subscription](Config-Subscription).

### See also

[Access restrictions](Config-Access-Restrictions), [Browser configuration](Getting-Started), [Subscription](Config-Subscription), [DNS Blacklist](Config-DNS-Blacklist), [Integrate LDAP](Config-Integrate-LDAP), [DLP](Config-DLP).

<a name="first" />

## First configuration

### Overview

This is the path a new administrator follows on a freshly installed, running vxsure appliance to reach a safe, minimal, working state before building out the rest of policy: only the clients you intend to serve can use the proxy, a real browser can successfully fetch pages through it, and — critically — you know exactly where to look to explain why any one request was allowed or blocked.

vxsure configuration has two independent layers, and this page only touches the first one:

- **Web UI policy** — the sections you configure from the browser-based administration interface (Access restrictions, Access Profiles, and every other policy section). This is where day-to-day security decisions live, and it is what this walkthrough configures.
- **Process tunables** (startup.ini) — host- and process-level settings such as the default listen address, thread limits, and log verbosity, loaded once at process start rather than read from policy. These matter mainly when a Web UI default does not fit your environment; see the startup.ini tunables topic. You do not need to touch them to reach a first, working configuration.

Do not skip the Access restrictions step below. A newly installed appliance with a reachable listen socket and no Access restrictions configured yet will, depending on **Default Access Policy**, either deny everyone (safe but useless) or — if that policy is set to Allow before any restrictions are added — let anyone who can reach the socket use the proxy. Treat "lock down who may connect" as the real priority even though the numbered walkthrough below covers the service check first, for the practical reason that you cannot configure a Web UI that is not running.

### The first-configuration path — step by step

Follow these in order. Each step depends on the one before it: there is no point testing a browser (step 4) before Access restrictions are in place (step 3), and no point reaching for the Web UI at all before the service is confirmed running (step 1).

#### 1. Confirm the service is running

Check the appliance service status. If it reports stopped, start it. If it fails to start, run it in the foreground instead of as a background service for this first attempt — foreground mode prints startup errors directly to the console instead of only to log files, which is the fastest way to see a misconfiguration (a listen address already in use, a permissions problem, or similar) on a box you are setting up for the first time.

Once the service is confirmed running, open the Web UI from a machine that can reach the appliance's management address.

#### 2. Confirm how clients will reach vxsure

Open **Network settings → Listen**. You should see at least one enabled entry with an IP and port — commonly port 8080 for proxy traffic. Each enabled Listen entry binds when the service starts; if you add or change a Listen entry, the change only takes effect after the service is restarted, not on a simple configuration save.

If the Listen list is empty, vxsure does not fail to start — it falls back to the default bind address and port defined in startup.ini. That is a safety net for an untouched appliance, not something to rely on for a real deployment: add an explicit Listen entry for the address and port you actually intend clients to use.

It is common, and often a good idea from day one, to run two separate Listen entries: a broad one for proxy traffic reachable from the client network, and a second, narrower one bound only to a management address for the Web UI. You can then use the **Interface** match field in Access restrictions to require that Web UI logins only succeed on the management listener, keeping the administration interface off the general client-facing socket.

#### 3. Lock down Access restrictions

Open **Access restrictions**. This is the section that decides whether a connection is allowed onto vxsure at all — everything else in the product, including Access Profiles and every content filter, only ever sees traffic that Access restrictions has already let through.

For a first, safe configuration:

1. Set **Default Access Policy** to **Deny**. This means the Allow list is checked first: a connection must match something in the Allow list to get through at all, and the Deny list is only consulted afterward to override a match. Starting from Deny means an empty or incomplete Allow list fails safe — nothing gets through by accident.
2. Leave **Kerberos / SSO** off for this first pass. Add single sign-on once IP-based access is already working and you are ready to integrate a directory.
3. Add exactly one entry to the **Allow list** that matches your office or lab network by IP address, and grant it the Access rights your deployment needs immediately — typically **Proxy requests**, **HTTP requests**, and **CONNECT requests**, so browsers can both make plain HTTP requests and tunnel HTTPS. Only also grant **Web interface** on this entry if the same network should be able to reach the administration UI.

Two details matter enormously here, both because they are easy to get wrong and because nothing in the Web UI warns you when you do:

- **IP Address ranges use a hyphen, not CIDR.** Write `10.0.0.0-10.255.255.255`, not `10.0.0.0/8`. A CIDR-style value will not match the way you expect.
- **A blank match field means "match anything."** An Allow entry with no IP Address, no Interface, and no identity restriction at all matches every connection that reaches it. Always fill in at least IP Address, Interface, or an identity requirement on this first entry — an empty Allow entry with the Web interface right granted is an open door to your administration interface from anywhere the listener is reachable.

#### 4. Point a browser at the proxy and test

From a PC inside the range you just allowed, set its HTTP and HTTPS proxy to the appliance's address and the listen port you confirmed in step 2 (for example `10.0.0.5:8080`). Browse to a plain HTTP site first. If your clients do not yet trust the appliance's certificate for HTTPS interception, leave HTTPS Inspection alone for day one and test HTTP only — fetching an HTTPS site through an uninspected connection is a reasonable secondary check, but it will not exercise Access restrictions any differently.

Open **Reports → Detailed logs** and confirm your test request appears, showing the client's username (or an anonymous marker if you have not configured authentication yet), the requested URL, and the outcome. Seeing the request here at all is the proof that traffic is reaching vxsure and being evaluated — if nothing shows up, the request never reached the proxy in the first place (wrong proxy address or port in the browser, a firewall in the way, or the service not actually listening where you think it is).

As a deliberate negative test, temporarily edit the Allow entry's IP Address to a range that excludes your test PC, save, and reload the page — the browser should now fail to use the proxy. This confirms Access restrictions is actually being enforced and not merely present. Restore the correct range immediately afterward.

#### 5. Add one Access Profiles rule

Access restrictions decided *whether* the client may connect at all. **Access Profiles** decides *what* an already-connected client may fetch — which categories, sites, or applications are permitted.

Open **Access Profiles → Default Policies** (or **Secondary Policies**) and add one entry you can test safely: DENY a single test host, or a category if your categorisation feed is already populated. Choose **DENY** as the Action for a hard block, or **DO NOT BYPASS** if you specifically want to prevent the temporary-bypass cookie from letting a user click through. Save, then repeat the browser test from step 4 against that host or category — you should see a block page, and Detailed logs should show a profiles-related filter reason against that request.

#### 6. Know where to look when something fails

Before you build out the rest of policy, get comfortable with the troubleshooting loop you will use constantly afterward:

1. Note the time, the client's IP address, and the requested URL.
2. Search **Reports → Detailed logs** for that request, and read the filter name and filtering reason columns — they name the section and entry that decided the outcome.
3. If you need to see the decision from the client's own perspective, and only on a test network, turn on debugging response headers (**System configuration → Send Debugging Headers To → CLIENT**) and inspect the response headers in the browser's developer tools. Turn this back to NONE the moment you are done — leaving it on exposes internal policy detail to every client on a production network.

### Examples

#### Allow the office network, deny everyone else

For example: on the single Allow list entry — Enabled on; Comment `LAN proxy users`; IP Address `10.0.0.0-10.255.255.255` (your real office range, hyphen form); Access rights Proxy requests, HTTP requests, CONNECT requests; Profiles, LDAP Profiles, and User name left blank so the entry matches by IP alone. With Default Access Policy set to Deny and no other entries in either list, a PC inside that range can use the proxy and a PC outside it is denied outright with a closed connection.

#### Confirm enforcement with a negative test

For example: with the Allow entry above in place and working, edit its IP Address to `10.1.0.0-10.1.0.255` — a range that does not include your test PC — save, and reload a page in the test browser. The browser should fail to reach the internet through the proxy. Restore the original range and confirm the browser works again. This two-minute check catches the single most common first-configuration mistake: an Allow entry that looks right but was saved against the wrong subnet.

#### Block one test site for everyone

For example: an Access Profiles entry — Enabled on; Comment `Block example test host`; matching the test host or category your lab uses; Action DENY. Requests to that host now return a block page, and Detailed logs show a profiles-related filter name and reason on the matching request.

### How to verify

1. Confirm the service reports running before doing anything else — a Web UI you cannot reach means every later step is moot.
2. Confirm the Listen entry you expect is enabled and, after any change, that the service has been restarted — Listen changes do not take effect on a configuration save alone.
3. Read the Allow list top to bottom before trusting it: Access restrictions evaluates first-match-wins per list, so a broad entry sitting above your intended entry will silently claim every connection meant for the one below it, with no warning anywhere in the Web UI.
4. Generate one allowed and one denied test request, and confirm both appear correctly in Detailed logs with the outcome and filter reason you expect.
5. Confirm the Access Profiles test entry blocks only what you intended, and that Detailed logs attribute the block to Access Profiles rather than Access restrictions — the two sections produce different filter reasons, and confusing one for the other is a common early debugging mistake.

### Where to go next

Once this baseline is working, reasonable next steps — each with its own topic in this documentation set — are: adding Kerberos/SSO or system authentication so Detailed logs show real usernames instead of anonymous connections; integrating LDAP so policy can match on directory groups; enabling HTTPS Inspection once you have planned client certificate trust; turning on cloud categorisation and application signature matching for content-aware Access Profiles; and enabling malware scanning through the built-in scanner, ClamAV, or an ICAP service.

<a name="browser" />

## Browser configuration

### Overview

Before vxsure can apply any policy to a client's traffic, that traffic has to actually reach it. There are two ways to arrange that — pointing the browser at vxsure directly, or redirecting traffic to it at the network level without the browser knowing — and which one a client uses determines which **Access restrictions** rights that client actually needs.

### The two delivery modes

| Mode | How the client is configured | Access restrictions right required | How traffic reaches vxsure |
|---|---|---|---|
| Explicit proxy | The browser or operating system is given vxsure's address and port, and sends requests to it directly, knowing it's talking to a proxy | **Proxy requests** | The client connects to vxsure's listen address itself |
| Transparent | The client is configured as if going straight to the Internet — it has no idea vxsure exists | **Transparent proxying** | Network-level redirection sends the traffic to vxsure instead |

These two rights are independent of each other — a client can be allowed one and denied the other — and both are independent of the **CONNECT requests** right, which specifically governs HTTPS tunnels regardless of which delivery mode got the traffic there in the first place. A client can have HTTP allowed and HTTPS (CONNECT) denied, or the reverse.

### Access rights that gate each request type

Every one of these is a separate right on the matching **Access restrictions** entry (see [Access restrictions](Config-Access-Restrictions)); none of them implies any other:

- **Web interface** — permits requests to vxsure's own configuration console. Without it, console requests are blocked (block pages themselves still display regardless, so a denied client still sees something rather than a broken connection).
- **Proxy requests** — permits explicit proxy requests, as described in the table above.
- **HTTP requests** — permits plain HTTP (non-CONNECT) traffic. Independent of the CONNECT right below — one can be allowed while the other is denied.
- **Transparent proxying** — permits traffic that reached vxsure through network-level redirection, as described in the table above.
- **CONNECT requests** — permits CONNECT tunnels, which covers HTTPS and similar protocols. Without this right, CONNECT is blocked even when HTTP requests are otherwise allowed.
- **Allow bypassing** — a separate, narrower right: it permits a temporary continue after an Access Profiles Deny, using a bypass cookie. An Access Profiles entry marked "do not bypass" still blocks regardless of this right. This is distinct from the per-entry Bypass checkboxes that skip specific filtering modules for a matching client.

### Finding vxsure's proxy address

Open **Network settings → Listen** in the Web UI and note the IP address and port vxsure is listening on for the interface you want clients to use (commonly port 8080, but this is set per deployment — don't assume it without checking). That address is what every client below is pointed at for explicit proxy configuration.

### Configuring a client for explicit proxy

Most operating systems have one system-wide proxy setting that most browsers inherit automatically; Firefox is the common exception, since it keeps its own independent proxy setting separate from the OS.

- **Windows** — Settings → Network & Internet → Proxy → configure a manual proxy with vxsure's IP address and port. Most browsers built on the system network stack (Edge, Chrome) pick this up automatically.
- **macOS** — System Settings → Network → (the active connection) → Details → Proxies → enable Web Proxy (HTTP) and Secure Web Proxy (HTTPS), each with vxsure's IP address and port.
- **Firefox (any operating system)** — Settings → Network Settings → Manual proxy configuration → enter vxsure's IP address and port for HTTP, and either check "Also use this proxy for HTTPS" or configure the HTTPS field separately, depending on whether your deployment routes HTTP and HTTPS the same way.
- **Linux** — the exact settings vary by desktop environment; most browsers, along with many command-line tools, also honor the `http_proxy` and `https_proxy` environment variables.

> [!NOTE]
> Exact menu wording and navigation drift with OS and browser versions — if a path above doesn't match what you see on screen, search that OS or browser's current documentation for "proxy settings" rather than assuming vxsure changed something.

### Rolling this out to many clients

Configuring every browser by hand doesn't scale past a handful of machines. The common approaches:

- **Group Policy or MDM push** — push the same manual proxy setting described above to every managed machine centrally.
- **A separately hosted PAC file or WPAD record** — a proxy auto-configuration file that browsers fetch and evaluate, letting different destinations be routed differently, or letting clients fail over between proxies. vxsure does not generate or serve a PAC file itself — if you want this, you host the PAC file elsewhere (your own web server, or a WPAD DNS/DHCP record) and simply name vxsure's listen address as the proxy target inside it.
- **Transparent redirection** — skip client-side configuration entirely by redirecting traffic to vxsure at the network level. This requires its own separate setup and is not covered on this page.

### HTTPS Inspection and certificate trust

If **HTTPS Inspection** is enabled, vxsure decrypts HTTPS traffic in order to inspect it, then re-encrypts it with its own certificate before forwarding it to the client. Unless the client already trusts that certificate, the browser shows a certificate warning on every HTTPS site it visits through vxsure. Deploy vxsure's CA certificate into each client's trust store — again, Group Policy or MDM push is the usual way to do this at scale — before turning HTTPS Inspection on broadly.

> [!WARNING]
> Turning on HTTPS Inspection before clients trust the certificate breaks HTTPS browsing for everyone behind it, not just for one site. Test with one machine that already trusts the certificate before enabling it network-wide.

### FTP clients

An `ftp://` URL opened inside a browser follows the same explicit-proxy or transparent path as HTTP and HTTPS. A standalone FTP client needs its own proxy configuration, if it supports one at all — consult that client's own documentation for how to set it.

### Examples

#### Office LAN, explicit proxy, HTTP only for now

For example: vxsure listens on `10.0.0.5:8080`. The Access restrictions Allow entry for the LAN's address range grants **Proxy requests** and **HTTP requests**, with **CONNECT requests** and **Transparent proxying** both off. Each client's browser proxy setting is configured to `10.0.0.5:8080`.

**Result:** plain HTTP sites load normally through vxsure. An HTTPS site fails at the CONNECT stage until the **CONNECT requests** right is also granted to that entry.

#### No client configuration, transparent deployment

For example: the Access restrictions Allow entry for the LAN's address range grants **Transparent proxying** with **Proxy requests** off. Client browsers have no proxy configured at all — network-level redirection sends their traffic to vxsure instead.

**Result:** users browse normally with no visible proxy setting on their machines, and vxsure still applies policy because **Transparent proxying** is granted. If that right were off instead, this same traffic would be blocked even though nothing changed on any client.

### How to verify

1. From a configured client, browse to a plain HTTP test page, then open **Reports → Detailed logs** and confirm an entry appears for that client's IP address or username.
2. If nothing shows up at all, the request most likely never reached vxsure — recheck the proxy address and port on the client (or the network-level redirection, for a transparent deployment) before looking at Access restrictions or Access Profiles.
3. If an entry shows an access denial, check which right — **Proxy requests**, **HTTP requests**, **CONNECT requests**, or **Transparent proxying** — is missing on the Access restrictions entry that matched.
4. For an HTTPS Inspection certificate problem, a browser certificate-warning page (rather than a vxsure block page) points to the client not yet trusting vxsure's certificate, not to a policy misconfiguration.

### See also

[Access restrictions](Config-Access-Restrictions), [HTTPS Inspection](Config-HTTPS-Inspection), [Network settings](Config-Network-Settings), [FTP browsing](Config-FTP-Browsing), [Architecture and request pipeline](How-It-Works).

## What next?

* Understand the request path: [How-It-Works](How-It-Works)
* Build policy: [Access-and-Authentication](Access-and-Authentication), [Policies-and-Profiles](Policies-and-Profiles)
* Every Web UI section: [Configuration](Configuration)
