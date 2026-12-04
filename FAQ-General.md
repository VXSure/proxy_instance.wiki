# FAQ: General

1. <a href="#q1">What is the difference between the Web UI and startup.ini?</a>
1. <a href="#q2">In what order should I configure sections?</a>
1. <a href="#q3">Is the configuration order the same as the request order?</a>
1. <a href="#q4">Which Web UI sections are not part of the live request pipeline?</a>
1. <a href="#q5">How are entries evaluated?</a>
1. <a href="#q6">What is Bypass?</a>

<a name="q1" />

## What is the difference between the Web UI and startup.ini?

Web UI policy (Access restrictions, Access Profiles, all filter and scanner sections) is edited day to day in the Web UI and mostly applies live. `startup.ini` holds process-level tunables edited on the appliance and needs a restart. See [How-It-Works](How-It-Works#layers) and [Operations](Operations).

<a name="q2" />

## In what order should I configure sections?

[Network settings](Config-Network-Settings) first, then [Access restrictions](Config-Access-Restrictions), then [Access Profiles](Config-Access-Profiles), and only then everything else (HTTPS Inspection, antivirus, filters, Caching), because each later stage depends on the people and labels the earlier ones establish.

<a name="q3" />

## Is the configuration order the same as the request order?

No. The runtime order loops back through some sections more than once per request (Access Profiles is evaluated several times); that repetition is normal. See the [pipeline](How-It-Works#pipeline).

<a name="q4" />

## Which Web UI sections are not part of the live request pipeline?

- **Subscription**, **Content Signatures**, and **Suggested Profiles** are not part of the live pipeline above: Subscription is a licensing/entitlement check that can interrupt the flow at the point noted in step 11, not a content-policy stage with its own list of entries; Content Signatures and Suggested Profiles exist as Web UI sections, but neither currently runs against a live request — there is nothing to place them at in this walk because nothing actually executes for them yet.
- **WCCP** governs how traffic reaches vxsure in the first place (network-level redirection so clients need no proxy setting of their own) — it is not a step in what happens *after* a request has already arrived, so it is not part of this walk either. Confirm its current working status in your build before relying on it for a transparent deployment.

<a name="q5" />

## How are entries evaluated?

Sections use dual allow/deny lists, first match, all matches, or last match. See [the evaluation table](How-It-Works#evaluation).

<a name="q6" />

## What is Bypass?

Access restrictions entries can grant **Bypass** for many modules (skipping them for matching clients), separate from the Access Profiles temporary bypass cookie (**Allow bypassing**). See [Config-Access-Restrictions](Config-Access-Restrictions).
