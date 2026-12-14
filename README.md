# Indie Project Plan: Thoughts on the "Survive as a Programmer in the AI Era" Post

> Source: a Facebook post (in Bangla) that tells developers facing layoffs or shrinking freelance rates to build their own products: Chrome extensions or micro-SaaS, offline mobile apps with ASO, casual games, and digital products or templates.

This document gives my honest take on each suggestion and turns the post into a plan we can act on.

---

## 1. Overall Verdict

**The direction is right. The framing is too optimistic.**

What the post gets right:
- Owning a product beats renting out your hours, especially as the price of hourly coding work falls.
- AI really has cut build time. One developer can now ship what used to take a small team.
- Shipping several small bets beats spending a year on one big idea.

Where it misleads:

| Claim in the post | Reality |
|---|---|
| "Passive income" | Nothing is passive at first. Support, updates, platform policy changes, payment problems and marketing take ongoing time. At best it becomes *semi-passive* after 6–18 months. |
| "Just 500 paid users" | 500 paying users usually means 10k–50k free users at a 1–5% conversion rate. Getting that many takes real distribution work. |
| "AI makes you a full-stack team" | AI makes **building** cheap, for **everyone**. So building is no longer the bottleneck. **Distribution and choosing the right niche** are. |
| "Launch 5–10 tools and one will click" | Only if each one gets a real launch and some marketing. Ten silent launches teach you less than two well-marketed ones. |
| "No client headaches" | You trade client headaches for customer support, refunds, chargebacks and app store reviews. |

**Key insight:** the reason clients now edit their own code with Claude applies to products too. If a product is easy to clone with AI, it will be cloned. Your advantage has to come from something AI can't copy cheaply: **a niche you understand deeply, distribution (an audience, SEO, ASO ranking), data, or trust.**

---

## 2. Each Suggestion, Assessed

### 2.1 Niche Chrome Extensions / Micro-SaaS ⭐ Recommended

**Score: 8/10**

Pros:
- Selling globally in USD brings strong income relative to BDT.
- The Chrome Web Store is a free discovery channel (developer registration is a one-time $5).
- Small scope: one problem, one feature, shippable in 1–3 weeks.
- Subscriptions build recurring revenue (MRR) that compounds over time.
- B2B niches (recruiters, Shopify sellers, real estate agents, SEO people) **will pay** $5–30/month.

Cons and risks:
- Payments from Bangladesh: Stripe isn't directly available. Use a **Merchant of Record** such as **Lemon Squeezy, Paddle or Gumroad**. They handle tax and VAT and pay out to Payoneer or a bank.
- Many extensions depend on another platform (LinkedIn, Gmail and so on), which can break the extension or ban it.
- Manifest V3 limits what extensions can do, and store review can be slow or arbitrary.
- Thin AI wrappers ("ChatGPT for X") are crowded and quickly copied.

How to win:
- Find pain points where people already complain: Reddit, Chrome Web Store reviews of competitors (1–3 star reviews are gold), Upwork job posts, and niche Facebook and Slack groups.
- Pick **workflow tools for people who earn money** over tools for consumers.
- Charge from day one. Free users won't tell you whether the product is viable.

### 2.2 Offline Mobile Utility Apps + ASO

**Score: 6.5/10**

Pros:
- ASO is a real, learnable skill, and organic installs cost nothing.
- Offline-first apps have almost no server costs.
- Local-language apps (Bangla) face little competition, which leaves room to rank.

Cons and risks:
- **New Google Play personal accounts must run a closed test with 12+ testers for 14 days** before going to production. Plan for this.
- Simple utilities (flashlight, QR scanner, converters) are saturated. Mostly old apps with huge install counts rank at the top.
- Revenue usually comes from ads, and ad income per user from South Asian users is very low. You need global users, or a premium/paid upgrade.
- Policy strikes can get the whole developer account banned.

How to win:
- Go **niche + global + paid upgrade**: for example, logbook or calculator apps for specific professions (nurses, electricians, pilots, farmers), study tools for specific exams.
- Do keyword research *before* building (tools like AppTweak or Appfigures, or manually checking autocomplete in the Play Store).
- One codebase, both stores: Flutter or React Native.

### 2.3 Casual Mobile Games

**Score: 4/10 (high risk)**

Pros:
- Huge audience, and AI does speed up game logic and prototyping.
- Hits can be very big.

Cons and risks:
- This is the most **hit-driven** of the four, and the outcomes are extremely uneven: most games earn nearly nothing.
- Hyper-casual games now **depend on paid user acquisition**. Organic discovery is rare, and studios with ad budgets dominate.
- Art, game feel, sound and retention tuning matter more than code, and AI is still weaker at those.
- Ad revenue needs large volume: ads earn roughly $2–15 per 1,000 views, and less in many regions.

My take: do this only if you **love making games**. Otherwise treat it as a side experiment, not a survival plan. Publishing deals (with studios that pay for the marketing) are a more realistic path than going fully solo.

### 2.4 Digital Products / Templates / Automation Scripts

**Score: 6/10 (good as a starter or side income)**

Pros:
- Fastest to ship (days), and no maintenance infrastructure.
- Great for testing whether people will pay you anything at all.
- Fits well with building in public and growing an audience.

Cons and risks:
- AI also makes templates easy to produce, so marketplaces (ThemeForest, Gumroad, Framer and Webflow marketplaces) are flooding.
- Prices are falling, and sales depend heavily on **your own audience**, not the marketplace.
- One-time sales, not recurring income.

How to win:
- Bundle with expertise: "n8n/Make automation pack for real-estate lead follow-up + setup video" beats "landing page template #4,312".
- Pair with content (YouTube, X, LinkedIn, Bangla dev communities). Content is how buyers find these products.

---

## 3. What the Post Leaves Out (but Matters Most)

1. **Distribution beats building.** Spend at least 50% of your time on marketing, SEO, ASO, community posts and outreach. Most developers spend about 5%.
2. **Validate before building.** Pre-sales, a waitlist landing page, or 10 real conversations with potential users.
3. **Build an audience in parallel.** Build in public on X, LinkedIn or YouTube. An audience makes every future launch easier.
4. **Financial runway.** Products take 6–12+ months to replace a salary. Keep some freelance or part-time work and wind it down gradually.
5. **Payment and legal setup for Bangladesh:**
   - Payoneer or Wise for receiving money
   - Lemon Squeezy, Paddle or Gumroad as Merchant of Record (no Stripe needed)
   - Google Play and App Store merchant accounts (both are supported in BD)
6. **Portfolio thinking.** Build reusable pieces (auth, billing, landing page kit, analytics) so product #2 through #10 ship much faster.
7. **Kill criteria.** Decide in advance: e.g. "if it isn't at $100 MRR in 90 days after launch with real marketing, move on."

---

## 4. Recommended Strategy

**Primary bet:** Micro-SaaS / Chrome extension in a B2B niche (recurring USD revenue).
**Secondary bet:** A niche offline mobile utility app with ASO and a paid upgrade.
**Starter or quick win:** One digital product (template or automation pack) to learn how to sell and to make your first dollar.
**Skip for now:** Casual games, unless you're passionate about them.

### Phased Roadmap (draft)

| Phase | Duration | Goal |
|---|---|---|
| 0. Setup | Week 1–2 | Payment stack (Payoneer + Lemon Squeezy/Paddle), Chrome and Play developer accounts, a reusable boilerplate, X/LinkedIn presence |
| 1. Idea research | Week 2–3 | Shortlist 10–20 ideas from real complaints and score them (see below) |
| 2. Quick win | Week 3–4 | Ship one digital product and get your first sale |
| 3. Product #1 | Week 4–8 | MVP extension or micro-SaaS, paid tier on day 1, launch on Product Hunt, Reddit and niche communities |
| 4. Product #2 | Month 3–4 | Mobile utility with ASO keyword research done first |
| 5. Iterate | Month 4–12 | Double down on whatever shows traction and kill the rest |

### Idea Scoring Template

Score each idea 1–5:

| Criterion | Question |
|---|---|
| Pain | Do people actively complain about this? |
| Willingness to pay | Is the user someone who earns money with this workflow? |
| Reach | Is there a free discovery channel (store search, SEO, community)? |
| Build effort | Can an MVP ship in under 3 weeks? |
| Defensibility | Is it hard to clone in a weekend with AI? |
| Founder fit | Do I understand this niche or care about it? |

Pick ideas scoring **22+ / 30**.

---

## 5. Team & Roles

### The Team

| Member | Experience | Availability | Est. hours/week |
|---|---|---|---|
| **Owner** | 20 years, non-coding | Very limited | ~3–5 h |
| **Senior Dev** | 5 years | Part-time | ~15–20 h (to confirm) |
| **Junior Dev** | 1 year | Full-time | ~40 h |

**Real capacity is about 1.5 developers and about 0.1 of a business person.** That shapes everything below.

### What This Team Is Good At

- **Someone works on it every day.** The full-time junior keeps momentum, which most side-project teams lack.
- **A senior safety net.** The 5-year dev can set the architecture and review code, so the AI-assisted output from the junior stays maintainable.
- **20 years of domain and network.** This is the most underrated asset. The owner likely knows industries, people and problems that are hard to find through Reddit research. **Pick niches where the owner already has insight or contacts.** That's the defensibility AI can't copy.

### Gaps and Risks

| Gap | Risk | Mitigation |
|---|---|---|
| Nobody owns marketing and distribution | Products ship and no one sees them (the #1 killer) | The junior spends about 30–40% of their time on distribution (ASO, SEO, community posts, launch) using AI. The owner contributes network intros. |
| The senior is part-time | Bottleneck on architecture and reviews | The senior defines the boilerplate and standards up front, then reviews asynchronously on a fixed schedule (e.g. 2 sessions a week) |
| The junior carries most of the load | Burnout, quality issues, security mistakes (auth, payments) | Use a proven boilerplate plus Merchant of Record billing (don't hand-roll payments). The senior owns anything security-related. |
| The owner has little time | Slow decisions and no clear direction | One **30-minute weekly sync**, plus a written decision log. The owner decides *what* and *for whom*; the team decides *how*. |
| Unclear incentives | Conflict if a product succeeds | **Agree on ownership and revenue share in writing before launch** (especially for the part-time senior and the junior) |

### Suggested Roles

**Owner: Product direction and business**
- Picks niches based on domain knowledge and network
- Does or arranges 5–10 customer conversations per idea (through intros)
- Sets the go/kill decision at checkpoints
- Handles business accounts (Payoneer, Lemon Squeezy/Paddle, developer accounts, legal)

**Senior Dev: Tech lead (part-time)**
- Chooses the stack and builds the **reusable boilerplate** (auth, billing, landing page, analytics)
- Owns architecture, security, and payment integration
- Reviews code twice a week and unblocks the junior
- Takes on hard technical spikes

**Junior Dev: Builder and growth (full-time)**
- Builds the MVPs with AI assistance (most of the coding)
- Owns launch execution: store listings, ASO keywords, screenshots, landing page copy
- Handles content and community: build-in-public posts, Reddit, Product Hunt, niche forums
- Handles first-line customer support and collects feedback
- *Grows fastest of the three here*: tie part of their compensation to results

### What Changes in the Strategy

1. **Build only one product at a time.** With 1.5 devs, 5–10 parallel launches isn't realistic. Run the sequence quick win → Product #1 → Product #2, with clear kill criteria.
2. **Prefer B2B micro-SaaS or extensions in the owner's domain.** Use his network for validation and first customers.
3. **Build the boilerplate first** (senior, weeks 1–2). It's what makes products 2 to N fast enough for the "many small bets" strategy.
4. **Plan the junior's time as about 60% building and 40% distribution.**
5. **Skip games entirely.** The team has no game experience and no art capacity.

### Weekly Cadence

| When | What | Who |
|---|---|---|
| Mon (30 min) | Weekly sync: metrics, decisions, priorities | All 3 |
| Tue & Thu | Code review and unblock sessions | Senior + Junior |
| Daily | Build + 1 distribution task | Junior |
| Fri | Short written update (shipped / learned / next) | Junior → all |

---

## 6. Next Steps / Open Questions

> Concrete project ideas for the owner: see [PROJECT-IDEAS.md](PROJECT-IDEAS.md)

- [ ] **What is the owner's 20 years of experience in?** (industry, domain, network). This decides the niche.
- [ ] What tech stack do the senior and junior know? (web, React, Flutter, backend, etc.)
- [ ] Confirm the senior's actual weekly hours
- [ ] Agree on ownership and revenue split in writing
- [ ] Define the team's skill stack and weekly time budget
- [ ] Decide on the income timeline: when do I need the first $ and the first $1k MRR?
- [ ] List niches I already know (past clients, industries, personal pain points)
- [ ] Brainstorm and score 20 ideas
- [ ] Set up the payment and developer accounts
- [ ] Pick the first quick-win digital product
