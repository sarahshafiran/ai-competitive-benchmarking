# AI-Assisted Competitive Benchmarking

A method for benchmarking competitors with a team of AI agents, where **the agents do the research and a person makes every call**. It works like a small research team: you are the research lead, the agents are your analysts.

**▶ Try the clickable demo:** https://sarahshafiran.github.io/ai-competitive-benchmarking/ (fictional data, about 2 minutes)

By Sarah Shafira Novianti · Product & UX, DDP Telkom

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

## Worked example (fictional)

*Everything in this example is made up to show the method. The product and the brands do not exist.*

**The situation.** A team is building **Bekal**, a weekly healthy-lunch subscription for office workers in Jakarta. They must decide whether to launch, and at what price.

### 1. The brief

- **Decision:** launch Bekal in Q2 or not, and the starting price.
- **Competitors:** Alpha Meals, Beta Bites, Gamma Kitchen, plus the status quo: ordering lunch from WhatsApp catering groups.
- **Framework:** business model, pricing, ordering flow, personalisation, delivery reliability, and what each means for Bekal.
- **Standard:** match the depth of a professional market research report.
- **Deadline:** two weeks; read by the product lead and the head of business.

### 2. A competitor profile (the pilot brand)

**Alpha Meals**

| Attribute | Finding | Evidence |
|---|---|---|
| Business model | Weekly subscription, 5 or 10 meals | Verified: pricing page, screenshot |
| Pricing | Rp45,000 to Rp55,000 per meal | Verified: pricing page, screenshot |
| Ordering flow | 4 screens from menu to payment; browsing needs no account | Verified: sign-up flow, 4 screenshots |
| Personalisation | Calorie and allergy filters; no plan built around a personal goal | Verified: menu page |
| Delivery reliability | Claims "on time or free"; no public data to check it | Not verifiable |
| What this means for Bekal | The price anchor is set; goal-based meal plans are an open gap | Insight |

This pilot got the longest review: the first draft called delivery "reliable" without a source. It was changed to "not verifiable", and every later profile followed the same rule.

### 3. The comparison

| | Alpha Meals | Beta Bites | Gamma Kitchen | WhatsApp catering |
|---|---|---|---|---|
| Price per meal | Rp45k to 55k | Rp38k to 42k | Not published | Rp25k to 35k |
| Ordering flow | Strong | Average | Strong | Weak (manual chat) |
| Personalisation | Average | Weak | Strong | None |
| Delivery reliability | Not verifiable | Not verifiable | Not verifiable | Varies |

Delivery reliability gets no score: more than half of its criteria could not be checked, and the report says so.

### 4. The storyline the agent proposed

1. Office workers already pay Rp25k to 55k per meal. Price is not the barrier; effort is.
2. Everyone sells menus. Nobody plans meals around a personal goal.
3. Bekal can win with goal-based plans at Rp42k to 48k per meal.
4. Risk: delivery reliability is unproven for everyone, so test it in one pilot area first.

### 5. Questions the agent asked (as answer cards)

- *Gamma Kitchen's price: estimate it from third-party listings, or leave it as not published?* → Estimate and mark it / Leave it
- *Approve the storyline above before I build the deck?* → Approve / Change point 3 / Discuss first

## Tips

- Spend the most review time on the pilot. Every later profile copies its standard.
- Answer the agent's questions on the cards instead of in long messages; it continues right away.
- If a profile reads generic, ask for evidence: "show the screenshot", "quote the page", "mark what you could not verify".
- Keep internal numbers and strategy out of anything you share outside the team.

## Tools

The agents run on the [Multica](https://multica.ai) agent platform (Claude and GPT models) and are managed through [Kantor Virtual](https://github.com/sarahshafiran/kantor-virtual), a visual office where people see, review and approve agent work.

## License

MIT
