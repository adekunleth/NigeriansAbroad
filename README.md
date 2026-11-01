# NigeriansAbroad

**A verified, searchable, country-by-country home for the Nigerian diaspora.** It sits alongside the WhatsApp groups and Facebook pages where community life happens today, and adds what they can't offer: persistence, structure, local relevance and honest trust signals. It serves Australia, Canada and the United Kingdom, launching Australia first.

**Status:** live in pre-launch (Australia-first) · **Product, strategy and delivery:** Adekunle AD · [nigeriansabroad.com](https://nigeriansabroad.com)

---

## At a glance

Nigerians abroad rely on community knowledge to settle: visas, jobs, housing, schools, hair, food, faith and events. Today that knowledge lives in chat groups and social feeds, where it can't be found, can't be trusted, and disappears within days.

NigeriansAbroad bets that a structured, persistent, verified community, organised by country and region, makes that knowledge compound instead of evaporating, and that searchable answers will then bring in new members organically. Four things set it apart:
- residency verification that claims exactly what it can prove and no more;
- privacy by architecture, so phone numbers are never stored;
- local structure down to state, province and region;
- a familiar forum format the audience already trusts.

The north-star metric is weekly growth in *verified members* per country, not registrations or page views. The platform is built and running. Launch is gated on community seeding, which early data showed is an *activation* problem rather than an acquisition one (see [What the data taught me](#what-the-data-taught-me)).

---

## The problem

### The moments that matter

People don't join a diaspora community out of curiosity. They join at moments of need, and each moment carries a different question.

**Considering a move.** Someone asks which visa to choose, how long it takes and what it really costs. They post in a WhatsApp group, get ten conflicting answers, and a week later the thread is buried under 400 messages.

**Just arrived.** They need a GP, a church, a barber who can cut their hair, a Nigerian shop. The same questions get asked and answered again every week, in every group, in every city.

**Building a career.** They want to know who's hiring, whether their qualification transfers, and whether anyone can refer them. Referrals pass between friends of friends, and most people never hear about them.

**Staying connected.** They want to know what's on near them this month. Events go out as flyers in groups people have muted, and get discovered the week after.

**Being safe.** Underneath all of this sits one question: is this person, agent or offer genuine? Today trust goes to whoever sounds confident, and scams thrive in exactly these spaces.

### Why the existing options fall short

| | Searchable | Persistent | Local structure | Trust signal | Built for life *abroad* |
|---|:---:|:---:|:---:|:---:|:---:|
| **WhatsApp groups** | ✗ | ✗ (scrolls away) | Fragmented by city and tribe | Personal acquaintance only | ✓ |
| **Facebook groups** | Poor | Partly | Varies | Low; scams and algorithmic feeds | ✓ |
| **Reddit and general forums** | ✓ | ✓ | ✗ | Anonymous | ✗ no diaspora context |
| **Nairaland** | ✓ | ✓ | ✗ | Anonymous | ✗ anchored to life in Nigeria |
| **Instagram / TikTok** | ✗ | ✗ | ✗ | Influencer-driven | Partly |

**WhatsApp** is where the community actually lives, but it was built for conversation, not knowledge. Answers scroll away, groups fragment by city and tribe, and trust extends only as far as personal acquaintance. **Facebook groups** keep content a little longer, but search is poor and trust has worn thin under scams and algorithmic feeds. **Reddit and general forums** are searchable and persistent but lack diaspora context and local structure, and everyone is anonymous. **Nairaland**, the closest cultural reference, has the right tone, but it is anchored to life in Nigeria rather than to building a life somewhere else. **Instagram and TikTok** are influencer-driven and ephemeral.

Nothing is at once **persistent, searchable, organised by country and region, and honest about who you're talking to**. That gap is the product.

---

## The opportunity

**For members**, it's one place where the answer to "how do I get my parents a visitor visa?" is written once, refined by people who've done it, and findable by the next person on Google. Members get a local sub-community (their own state, province or region) without the noise of a national group, and they hear about events near them before those events happen, not after.

**For community organisers**, meaning associations, churches, cultural groups and event organisers, it's a channel that persists. Each event gets a moderated listing, a forum thread for questions, reminders sent to interested members, and a place in a fortnightly email to that country's community.

**For the platform**, the opportunity is that forum content compounds in a way chat never can. Every good thread becomes a search result that brings in the next member at the exact moment they need help. Because everything sits on one domain, every backlink and every answer strengthens every country. The same playbook then repeats for new countries. A built-in interest-registration flow (USA, Germany and the UAE so far) triggers a country's launch once there's proven demand, so expansion follows evidence rather than ambition.

**Longer term**, the platform creates further options:
- a directory of credentialed migration professionals;
- a business and services directory per country (already live for Australia);
- aggregate community data (where Nigerians live, by state) of value to community bodies;
- a route to put the best discussions in front of new audiences on social video.

---

## Product principles

Six principles settled most of the hard decisions before they could become arguments.

**Claim only what you can prove.** Verification means "probably lives where they say they live", and nothing more is implied.

**Privacy by architecture, not by policy.** If the platform doesn't need to keep a piece of data, it is designed so that it can't keep it.

**Familiar beats novel.** The audience is fluent in dense, chronological, text-first forums. People shouldn't have to learn a new interface at the same moment they're being asked to trust a new community.

**Local is the unit of value.** A national community is too broad to be useful and city chat is too fragmented to persist. State, province or region is the useful level.

**Locked, never hidden.** Members should always see what verification would unlock, with the reason explained where they meet it.

**Operable by one person.** Every recurring task is automated or monitored, and every scheduled system has a stop rule.

---

## How it solves the problem

### 1. One platform, three country communities

There is one account and one domain, with three branded country environments: Australia in green, Canada in red, the UK in navy. Cloudflare detects each visitor's country at the edge and routes them to their community. A flag-pill switcher lets anyone visit another country, with a clear "visiting" indicator and scoped permissions. Visiting verified members can post in the Migration sections, where an outside perspective helps, but not in another country's local discussions.

Migrants live across borders. Someone in London planning a move to Toronto should be able to ask Canadians directly, without diluting Canada's local conversations.

### 2. Residency verification with two independent signals

Verification needs two things at once. The first is a local SIM: the member receives an SMS one-time code, sent only to that country's mobile prefix (+61, +1 or +44, never +234). The second is being physically in the country at that moment, confirmed from Cloudflare's IP-country signal.

Someone in Lagos with a borrowed UK SIM fails the location check, and someone in London with a Nigerian number fails the prefix check. Either signal can be faked on its own; faking both together takes more effort than a fake account is worth.

The check runs **once, at verification**, not at every login, so a verified resident who travels keeps their status. Failing verification isn't a dead end either: the person still gets an account, and a clear path to verify once they're in the country.

### 3. A trust model that says exactly what it means

Profiles show **"Verified Australia Resident"**, and never the member's state or suburb. The platform says plainly what that does and doesn't mean:

> **It tells you:** this person very probably lives in the country they say they do.
> **It does not tell you:** who they are, whether their advice is right, or what their intentions are.

That honesty matters most in the migration sections, where bad visa advice has real financial and life consequences. A generic "Verified" badge would have implied trust the platform can't back, so trust is built in layers instead: verification, posting history and moderation. Migration agents get a separate **Registered Professional** badge, which marks a regulatory credential and carries no commercial privileges. An agent who cold-messages members to solicit business loses the badge on the first report.

### 4. Phone numbers are never stored

The number a member enters for verification goes to the SMS provider and is then discarded. All the platform keeps is an irreversible keyed hash (HMAC-SHA-256, with the key held outside the database), used only to stop one number from verifying several accounts. Members see *"We do not persist your phone number to any storage"* **before** they type their number, not in a policy afterwards.

The same thinking runs through the rest of the platform. Direct-message contents are kept out of notification emails, error monitoring carries no personal data, and data dashboards never go below state level.

### 5. Local communities, assigned automatically

Members enter a postcode (Australia), city (Canada) or town (UK). Curated reference data maps that to their state, province or region, and they join the right sub-community automatically. Town and suburb are never shown publicly.

### 6. Resident sections that are locked, not hidden

Some spaces need a higher trust bar:
- **Local discussion:** verified residents only.
- **Relationships:** verified residents who have made 20 or more posts.
- **Direct messages:** only verified residents can start one.

These sections are always **visible but locked**, with the reason explained at the point of action. Hidden sections would make the community look empty to exactly the people deciding whether to join.

### 7. Events that reach people before they happen

Events are where a diaspora community becomes a real-world community, so they get a complete system:
- **Submission and moderation:** verified residents submit events, and moderators approve them.
- **Local times:** each event displays in its own region's time zone, with one-click calendar add.
- **A forum thread per event:** on approval, the event becomes a forum thread authored by the submitter in the right state's forum, so a question like "is there parking?" gets answered where everyone can see it.
- **Reminders:** members who press **I'm Interested** are reminded 7 days and 1 day before the event.
- **A fortnightly events email:** a personal-style note listing upcoming events in the member's own country. It is sent only when something new has been added, and carries its own one-click unsubscribe, independent of every other email the platform sends.

The email exists because the general activity digest stops after 180 days of inactivity, and most members are readers, not posters. Without a separate channel, a large share of the community would have stopped hearing about events at all. It shipped with a stop rule agreed in advance and an automatic results report, both described under [Measuring success](#measuring-success).

### 8. Knowledge that lasts

Each country has a Nairaland-style chronological feed, with featured and pinned threads, rather than a conventional forum index.

**Business directory.** Australia has a business and services directory organised by state and occupation.

**Wiki guides.** Australia and Canada have guides, embedded from Coda. The UK deliberately has none yet, because an empty guide is worse than no guide.

**Data dashboards.** Live choropleth maps show where Nigerians live, by state or province. Datawrapper pulls aggregated, state-level feeds from the platform, so individual locations are never exposed. A country's dashboard stays in "coming soon" until there are enough members for the numbers to mean something.

### 9. Built, but deliberately held back

Two features are fully built and switched off for launch. Holding them back was a decision, not a delay.

**Anonymous posting** is meant for genuinely sensitive topics. It's capped at three threads and three replies a year, and moderators always see the real author. It is held until there are trained moderators and a clear need, because anonymity in an under-moderated new community does more harm than good.

**Mark Helpful Reply** lets the original poster mark one reply as the answer. It is held because, at today's thread volumes, the signal would be too sparse to help, and an empty signal reads as "nobody helps here".

### 10. Room to grow

Members can request a **country change**, which an admin approves; their groups migrate automatically and the change is kept in an audit trail. The site **installs as an app** on phones and sends push notifications. An **interest-registration flow** for future countries, built and surfaced on demand, gives each new country a measurable launch trigger.

---

## Key decisions and trade-offs

These are a selection of substantive decisions, chosen to show the reasoning style. The full log has more than 250 entries.

**XenForo, not Discourse.** Discourse is technically excellent, but its spacious, chat-like layout is the opposite of the dense, chronological, text-first style this audience already trusts. Familiarity was worth more than modernity.

**One domain, no subdomains.** Subdomains would have been simpler to run, but they would have split search authority three ways: a backlink to the Australian community would do nothing for Canada or the UK. Growth depends on organic search for "Nigerians in [country]", so a single domain does a third of the work for the same result. The trade-off I accepted is that thread URLs follow XenForo's default flat pattern rather than country-prefixed paths, because custom thread routing would add upgrade risk for little SEO gain.

**US East hosting, not Sydney.** The audience is largest in the UK, then Canada, then Australia. Sydney would have given Australian users about 20ms of latency and UK users about 250ms. US East is reasonable for all three, and Cloudflare's edge serves static assets globally.

**Managed hosting over bare servers.** Managed hosting costs roughly $10 a month more, but it takes stack maintenance, SSL renewal, patching and backup automation off a one-person operation. I'll revisit it at a scale where control is worth more than time.

**Australia first, not three countries at once.** Three half-empty communities look abandoned; one active community looks like a place to be. Australia launches first as the flagship. Canada and the UK follow with the same playbook and evidence that it works.

**Seed before spend.** Before a planned paid acquisition push, the data showed people arriving and leaving within the hour (see below). So the campaign was re-sequenced to get a handful of real members writing before more traffic arrives. Spending money to fill an empty room only teaches more people that it's empty.

**A separate events email instead of a wider digest.** Widening the activity digest would have sent everything to everyone. A narrow events email with its own independent opt-out serves the readers who will never post, without spamming the ones who will.

**A stop rule for anything scheduled.** Anything that runs on a timer keeps running whether or not anyone wants it, so every scheduled system ships with a kill criterion and an automatic report. Features that only run when a person acts don't need one: if nobody uses them, nothing happens.

**"Residency plausibility", not a "Verified" badge.** This is the most important product decision in the project, and it was taken against the easier path of letting users assume verification means more than it does.

---

## What the data taught me

The most useful product insight so far came from launch data, not from building.

June 2026 was by far the biggest month for sign-ups, with **77 registrations**. Then **60%** of those people never returned after the hour they signed up in, only **12%** ever posted anything, and just **five people** were still active weeks later. Australian threads were averaging about **76 views each against less than one reply**. People were arriving and reading; they weren't staying or contributing.

The diagnosis was that the constraint was **activation, not acquisition**. More traffic would have repeated June at a larger scale. So the response changed course:
- paid acquisition was re-sequenced behind community seeding;
- founding contributors are recruited through personal, one-to-one invitations rather than broadcasts;
- a same-day reply rule makes sure a first post never meets silence;
- success is measured by contribution, not visits.

The launch blocker is now explicitly a *people* problem (10 or more distinct thread authors, every section populated, three moderators per country), and it's being worked as one.

---

## Measuring success

**The north star** is weekly growth in verified members per country. Verification is the commitment signal; registrations and page views flatter.

Beneath it sit three supporting measures:
- **Activation:** the share of new members who post or reply in their first week, because June showed that's where the funnel breaks.
- **Community health:** the number of distinct thread authors per country and of sections with two or more active threads. A community run by one voice isn't a community.
- **The events email's click rate per send,** which shows whether the email actually helps people, not just whether it was delivered.

**Guardrails** keep the growth honest: unsubscribes per send, spam and report volume, and moderator response time. Growth that erodes trust isn't growth.

**The events email has a stop rule agreed in advance.** After every fourth send to a country, it pauses if, on average, fewer than 2% of recipients clicked, or if more than 5% unsubscribed after any single send. The results are emailed to me automatically three days after each send, so the decision never depends on someone remembering to check.

---

## Running it like a product, not a project

Most failures in a live product are quiet: something stops working and nobody notices. So the platform treats silent failure as a first-class risk.

Every decision is logged. More than 250 entries record what was decided, why, what was rejected, and which earlier decision each one supersedes.

The documentation checks itself. A verification script tests 17 claims in the project's operating guide against the live system (software versions, structural facts, email branding, legal pages and update status) and fails if any of them has drifted.

Monitors replace memory:
- a daily check emails me the day the software vendor publishes a security notice;
- a second alerts me if the CDN's network ranges change;
- a health check watches the data feeds;
- the events email reports its own results.

Each incident becomes a safeguard:
- **Email branding:** a software upgrade silently reverted it. The branding now lives in a layer upgrades can't overwrite, and a check guards it.
- **Security patches:** they went unapplied for seven weeks because nothing flagged them. Security notices now arrive by email the day they're published.
- **Legal pages:** an upgrade silently replaced the custom Privacy Policy and Terms with the vendor's defaults. Both were restored where upgrades can't reach them, and the verification script now fails if either loses its content.

Security works in layers:
- **SMS-fraud protection:** rate limits, a spend cap, and sending restricted to Australian, Canadian and UK numbers.
- **Accounts:** administrators use two-factor authentication.
- **Email:** authenticated with SPF, DKIM and DMARC.
- **Server:** accepts traffic only from the CDN.

As a quality baseline, Google PageSpeed (mobile, July 2026) scored the site 94 for Accessibility, 100 for Best Practices, 100 for SEO and 83 for Performance, with near-zero layout shift (0.018) and zero blocking time.

---

## Roadmap, and what triggers each step

Every next step has a trigger, so the order is set by evidence rather than enthusiasm:

| Step | Trigger |
|---|---|
| **Public launch, Australia** | 10 or more distinct thread authors, every section seeded, three moderators in place |
| **Canada and the UK** | Australia's playbook proven, and local founding contributors and moderators in place |
| **Registered Professional directory** (credentialed migration agents, re-verified annually) | Moderation capacity exists after launch |
| **Support and sensitive-matters sections** | A crisis playbook, trained moderators and legal review are all in place |
| **Privacy-friendly, cookie-free analytics** | 200 verified members |
| **New countries** (USA, Germany and the UAE so far) | 100 interest registrations for that country |
| **Anonymous posting** | Trained moderators |
| **Mark Helpful Reply** | Enough thread volume for the signal to mean something |
| **Social video pipeline** (thread → branded short video → TikTok, Instagram, Facebook, LinkedIn; designed and prototyped) | Enough good content to share |
| **Dedicated email provider** (Amazon SES) | Deliverability or cost requires it; Brevo performs well today |
| **Staging environment and certificate-based origin lock** | Launch has stabilised |

---

## Stack and cost

The platform runs on **XenForo 2.3** (self-hosted), extended by **four custom XenForo add-ons**:
- residency verification and country change;
- events;
- homepage, feed, directory and email;
- anonymous posting.

It's hosted on **Cloudways-managed DigitalOcean** in US East, behind **Cloudflare** for edge routing, security and CDN. **Twilio Verify** sends the SMS one-time codes, **Brevo** handles email, **Datawrapper** renders the data visualisations, **Coda** hosts the wiki guides, and **Sentry** provides privacy-safe error monitoring. The site is an installable **PWA** with push notifications.

Running costs are about **$24 a month** for hosting, plus usage-based SMS and email. Upgrade triggers for the server tier, email provider and CDN tier are defined in advance against growth thresholds rather than provisioned reactively.

---

## How it was built

NigeriansAbroad is a solo build. I own the problem framing, product strategy, design direction, prioritisation, trade-off decisions and launch sequencing, and I work with AI-assisted engineering (Claude Code) to implement and operate it. Working this way made product discipline more important, not less. Clear specifications, an explicit decision log, verifying outcomes rather than assuming them, and automated checks are what keep a fast build trustworthy.

*The architecture documentation, custom add-on code, decision log and reference datasets are kept in a private repository.*
