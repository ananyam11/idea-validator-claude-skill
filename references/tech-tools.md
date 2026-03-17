# Tech Feasibility — Tools and Architecture

This tab must have a POINT OF VIEW. Do not list options like a catalog. Make a decisive recommendation: "This is your stack. Here's why. Here's where it breaks." The user should finish this tab knowing exactly what to build with — not weighing five alternatives.

The tone: explain tools to someone who may never have used an API. Be specific about WHAT each tool does for THIS idea, not generically. But do not write a narrative essay about how easy everything is — structure the output as diagrams, tables, and clear sections.

During generation, supplement this baseline with live web search for current pricing and any new tools.

---

## Build Platforms (Pick ONE for the user)

**Lovable** (lovable.dev) — Describe what you want in English, get a working web app. Generates real React code you own. Best for: landing pages, SaaS dashboards, marketplaces, internal tools. Strongest when the app is primarily web-based with standard UI patterns.

**Bolt.new** (bolt.new) — Similar to Lovable. Slightly more developer-oriented. Best for: quick prototypes and full-stack apps where you want more control over architecture.

**Replit** (replit.com) — Online coding environment with AI assistant. More hands-on than Lovable/Bolt. Best for: people willing to learn some code along the way.

**Cursor** (cursor.com) — AI-powered code editor. Most powerful but steepest learning curve. Best for: someone with some coding experience who wants full control.

**v0** (v0.dev) — Generates UI components from descriptions. Best for: individual screens or components, not full apps.

**Decision logic:** For non-technical users, recommend Lovable or Bolt. For "can follow tutorials," recommend Replit. For "some coding experience" or "developer," recommend Cursor. Pick ONE. Don't present all five.

---

## Backend and Database (Pick ONE for the user)

**Supabase** (supabase.com) — Open-source backend: database, auth, file storage, edge functions. Generous free tier. Best for: most apps that need user accounts and data storage.

**Firebase** (firebase.google.com) — Google's backend platform. Similar to Supabase. Best for: mobile-first apps or deep Google ecosystem integration.

**Decision logic:** Default to Supabase for web apps. Recommend Firebase for mobile-first or Google-heavy stacks.

---

## AI APIs

An API is like ordering from a menu — you send a request, get a result back. You don't need to understand the kitchen.

**Claude API** (anthropic.com) — Text generation, analysis, reasoning, document processing. Best general-purpose AI for understanding and generating text.

**OpenAI API** (openai.com) — Similar to Claude. Broadest integration ecosystem. Best for: image understanding, code generation, or when a specific integration requires it.

**ElevenLabs** (elevenlabs.io) — Text-to-speech, voice cloning, voice agents. Best for: any idea with a voice component.

**Hugging Face** (huggingface.co) — Library of thousands of specialized AI models. Sentiment analysis, image classification, translation, summarization. Many free to run.

**Decision logic:** If the idea involves text/reasoning, recommend Claude API. If voice, add ElevenLabs. If specialized ML (image recognition, classification), check Hugging Face first — it's often free. Only recommend multiple AI APIs if the idea genuinely needs different capabilities.

---

## MCPs (Model Context Protocol)

MCPs let AI tools talk to other software. Instead of copying data between apps, the AI reads from and writes to your tools directly.

Available connectors include: Google Calendar, Gmail, Google Drive, Slack, Salesforce, Asana, GitHub, Notion, and many more.

**When relevant:** If the idea involves automating workflows between existing tools (an AI assistant that reads emails, checks calendars, updates a CRM), MCPs eliminate most engineering work. Name the specific MCPs that matter for THIS idea and the workflow they enable.

**When irrelevant:** If the idea is a standalone app that doesn't integrate with existing business tools, MCPs aren't needed. Don't force them.

---

## Payments

**Stripe** (stripe.com) — Payment processing. If the idea charges money, use Stripe. Integration with no-code tools is standard. Card data never touches the user's server.

**Stripe Connect** (stripe.com/connect) — For marketplaces: splits payments between the platform and providers automatically.

---

## Hosting

**Vercel** (vercel.com) / **Netlify** (netlify.com) — Deploy web apps to a live URL. Free tiers available. If building with Lovable, hosting is included.

---

## Security

### What's Already Handled
Building with Lovable/Bolt/Replit: hosting security, SSL certificates, basic server protection — all automatic. Using Supabase/Firebase for auth: password hashing, session management, OAuth — built in. Using Stripe for payments: PCI compliance, card data security — handled.

### What the User Must Do
- Enable 2FA on every service (Stripe, hosting, domain, email). 5 minutes per service.
- Set API spending limits on Claude/OpenAI/any paid API. Prevents stolen keys running up bills.
- Use environment variables for secrets — never paste API keys in code. Lovable/Bolt/Replit/Vercel all have a "Secrets" settings section.

### Free Security Tools to Add
- **Cloudflare** (cloudflare.com) — Sits in front of the website, blocks DDoS/bots/SQL injection. Free tier. Setup: 15 minutes (point DNS to Cloudflare).
- **Snyk** (snyk.io) — Scans code dependencies for vulnerabilities. Free for small projects. Connect GitHub repo.
- **GitHub Dependabot** — Auto-checks for vulnerable packages. Enable in repo settings — one click.

### Security Checklist (customize per idea)
- All services have 2FA
- API keys stored as environment variables
- API spending limits set
- User auth handled by Supabase/Firebase (not custom-built)
- Payments through Stripe (card data never on your server)
- Cloudflare in front of domain
- Dependabot enabled on GitHub

---

## Cost Comparison Template

Generate for the user's specific idea:

| Stage | Users | Tools Needed | Estimated Monthly Cost |
|-------|-------|-------------|----------------------|
| MVP (just you) | 1-10 | [specific] | $X |
| Early traction | 10-100 | [specific + what changes] | $X |
| Growing | 100-1,000 | [specific + what upgrades] | $X |
| Scaling | 1,000-10,000 | [specific + what breaks/changes] | $X |

Use real pricing from web search. Be specific about what changes at each stage and why costs increase.

---

## Where the Stack Breaks

Be honest about limits. At what user count or complexity does this architecture fail? What would the next-stage architecture look like? What does it cost and does it require a developer?

Example: "At ~5,000 concurrent users, Supabase's free tier database hits connection limits. You'd need Supabase Pro ($25/month) or migrate to managed Postgres ($50-100/month). The migration is straightforward but takes a developer ~1 day."

---

## Synthesis Instructions

1. Make a DECISIVE stack recommendation — pick ONE build platform, ONE backend, and only the additional tools THIS idea needs
2. Explain why this stack fits THIS idea specifically
3. Build the architecture diagram with the recommended tools
4. Fill the cost table with real pricing
5. Name what breaks at scale and what the upgrade path looks like
6. Include the security checklist customized to this idea
7. Flag anything that genuinely requires a developer
8. All tools hyperlinked
