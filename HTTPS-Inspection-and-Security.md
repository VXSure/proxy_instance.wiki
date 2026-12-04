# HTTPS Inspection and Security

HTTPS Inspection decides whether a CONNECT tunnel is decrypted; the scanners then examine requests and responses. Scanners only inspect fully buffered responses (see [How-It-Works](How-It-Works#buffering)).

## Contents

* [HTTPS Inspection](#https-inspection) — full reference: [Config-HTTPS-Inspection](Config-HTTPS-Inspection)
* [Clam Antivirus](#clam-antivirus) — full reference: [Config-Clam-Antivirus](Config-Clam-Antivirus)
* [SqScan](#sqscan) — full reference: [Config-SqScan](Config-SqScan)
* [Image Analyzer](#image-analyzer) — full reference: [Config-Image-Analyzer](Config-Image-Analyzer)
* [DLP](#dlp) — full reference: [Config-DLP](Config-DLP)
* [ICAP](#icap) — full reference: [Config-ICAP](Config-ICAP)
* [DNS Blacklist](#dns-blacklist) — full reference: [Config-DNS-Blacklist](Config-DNS-Blacklist)

## HTTPS Inspection

**HTTPS Inspection** lets vxsure see what is actually happening inside encrypted traffic. Most phishing, malware delivery, and data exfiltration today travels over HTTPS, so a proxy that only sees an opaque CONNECT tunnel is blind to it — this section controls whether and how vxsure decrypts that traffic for inspection (Deep Scan), and how strictly it validates the destination site's SSL certificate before doing so.

Deep Scan works by terminating the client's TLS connection at vxsure — presenting a certificate signed by vxsure's own root CA — and separately connecting to the real destination and validating its certificate there, so the decrypted HTTP traffic in between can pass through every other filtering and inspection section normally. This requires a valid root CA certificate to be loaded from this appliance's activation; until that is in place, HTTPS Inspection has no active policy and every CONNECT is tunneled untouched, decrypted by nothing.

By default, general web traffic should be fully verified and fully inspected. The realistic exception is internal or development infrastructure whose certificates are self-signed, whose issuing chain is incomplete because the corporate root is not installed locally, or that is simply expired — common on internal dev/staging servers that were never meant to face the public internet. Rather than relaxing verification globally, an administrator should grant these specific relaxations only to the specific traffic that genuinely needs them, ideally scoped by a Request Type built for those internal hosts rather than opened up for everyone.

**Full reference:** [Config-HTTPS-Inspection](Config-HTTPS-Inspection) — step-by-step behaviour, schema fields, examples, and how to verify.

## Clam Antivirus

**Clam antivirus** sends the content of uploads and downloads to a ClamAV scanning daemon (`clamd`) and blocks the connection when a virus is detected. Use it to stop malware from reaching users' browsers (drive-by downloads, malicious attachments) and to stop infected files from leaving the network on the way out.

Clam antivirus is one of two built-in scan engines — the other is SqScan, an in-memory scanner that needs no external daemon. Many deployments run both, or add ICAP-based scanning, for defense in depth.

**Full reference:** [Config-Clam-Antivirus](Config-Clam-Antivirus) — step-by-step behaviour, schema fields, examples, and how to verify.

## SqScan

**SqScan** is vxsure's built-in, in-memory antivirus scanner for uploaded and downloaded content. Unlike Clam antivirus, it needs no external scanning daemon — scanning happens inside vxsure itself. When malware is detected, the connection is hard-blocked (**DO NOT BYPASS**) with no continue option, regardless of any bypass right the connection holds.

Use the **sqscan status** panel in the Web UI to confirm the scanner is Ready and that its signatures are current before relying on it. See also Clam antivirus and ICAP for additional scanning layers.

**Full reference:** [Config-SqScan](Config-SqScan) — step-by-step behaviour, schema fields, examples, and how to verify.

## Image Analyzer

**Image analyzer** scores image content in both downloads and uploads and blocks or flags images the scoring engine considers inappropriate. It exists to keep unwanted image content (for example, adult material) off the network — useful both for blocking what users download and for stopping the same kind of content from being uploaded through the proxy.

Blocked images are normally replaced with a template — by default, a plain checkered placeholder image.

**Full reference:** [Config-Image-Analyzer](Config-Image-Analyzer) — step-by-step behaviour, schema fields, examples, and how to verify.

## DLP

**DLP** (Data Loss Prevention) inspects content that users **upload** — it does not look at downloads. It exists to stop sensitive data from leaving the network through file uploads, web forms, or webmail attachments, and it works in two layers that build on each other:

- **A MIME-based layer** — entries that match on the declared content type of an upload (a spreadsheet, a Word document, a PDF, an image, a zip archive, and so on) and set an Allow/Deny/hard-block action for it.
- **A content-inspection layer (OCR and document text extraction)** — unless the MIME layer already decided on a hard block, the actual text inside the upload is pulled out and scored against a list of keyword entries; crossing a configured score threshold escalates the outcome to a hard block regardless of what the MIME layer decided.

Because the MIME layer alone only looks at declared content type, administrators typically pair a MIME-based allow entry (for example, allowing spreadsheet uploads) with a matching restriction on which destinations that upload is allowed to reach, configured elsewhere in Access Profiles — otherwise, allowing a common upload type through DLP is effectively a blanket permission to upload that type anywhere, which defeats the purpose of a data-loss-prevention control.

**Full reference:** [Config-DLP](Config-DLP) — step-by-step behaviour, schema fields, examples, and how to verify.

## ICAP

**ICAP** sends HTTP request or response bodies to an external ICAP server for scanning or modification. It is the integration point for third-party security tools that speak the ICAP protocol — typical uses include an external antivirus engine, a dedicated DLP appliance, or content-adaptation services — letting vxsure delegate inspection to specialized scanners rather than relying only on its own built-in engines.

If Access restrictions grants a connection the **Bypass** setting for ICAP, ICAP processing is skipped entirely for that connection.

**Full reference:** [Config-ICAP](Config-ICAP) — step-by-step behaviour, schema fields, examples, and how to verify.

## DNS Blacklist

**DNS Blacklist** blocks requests to malicious or unauthorized destinations before vxsure ever fetches them, by checking the destination at DNS-resolution stage — earlier than Access Profiles' own category and request checks act, and well before any content from the destination is retrieved. This is a core anti-phishing and anti-malware control: it catches known-bad destinations by category (Malware, Phishing & Fraud, Botnets, Compromised, Hacking, Illegal Software, Anonymizers, Spam Sites, and the same content/compliance categories Access Profiles' Categories field uses, such as Nudity or Gambling), by country of the resolved server, and by classic external blocklist lookups — plus a set of heuristics that catch a brand-new malicious domain the category feed has not labeled yet.

That last point matters for a security administrator: category-based blocking alone always lags a newly-registered attack domain by however long it takes the categorization feed to see and label it. The uncategorized-domain heuristics in this section — unusually long hostnames, an unusual number of distinct hosts under one uncategorized domain, and homograph (lookalike-character) detection — exist specifically to close that gap, catching suspicious new domains on structural grounds before any external feed has categorized them at all.

**Full reference:** [Config-DNS-Blacklist](Config-DNS-Blacklist) — step-by-step behaviour, schema fields, examples, and how to verify.
