# AI-Assisted Competitive Benchmarking

A method for benchmarking competitors with a team of AI agents, where **the agents do the research and a person makes every call**. It works like a small research team: you are the research lead, the agents are your analysts.

**▶ Try the demo:** https://sarahshafiran.github.io/ai-competitive-benchmarking/ — run the flow as the research lead, or jump to the results of a real benchmark of Google Forms, Typeform and Tally.

By Sarah Shafira Novianti · Product & UX, DDP Telkom

---

## When to use this

This method is built for **digital products**: apps, SaaS tools and online platforms, where competitors show a lot of what matters on their public pages.

**Good fit**

| Question | Examples |
|---|---|
| Should we build or launch this product? | A go / no-go before a new app or platform |
| How should we price and package it? | Free plan or not, which tier limits, local or USD pricing |
| Where can we stand out? | Features everyone has (parity) versus gaps nobody fills |
| How do competitors handle a key flow? | Sign-up, onboarding, checkout, payments, reporting |
| How strong are competitors' AI features? | AI form creation, AI summaries, AI assistants |

It works best when competitors publish their pricing, features, help docs and sign-up flows, so agents can capture real evidence and screenshots.

**Not a good fit, or only part of the answer**

- **Physical products and offline services**, where the evidence is in stores, contracts or field visits.
- **Market size and revenue figures**, which need paid databases or financial filings.
- **How users feel about a product.** Public pages show what a product offers, not why people choose it. Pair the benchmark with user interviews or reviews.
- **Internal or enterprise tools** with no public pages, demos or pricing.

---

## The concept

The agents collect public evidence, take screenshots, fill in competitor profiles and draft the synthesis. You set the question, the method and the quality bar, and you approve every step before the next one starts.

Three ideas make it work:

- **One framework for every brand.** Each competitor is profiled with the same attributes, so the results can be compared side by side.
- **Evidence first.** Every finding points to its source: a screenshot, a quoted page, a URL with a date. What cannot be verified is marked as such, never guessed.
- **People decide at gates.** The agents never jump ahead. The brief, the pilot, each brand, the storyline and the final version all wait for your approval.

## How the flow works

![Agents do the research; you approve at every gate](docs/flow.svg)

The pilot is the most important gate: it sets the standard for every brand after it. If it is not good enough, ask for changes until it is, and only then let the other brands start.

## Who does what

| Role | Does |
|---|---|
| **You** (research lead) | Write the brief, approve the framework and the pilot, answer the agents' questions, approve each brand, the storyline and the final version |
| **Research agent** | Researches one competitor per task, fills the profile, takes screenshots, logs sources, drafts the synthesis and the storyline |
| **Screenshot tool** | Captures real pages (product, pricing, sign-up) as evidence |
| **Humanizer agent** | Rewrites Indonesian text so it reads naturally for local readers |
| **[Kantor Virtual](https://github.com/sarahshafiran/kantor-virtual)** | Shows every task in one place: who is working, what waits for you, and each agent's summary and questions as answer cards |

## How to use it

1. **Create the benchmark task** and assign it to the research agent. Write the brief (template below).
2. **Agree on the framework.** The agent proposes the competitors and the scoring framework. Answer its questions and approve.
3. **Review the pilot brand.** The agent profiles one competitor end to end. Compare it with a good example report, and ask for changes until it meets the standard.
4. **Let the other brands run one at a time.** Each brand is its own task. When you approve one, the next starts on its own, so each profile gets full attention.
5. **Approve the storyline.** Before any slide is made, the agent proposes the key message and the structure. Change it until it tells the story you need.
6. **Get the report and deck.** The agent builds them from the approved storyline. A humanizer agent does a final language pass, then you approve the final version.

### What to write in the brief

- **The decision** the benchmark must inform (for example: go or no-go, pricing, which segment first).
- **The competitors**, including the status quo: what users do today without a dedicated product (spreadsheets, forms, existing portals).
- **The framework**: the attributes every profile must cover.
- **The standard**: one or two example reports the output should match.
- **The deadline** and who will read the result.

### What every competitor profile covers

- Business model and target segment
- Pricing and packaging (marked when not published)
- Coverage of the user's full workflow
- AI features
- UX of the key screens, with screenshots
- Performance and reliability
- What this means for our product

### Evidence rules

- Every finding carries a label for how strong its evidence is: **Verified**, **Inferred** or **Not verifiable** from public data.
- If more than half of a dimension's criteria cannot be verified, that dimension gets no score, and no overall index is calculated. The report says so openly.
- Screenshots and quoted sources sit next to the findings they support.
- Prices that are not published are estimated from plan limits, billing models or third-party listings, and marked as estimated.

## Worked example: three real form builders

*The product under study, **Isian**, is fictional. The competitor data is real, taken from each vendor's public pages on 1 December 2026. Prices change, so check the sources before reusing any figure.*

**The situation.** A team is planning **Isian**, an online form builder for Indonesian small businesses. They must decide whether to build it, and how to position it.

### 1. The brief

- **Decision:** build Isian or not, and how to position it.
- **Competitors:** Google Forms, Typeform and Tally.
- **Framework:** free plan, entry price, response limits, payments in forms, logic, branding, language support, and what each means for Isian.
- **Evidence rule:** only the vendors' own public pages count as verified.
- **Standard:** the depth of a professional product benchmark, with screenshots.

### 2. The pilot profile: Typeform

![Typeform pricing page, 1 Dec 2026](docs/shots/typeform-pricing.png)

| Attribute | Finding | Evidence |
|---|---|---|
| Entry price | US$28 a month, billed yearly (Basic) | Verified: [pricing page](https://www.typeform.com/pricing/) |
| Response limits | 100 a month on Basic, 1,000 on Plus, 10,000 on Business | Verified: pricing page |
| Payments in forms | "Accept payments" in the plan features | Verified: pricing page |
| Local payment methods | No mention of QRIS or e-wallets | Not verified |
| What this means for Isian | Sets the design bar; response caps hurt businesses with many customers | Insight |

The pilot's first draft said Typeform "supports Indonesian payment methods" without a source. In review it became "Not verified", and every later profile followed the same rule.

### 3. The comparison

| | Google Forms | Typeform | Tally |
|---|---|---|---|
| Free plan | Free with a Google account | Free plan, limited | Unlimited forms and submissions (fair use) |
| Entry paid price | Bundled in Google Workspace (not verified) | US$28 / month, billed yearly | US$24 / month, billed monthly |
| Response limits | None stated (not verified) | 100 a month on Basic | Unlimited on the free plan |
| Payments in forms | Not shown (not verified) | Yes | Yes, on the free plan |
| Logic and calculations | Custom flows and quizzes | Yes | Yes, free |
| Remove branding | Nothing to remove | From Plus | From Pro |
| Local payment methods | Not verified | Not verified | Not verified |

Sources: [Google Forms](https://workspace.google.com/products/forms/) · [Typeform pricing](https://www.typeform.com/pricing/) · [Tally pricing](https://tally.so/pricing), all read on 1 Dec 2026. Screenshots are in [`docs/shots`](docs/shots).

### 4. The storyline the agent proposed

1. Free is the norm: Google Forms and Tally cost nothing for most small businesses.
2. Paid tiers are in US dollars, from US$24 a month (Tally Pro) to US$91 a month (Typeform Business, billed yearly).
3. No vendor page mentions local payments or WhatsApp confirmations. That is the opening.
4. Recommendation: **Go, with conditions.** Test willingness to pay for local payments before building.

### 5. Questions the agent asked (as answer cards)

- *Google Forms' price: look up Workspace pricing, or leave it as bundled?* → Leave it as bundled / Look it up
- *Approve this storyline before I build the report?* → Approve / Change point 4

The full result, with all three profiles and the recommendation, is in the [demo's results view](https://sarahshafiran.github.io/ai-competitive-benchmarking/#results).

## Tips

- Spend the most review time on the pilot. Every later profile copies its standard.
- Answer the agent's questions on the cards instead of in long messages; it continues right away.
- If a profile reads generic, ask for evidence: "show the screenshot", "quote the page", "mark what you could not verify".
- Keep internal numbers and strategy out of anything you share outside the team.

## Tools

The agents run on the [Multica](https://multica.ai) agent platform (Claude and GPT models) and are managed through [Kantor Virtual](https://github.com/sarahshafiran/kantor-virtual), a visual office where people see, review and approve agent work.

## License

MIT
