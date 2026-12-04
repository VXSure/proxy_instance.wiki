# Man Pages Index

The appliance ships 45 manual pages (`man vxsure`, `man vxsure-access`, and so on). Pages are installed under `/usr/share/man/manN/` by the package build. Section numbers: **1** user commands, **5** file formats and configuration sections, **7** overviews, **8** daemon and administration.

## man1 — Commands

| Man page | Description | Wiki page |
|---|---|---|
| `vxsure-tools(1)` | vxsure reports and support utilities | [Logging-and-Diagnostics](Logging-and-Diagnostics) |

## man8 — Administration

| Man page | Description | Wiki page |
|---|---|---|
| `vxsure(8)` | vxsure Secure Web Gateway proxy daemon | [Operations](Operations) |

## man7 — Overviews

| Man page | Description | Wiki page |
|---|---|---|
| `vxsure-auth(7)` | vxsure user authentication | [Access-and-Authentication](Access-and-Authentication) |
| `vxsure-debug-headers(7)` | diagnostic HTTP headers | [Logging-and-Diagnostics](Logging-and-Diagnostics) |
| `vxsure-feeds(7)` | cloud and categorisation feeds | [Integrations-and-Feeds](Integrations-and-Feeds) |
| `vxsure-integrations(7)` | external system integrations | [Integrations-and-Feeds](Integrations-and-Feeds) |
| `vxsure-logging(7)` | vxsure logs, log levels, and troubleshooting | [Logging-and-Diagnostics](Logging-and-Diagnostics) |
| `vxsure-sections(7)` | catalog of vxsure Web UI configuration sections | [Configuration](Configuration) |
| `vxsure(7)` | vxsure architecture and request pipeline | [How-It-Works](How-It-Works) |

## man5 — Configuration sections

| Man page | Description | Wiki page |
|---|---|---|
| `vxsure-access(5)` | Access Restrictions section | [Config-Access-Restrictions](Config-Access-Restrictions) |
| `vxsure-applicationSignatures(5)` | Application Signatures configuration | [Config-Application-Signatures](Config-Application-Signatures) |
| `vxsure-buitins(5)` | Suggested Profiles catalog | [Config-Suggested-Profiles](Config-Suggested-Profiles) |
| `vxsure-cache(5)` | Caching section | [Config-Caching](Config-Caching) |
| `vxsure-category-editor(5)` | Categorize Web-Sites application | [Config-Categorize-Web-Sites](Config-Categorize-Web-Sites) |
| `vxsure-clamav(5)` | Clam Antivirus section | [Config-Clam-Antivirus](Config-Clam-Antivirus) |
| `vxsure-contentSignatures(5)` | Content Signatures configuration | [Config-Content-Signatures](Config-Content-Signatures) |
| `vxsure-cookies-filtering(5)` | Cookie Filter section | [Config-Cookie-Filter](Config-Cookie-Filter) |
| `vxsure-dlp(5)` | Data Loss Prevention section | [Config-DLP](Config-DLP) |
| `vxsure-dnsbl(5)` | DNS Blacklist section | [Config-DNS-Blacklist](Config-DNS-Blacklist) |
| `vxsure-elevated(5)` | Elevated Privacy cross-site tracking protection | [Config-Elevated-Privacy](Config-Elevated-Privacy) |
| `vxsure-external(5)` | External applications integration | [Config-External-Applications](Config-External-Applications) |
| `vxsure-forward(5)` | Proxy chain upstream routing | [Config-Proxy-Chain](Config-Proxy-Chain) |
| `vxsure-ftp(5)` | FTP-over-HTTP gateway behavior | [Config-FTP-Browsing](Config-FTP-Browsing) |
| `vxsure-general(5)` | System configuration proxy identity and connection tuning | [Config-System-Configuration](Config-System-Configuration) |
| `vxsure-header-filtering(5)` | Header Filter removal and injection of HTTP headers | [Config-Header-Filter](Config-Header-Filter) |
| `vxsure-icap(5)` | external ICAP scanning and adaptation service integration | [Config-ICAP](Config-ICAP) |
| `vxsure-imgfilter(5)` | Image Analyzer content scoring | [Config-Image-Analyzer](Config-Image-Analyzer) |
| `vxsure-keywords-filtering(5)` | Text Analyzer cumulative keyword scoring | [Config-Text-Analyzer](Config-Text-Analyzer) |
| `vxsure-ldap(5)` | directory (LDAP/Active Directory) identity integration | [Config-Integrate-LDAP](Config-Integrate-LDAP) |
| `vxsure-limits(5)` | Speed Limits bandwidth, request, and transfer caps | [Config-Speed-Limits](Config-Speed-Limits) |
| `vxsure-network(5)` | Network Settings listen sockets and outbound interfaces | [Config-Network-Settings](Config-Network-Settings) |
| `vxsure-prefetch(5)` | Prefetch content into cache ahead of client requests | [Config-Prefetching](Config-Prefetching) |
| `vxsure-profiles(5)` | Access Profiles content-policy engine | [Config-Access-Profiles](Config-Access-Profiles) |
| `vxsure-redirect(5)` | URL redirection and internal rewrite policy | [Config-Redirect](Config-Redirect) |
| `vxsure-reqProfiles(5)` | Request Types request labeling | [Config-Request-Types](Config-Request-Types) |
| `vxsure-respProfiles(5)` | Response Types response labeling | [Config-Response-Types](Config-Response-Types) |
| `vxsure-rewrite(5)` | Content Modifier search-and-replace on headers and bodies | [Config-Content-Modifier](Config-Content-Modifier) |
| `vxsure-sqscan(5)` | SqScan built-in antivirus section | [Config-SqScan](Config-SqScan) |
| `vxsure-sslcert(5)` | HTTPS Inspection section | [Config-HTTPS-Inspection](Config-HTTPS-Inspection) |
| `vxsure-ssqore(5)` | SSqore URL categorization configuration | [Config-SSqore](Config-SSqore) |
| `vxsure-startup(5)` | appliance startup.ini tunables (not in sectionMaster) | [Operations](Operations) |
| `vxsure-subscription(5)` | Subscription and activation | [Config-Subscription](Config-Subscription) |
| `vxsure-templates(5)` | Templates section | [Config-Templates](Config-Templates) |
| `vxsure-timeProfiles(5)` | Time Profiler section | [Config-Time-Profiler](Config-Time-Profiler) |
| `vxsure-wccp(5)` | WCCP | [Config-WCCP](Config-WCCP) |

## CLI synopsis

**vxsure.8**

```
vxsure [-f]
vxsure -v
/etc/init.d/vxsure {start|stop|restart|status|foreground}
```

**vxsure-tools.1** — no synopsis section; see its DESCRIPTION in the man page.

## SEE ALSO cross-references

| Man page | SEE ALSO |
|---|---|
| `vxsure-tools(1)` | `vxsure(8)`, `vxsure-logging(7)`, `vxsure-templates(5)` |
| `vxsure(8)` | `vxsure(7)`, `vxsure-sections(7)`, `vxsure-access(5)`, `vxsure-startup(5)`, `vxsure-logging(7)` |
| `vxsure-auth(7)` | `vxsure-access(5)`, `vxsure-ldap(5)`, `vxsure-logging(7)`, `vxsure-profiles(5)` |
| `vxsure-debug-headers(7)` | `vxsure(7)`, `vxsure-general(5)`, `vxsure-logging(7)`, `vxsure-access(5)`, `vxsure-profiles(5)` |
| `vxsure-feeds(7)` | `vxsure-ssqore(5)`, `vxsure-category-editor(5)`, `vxsure-startup(5)` |
| `vxsure-integrations(7)` | `vxsure-ldap(5)`, `vxsure-auth(7)`, `vxsure-icap(5)`, `vxsure-wccp(5)` |
| `vxsure-logging(7)` | `vxsure(8)`, `vxsure(7)`, `vxsure-access(5)`, `vxsure-auth(7)`, `vxsure-profiles(5)`, `vxsure-debug-headers(7)`, `vxsure-tools(1)` |
| `vxsure-sections(7)` | `vxsure(7)` |
| `vxsure(7)` | `vxsure(8)`, `vxsure-sections(7)`, `vxsure-access(5)`, `vxsure-profiles(5)`, `vxsure-network(5)`, `vxsure-debug-headers(7)`, `vxsure-logging(7)` |
| `vxsure-access(5)` | `vxsure-profiles(5)`, `vxsure-ldap(5)`, `vxsure-dlp(5)`, `vxsure-auth(7)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-applicationSignatures(5)` | `vxsure-reqProfiles(5)`, `vxsure-profiles(5)`, `vxsure-subscription(5)`, `vxsure-feeds(7)`, `vxsure-logging(7)` |
| `vxsure-buitins(5)` | `vxsure-access(5)`, `vxsure-profiles(5)`, `vxsure-cookies-filtering(5)`, `vxsure(7)` |
| `vxsure-cache(5)` | `vxsure-forward(5)`, `vxsure-prefetch(5)`, `vxsure-profiles(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-category-editor(5)` | `vxsure-feeds(7)`, `vxsure-ssqore(5)`, `vxsure-profiles(5)`, `vxsure-reqProfiles(5)`, `vxsure-dnsbl(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-clamav(5)` | `vxsure-sqscan(5)`, `vxsure-icap(5)`, `vxsure-access(5)`, `vxsure-templates(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-contentSignatures(5)` | `vxsure-respProfiles(5)`, `vxsure-dlp(5)`, `vxsure-feeds(7)`, `vxsure-logging(7)` |
| `vxsure-cookies-filtering(5)` | `vxsure-header-filtering(5)`, `vxsure-access(5)`, `vxsure-profiles(5)`, `vxsure-debug-headers(7)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-dlp(5)` | `vxsure-access(5)`, `vxsure-profiles(5)`, `vxsure-templates(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-dnsbl(5)` | `vxsure-access(5)`, `vxsure-reqProfiles(5)`, `vxsure-category-editor(5)`, `vxsure-templates(5)`, `vxsure-debug-headers(7)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-elevated(5)` | `vxsure-header-filtering(5)`, `vxsure-cookies-filtering(5)`, `vxsure-profiles(5)`, `vxsure-debug-headers(7)`, `vxsure-logging(7)`, `vxsure(7)` |
| `vxsure-external(5)` | `vxsure-auth(7)`, `vxsure-access(5)`, `vxsure-profiles(5)`, `vxsure-logging(7)`, `vxsure(7)` |
| `vxsure-forward(5)` | `vxsure-access(5)`, `vxsure-cache(5)`, `vxsure-profiles(5)`, `vxsure-network(5)`, `vxsure(7)` |
| `vxsure-ftp(5)` | `vxsure-access(5)`, `vxsure-cache(5)`, `vxsure(7)` |
| `vxsure-general(5)` | `vxsure-access(5)`, `vxsure-profiles(5)`, `vxsure-debug-headers(7)`, `vxsure-network(5)`, `vxsure(7)` |
| `vxsure-header-filtering(5)` | `vxsure-dlp(5)`, `vxsure-cookies-filtering(5)`, `vxsure-profiles(5)`, `vxsure-access(5)`, `vxsure-debug-headers(7)`, `vxsure-logging(7)`, `vxsure(7)` |
| `vxsure-icap(5)` | `vxsure-access(5)`, `vxsure-dlp(5)`, `vxsure-clamav(5)`, `vxsure-integrations(7)`, `vxsure-logging(7)`, `vxsure(7)` |
| `vxsure-imgfilter(5)` | `vxsure-access(5)`, `vxsure-dlp(5)`, `vxsure-clamav(5)`, `vxsure-logging(7)`, `vxsure(7)` |
| `vxsure-keywords-filtering(5)` | `vxsure-access(5)`, `vxsure-header-filtering(5)`, `vxsure-cookies-filtering(5)`, `vxsure-dlp(5)`, `vxsure-logging(7)`, `vxsure(7)` |
| `vxsure-ldap(5)` | `vxsure-access(5)`, `vxsure-profiles(5)`, `vxsure-auth(7)`, `vxsure-logging(7)`, `vxsure(7)` |
| `vxsure-limits(5)` | `vxsure-access(5)`, `vxsure-profiles(5)`, `vxsure-cache(5)`, `vxsure-logging(7)`, `vxsure(7)` |
| `vxsure-network(5)` | `vxsure-access(5)`, `vxsure-startup(5)`, `vxsure-sslcert(5)`, `vxsure-wccp(5)`, `vxsure-logging(7)`, `vxsure(7)` |
| `vxsure-prefetch(5)` | `vxsure-cache(5)`, `vxsure-profiles(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-profiles(5)` | `vxsure-access(5)`, `vxsure-reqProfiles(5)`, `vxsure-respProfiles(5)`, `vxsure-timeProfiles(5)`, `vxsure-templates(5)`, `vxsure-category-editor(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-redirect(5)` | `vxsure-profiles(5)`, `vxsure-access(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-reqProfiles(5)` | `vxsure-profiles(5)`, `vxsure-respProfiles(5)`, `vxsure-applicationSignatures(5)`, `vxsure-redirect(5)`, `vxsure-cache(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-respProfiles(5)` | `vxsure-profiles(5)`, `vxsure-reqProfiles(5)`, `vxsure-sqscan(5)`, `vxsure-clamav(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-rewrite(5)` | `vxsure-profiles(5)`, `vxsure-header-filtering(5)`, `vxsure-cookies-filtering(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-sqscan(5)` | `vxsure-profiles(5)`, `vxsure-access(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-sslcert(5)` | `vxsure-profiles(5)`, `vxsure-access(5)`, `vxsure-reqProfiles(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-ssqore(5)` | `vxsure-feeds(7)`, `vxsure-profiles(5)`, `vxsure-category-editor(5)`, `vxsure-logging(7)` |
| `vxsure-startup(5)` | `vxsure(8)`, `vxsure-logging(7)`, `vxsure-auth(7)`, `vxsure-sslcert(5)`, `vxsure-feeds(7)` |
| `vxsure-subscription(5)` | `vxsure(8)`, `vxsure-applicationSignatures(5)`, `vxsure-header-filtering(5)`, `vxsure-feeds(7)`, `vxsure-tools(1)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-templates(5)` | `vxsure-profiles(5)`, `vxsure-access(5)`, `vxsure-reqProfiles(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-timeProfiles(5)` | `vxsure-profiles(5)`, `vxsure-access(5)`, `vxsure(7)`, `vxsure-logging(7)` |
| `vxsure-wccp(5)` | `vxsure(7)`, `vxsure-logging(7)`, `vxsure-profiles(5)` |
