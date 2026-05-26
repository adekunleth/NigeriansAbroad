# NigeriansAbroad

A community platform for the Nigerian diaspora — replacing fragmented WhatsApp groups and unsearchable Facebook communities with a structured, verified, persistent home. Currently serving Australia, Canada, and the United Kingdom.

**Status:** In active development · pre-launch
**Built by:** Adekunle AD

---

## The problem

Nigerians abroad currently coordinate community life across WhatsApp groups that fragment by city, tribe, and interest — unsearchable, unindexed, and ephemeral. Facebook groups have become low-trust as scams and algorithmic feeds compound. General-purpose forums like Reddit lack diaspora-specific context, and Nairaland — the closest cultural reference — anchors content to life in Nigeria rather than the experience of building a life elsewhere.

Nothing exists that is simultaneously persistent, structured by country and region, premium in tone, and trustworthy in a non-theatrical way. This platform is the attempt to fill that gap.

---

## What's built

### Multi-country architecture
One platform, one account, three branded country environments. Cloudflare's edge detects visitor country and routes accordingly; users can switch countries via a flag-pill dropdown that moves them fully into another country's environment with a clear "visiting" indicator and scoped permissions. The URL structure uses subfolders, not subdomains — consolidating SEO authority on a single domain so every backlink benefits every country page.

### Two-signal residency verification
Verification combines possession of a country-specific SIM (confirmed by Twilio SMS OTP to the country's mobile prefix) with physical presence at the moment of verification (confirmed via Cloudflare's `CF-IPCountry` header). A user in Lagos with a borrowed UK SIM is caught by the IP check. A user in London using a Nigerian SIM is caught by the prefix check. Either signal can be circumvented individually; both are difficult to fake simultaneously without effort that exceeds the value of a fake account.

The check fires only during verification — not on every login. A verified resident who travels does not lose their status.

### A trust model that means something specific
The platform draws an explicit line between residency plausibility and identity verification, and tells users which one verification provides:

> **What verification tells you:** this person probably lives in the country they say they live in.
> **What it does not tell you:** who they are, whether they are trustworthy, whether their advice is accurate, or what their intentions are.

Trust is layered — verification, post history and engagement, helpful-reply signals, and moderation each contribute. No single layer claims more than it can deliver. The Migration sections in particular needed this honesty: bad advice on visa applications has real financial and life consequences for people receiving it, and a generic "Verified" badge would have created trust the platform cannot actually back.

### Privacy-preserving phone handling
Phone numbers entered during verification are never stored. Only an irreversible HMAC hash is retained, used solely to prevent the same number from verifying multiple accounts. Users see this notice before they enter their number, not buried in a privacy policy after the fact.

### Per-country region mapping
Verified residents enter a location during signup — postcode for UK and AU, city for CA. The platform maps the input to the relevant region (UK regions, AU states, CA provinces) using curated reference data and assigns the user to their regional sub-community automatically.

### Anonymous posting with hard limits
Verified residents can post anonymously in designated sensitive sections, with an annual cap of three threads and three replies. Moderators can de-anonymise on report. The cap preserves the feature's value for genuinely sensitive topics while preventing it from becoming a sustained vehicle for abuse.

### Helpful-reply signals
A lightweight quality signal layer: members can mark a specific reply as "helpful" on consequential threads (migration, visa, official processes). Helpful replies bubble up; aggregate counts appear on a member's profile as behavioural reputation that complements verification. Deliberately not upvoting — single-purpose, non-gamified, attached to specific posts rather than to people in general.

### Data dashboards
Each country has a data dashboard showing where Nigerians live in that country, rendered as a live choropleth map. A scheduled job aggregates and anonymises resident-location data and pushes counts-per-region to the visualisation layer. Individual locations are never exposed; only aggregates per region.

### Conditional registration flow
The signup flow branches on whether the user identifies as a current resident. Non-residents register immediately and land on a success screen explaining what they can and can't do. Residents enter the verification path. Verification failure is not a dead end — users still get an account, with full path back to verification when they're physically in the country.

---

## How decisions were made

A selection of the substantive choices, included not for completeness but to give a sense of the reasoning style behind the rest of the work.

**Why XenForo, not Discourse.** Discourse is technically excellent, but its modern, spacious, chat-like layout is the opposite of the dense, chronological, text-first Nairaland feel that the target audience is fluent in. The platform inherits familiarity from a forum tradition the audience already trusts; choosing a more modern UX would have required users to learn a new pattern at the same time they're being asked to trust a new community.

**Why subfolders, not subdomains.** A subdomain architecture would have been operationally simpler. It was rejected because SEO authority would fragment across three properties — every backlink to the Australian community would not benefit the Canadian or UK communities. For a platform whose growth depends substantially on organic discovery for "Nigerians in [country]" search intent, splitting that authority would have meant doing three times the work for the same result. The accepted tradeoff: thread URLs use XenForo's default flat pattern rather than country-prefixed paths, because customising route filters at thread level would have created maintenance risk on every XenForo upgrade for marginal SEO benefit.

**Why US East, not Sydney.** The audience splits roughly UK-largest, Canada-second, Australia-third. Hosting in Sydney would have given ~20ms latency to AU users at the cost of ~250ms to UK users — punishing two-thirds of the audience for the benefit of one-third. US East gives reasonable latency to all three, and Cloudflare's edge cache handles static assets globally.

**Why managed hosting, not bare infrastructure.** Bare DigitalOcean is roughly $10/month cheaper than the managed equivalent but requires manually managing the LEMP stack, SSL renewal, security patching, and backup automation. For a single-operator project pre-launch, that ~$10/month buys back meaningful operational risk and time. The decision will be revisited when the platform reaches a scale that justifies a different cost-of-control tradeoff.

**Why "residency plausibility" framing, not "Verified" badge.** Detailed above. The most important product decision in the project, and one chosen against the easier path of letting users assume verification meant more than it does.

---

## What's deferred, and the triggers for revisiting

The launch scope is deliberately minimal. The following are documented in the backlog with the specific conditions under which they'll be revisited:

- **Bot defences beyond honeypot fields** — revisit if registration spam emerges
- **Twilio daily spending cap with auto-disable** — to ship before any public traffic
- **Cloudflare Workers paid tier** — when free-tier redirect rules become a constraint
- **Dedicated email service (Amazon SES)** — when new-domain deliverability becomes a bottleneck on Brevo
- **Object storage for attachments** — after attachment volume justifies it
- **Native mobile app** — not currently planned; on the radar
- **Analytics deployment** — after 200 verified members
- **Accessibility audit (WCAG 2.1 AA)** — before any major institutional outreach

The metric tracked weekly is verified members per country, not registrations or page views. It's the single signal for whether the platform is actually working.

The cost of running the platform at launch is roughly $24/month. Upgrade triggers — server tier, branding removal, dedicated email, CDN tier — are defined in advance against load and growth thresholds rather than provisioned reactively.

---

## Stack

XenForo 2.3 self-hosted · Cloudways-managed DigitalOcean · Cloudflare edge · Twilio · Brevo SMTP · Datawrapper · custom XenForo add-ons for verification, country-scoped permissions, region mapping, and anonymous posting · scheduled jobs for data pipeline · three-environment workflow (local / staging / production) via git.

Architecture documentation, custom add-on code, decision log, and reference datasets are maintained in a private repository.

---

## About

[Adekunle] — Product Manager, [Sydney]
