# Analytics Framework

Based on Lean Analytics (Alistair Croll & Benjamin Yoskovitz). The core idea: at any given moment, there is ONE number that matters more than all others. Finding it — and ignoring everything else until it moves — is what separates founders who learn fast from founders who drown in dashboards.

---

## The One Metric That Matters (OMTM)

At each stage of a business, one metric captures whether you're making progress. Everything else is noise until that metric is healthy.

How to choose it: the OMTM should be the number that, if it improved, would solve your most urgent problem. It changes as the business evolves. Early on, it's usually about whether anyone cares (engagement, retention). Later, it's about whether the economics work (revenue per user, acquisition cost).

The user shouldn't track 15 things on a dashboard. They should track one thing on a sticky note.

---

## Business Model Archetypes

Different business models have fundamentally different metrics. Identify which one the user's idea fits, then apply the right metrics. If the idea blends models, pick the dominant one.

### E-Commerce
Selling physical or digital goods directly.

Key metrics:
- **Conversion Rate** — Percentage of visitors who buy. Healthy: 2-5% depending on category. Below 1% means the offer, pricing, or traffic quality needs work.
- **Average Order Value (AOV)** — How much each buyer spends per transaction. Matters because acquisition cost is fixed per visitor — higher AOV means more margin per sale.
- **Customer Acquisition Cost (CAC)** — What you spend to get one buyer. If CAC exceeds the profit on a first order, you need repeat purchases to survive.
- **Repeat Purchase Rate** — What percentage of buyers come back. This is the difference between a business and a one-time transaction. Above 30% is strong for most categories.
- **Revenue Per Visitor** — Conversion rate times AOV. The single best indicator of whether the funnel is working.

### SaaS (Software as a Service)
Subscription software — users pay monthly or annually.

Key metrics:
- **Monthly Recurring Revenue (MRR)** — Total predictable revenue this month. The north star for any subscription business.
- **Churn Rate** — Percentage of subscribers who cancel per month. Under 5% monthly is acceptable early on. Under 2% is strong. Above 5% means the product isn't sticky enough.
- **Customer Lifetime Value (LTV)** — How much a subscriber pays over their entire relationship. LTV must be at least 3x CAC to build a sustainable business.
- **Activation Rate** — Percentage of signups who reach the "aha moment" — the point where they experience core value. If activation is low, people are signing up but not understanding the product.
- **Net Revenue Retention (NRR)** — Whether existing customers spend more over time (upsells) or less (downgrades + churn). Above 100% means the business grows even without new customers.

### Marketplace / Two-Sided Platform
Connecting buyers with sellers, hosts with guests, service providers with clients.

Key metrics:
- **Liquidity** — Are transactions actually happening? Measured as the percentage of listings that result in a transaction within a set time. This is the earliest sign of product-market fit for a marketplace.
- **Take Rate** — The percentage of each transaction the marketplace keeps. Typical: 10-20% for services, 5-15% for goods.
- **Supply-Side Metrics** — Number of active sellers/providers, time to first sale, repeat listing rate. The supply side is usually the hard side — if they're active and earning, the marketplace is working.
- **Demand-Side Metrics** — Search-to-purchase conversion, average time to transaction, repeat buyer rate.
- **Match Rate** — How often a search or request results in a successful match. Low match rate means supply-demand mismatch.

### Media / Content / Ad-Supported
Content platforms monetized through ads, sponsorships, or attention.

Key metrics:
- **Daily/Monthly Active Users (DAU/MAU)** — The audience size. DAU/MAU ratio indicates stickiness — above 0.5 means people use it most days.
- **Time on Site / Session Duration** — How engaged users are per visit. Longer sessions mean more ad inventory and deeper engagement.
- **Content Velocity** — How often new content is published. For UGC platforms, this measures community health.
- **Revenue Per Thousand Impressions (RPM)** — What each thousand page views earns. Indicates monetization efficiency.
- **Audience Growth Rate** — Weekly/monthly new unique visitors. If this flattens, the content strategy needs refreshing.

### User-Generated Content (UGC) Platform
Users create the content — social networks, review sites, community platforms.

Key metrics:
- **Creator-to-Consumer Ratio** — What percentage of users create vs. consume. Healthy ratios vary (1% creators on Reddit vs. 30% on a recipe site) but the ratio should be stable or growing.
- **Content Creation Rate** — How many pieces of content per active user per week/month.
- **Engagement Rate** — Likes, comments, shares per piece of content. Indicates whether the content resonates.
- **Retention (Day 1 / Day 7 / Day 30)** — What percentage of new users come back. Day 1 retention above 40% and Day 30 above 15% are reasonable benchmarks for consumer apps.
- **Network Density** — How connected are users to each other. More connections usually means higher retention.

---

## Stages and What to Measure When

### Stage 1: Empathy (Pre-Product)
You're still figuring out if the problem is real.
OMTM: **Number of problem interviews completed** — target 10-20 conversations.
Don't measure anything product-related yet. Measure learning velocity.

### Stage 2: Stickiness (Early Product)
You've built something. Do people come back?
OMTM: **Retention** — are users coming back after first use? If Day 7 retention is near zero, the product doesn't deliver enough value yet. Fix this before anything else.

### Stage 3: Virality (Growth)
People stay. Now, do they tell others?
OMTM: **Viral coefficient** — how many new users does each existing user bring? A coefficient of 0.5 means every 2 users bring 1 more. Above 1.0 is exponential (and rare). Even 0.3-0.5 meaningfully reduces acquisition costs.

### Stage 4: Revenue
The product works and grows. Does the money work?
OMTM: **Revenue per customer** or **LTV:CAC ratio**. The business needs to earn more from each customer than it costs to acquire them. A 3:1 LTV:CAC ratio is the classic benchmark.

### Stage 5: Scale
Everything works. Can it get bigger without breaking?
OMTM: **Varies by model** — margins, operational efficiency, market share. The bottleneck shifts from product to operations, hiring, and systems.

---

## Vanity Metrics — What to Ignore

Vanity metrics feel good but don't drive decisions. Common traps:

- **Total signups / downloads** — Cumulative numbers always go up. They tell you nothing about health. Track active users instead.
- **Page views** — Unless you're ad-supported, page views are meaningless without conversion context.
- **Social media followers** — Followers don't equal customers. Track engagement rate and conversion to your product instead.
- **"We're growing!"** without a denominator — 100% growth sounds impressive until you learn it's from 2 users to 4.

The test: "Does this number change how I act?" If not, stop looking at it.

---

## Leading vs. Lagging Indicators

**Lagging indicators** tell you what already happened — revenue, churn, monthly active users. Useful for reporting, but by the time they move, it's too late to react.

**Leading indicators** predict what's about to happen — activation rate (predicts retention), NPS/satisfaction scores (predict churn), signup rate (predicts revenue). Track leading indicators to steer; report lagging indicators to measure.

For any idea, identify one leading indicator the user can act on weekly.

---

## Practical Setup — How to Actually Track These Numbers

Most founders assume analytics means a complex dashboard. It doesn't. Here's what to set up at each stage, explained for someone who's never done this before.

### Pre-Product Stage (Interviews and Validation)
You don't need any software. A Google Sheet with these columns is enough:
- Date of conversation
- Who you talked to (name or anonymous label)
- What problem they described (in their words, not yours)
- What they're currently doing about it
- Whether they've paid for any solution before
- Your one-line takeaway

Update it after every interview. After 10 rows, patterns will jump out.

### Landing Page / Waitlist Stage
When you put up a landing page to test demand, add basic traffic tracking. Two options:

**Google Analytics (free)** — Create an account at analytics.google.com. It gives you a small code snippet (a few lines of JavaScript) to paste into your page's HTML. If you built with Lovable, Carrd, or similar tools, they have a field in settings where you paste your "GA tracking ID" — no code editing needed. This tells you: how many people visited, where they came from, and how many signed up.

**Plausible (free for personal use, $9/month otherwise)** — Simpler, more privacy-friendly alternative. Same idea: paste one line of code, get a clean dashboard showing visitors, sources, and conversions. Easier to read than Google Analytics if dashboards overwhelm you.

Either one takes 10-15 minutes to set up. You don't need both — pick one.

### Working Product Stage
Once people are using your product, you need to know what they do inside it — not just that they showed up. This is called "event tracking."

**PostHog (free up to 1 million events/month)** — Open source, generous free tier. You add their code snippet to your app (similar to Google Analytics), then define "events" — things like "user clicked Sign Up," "user completed onboarding," "user made first purchase." PostHog shows you funnels (where people drop off), retention curves (who comes back), and user paths. Best for most early-stage products.

**Mixpanel (free up to 20 million events/month)** — Similar to PostHog. Slightly more polished interface, slightly more complex setup. Good if your product has many user actions to track.

**Stripe Dashboard (free, built into Stripe)** — If you're charging money through Stripe, their dashboard already tracks MRR, churn, average revenue per customer, and LTV. No setup required — it's automatic when you use Stripe for payments.

For most founders at the early stage, the combination of one traffic tool (Google Analytics or Plausible) plus one product tool (PostHog or Mixpanel) plus Stripe for revenue covers everything. Total cost: $0.

### What "Setting Up Events" Actually Means
When people say "track an event," they mean: tell the analytics tool that something specific happened. In code, it looks like one line: `posthog.capture('user_signed_up')`. If you built your app with Lovable or Bolt, you can ask the AI to add event tracking — say "add PostHog tracking for signups, purchases, and returning users" and it will insert the right code. You don't need to understand the code; you need to know what actions matter and tell the tool to watch for them.

### How Often to Check
- **Weekly** is the right cadence for most early-stage founders. Set a recurring 15-minute block every Friday to review your numbers.
- **Daily** checking leads to overreacting to noise. A bad Tuesday doesn't mean anything. A bad month does.
- **Monthly** is too slow when you're iterating. You need to know within a week if a change you made helped or hurt.

---

## Synthesis Instructions

1. Identify the business model archetype for this idea — explain why it fits
2. Name the OMTM for where the user is right now (pre-product, they're at the Empathy stage)
3. List the 4-5 key metrics for their archetype with one-line explanations
4. Suggest a dead-simple tracking setup (spreadsheet columns or a free tool) they can start today
5. Name the 2-3 vanity metrics they should specifically ignore for this idea type
6. Identify one leading indicator and one lagging indicator specific to this idea
7. Keep it actionable — "set up a Google Sheet with these 5 columns and update it every Friday"
