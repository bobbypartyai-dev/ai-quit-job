# ai-quit-job

**An open-source employment attorney + career coach. 14 markdown files. No retainer.**

Don't just quit. Leave with leverage.

---

## What this is

Most people quit their jobs emotionally. They give notice on a Tuesday, feel a brief rush of freedom, then spend the next six months piecing together what they left on the table. Conservative estimates put the average foregone value at $20,000–$80,000 — in uncollected severance, unvested equity, unpaid wages, or a legitimate legal claim that was never pursued because they never knew to look.

This repo is the systematic alternative. It combines the perspective of a career coach, a senior HR negotiator, and an employment attorney into a set of production-quality system prompts. You supply the situation. The agents provide the framework, the diagnostic questions, and the structured output.

The differentiator: the legal screener agents. Most career advice stops at resignation letters and LinkedIn posts. This repo asks the uncomfortable question first — does your employer owe you something? — before helping you craft a graceful exit. Most employers are counting on you never asking.

> See [DISCLAIMER.md](DISCLAIMER.md). The legal screeners are educational issue-spotting tools, not legal advice. For anything you intend to act on, consult a licensed employment attorney.

---

## Quickstart

**1. Pick an agent.** Browse the table below or go straight to `agents/`.

**2. Copy the file contents.**

**3. Paste into your LLM of choice** as the opening message. The agent will introduce itself and ask for what it needs.

**4. Describe your situation.**

### Example: Claude

Open a new conversation at [claude.ai](https://claude.ai), paste the full contents of `agents/before-you-quit.md`, then send:

```
I'm thinking about leaving my job in the next 60 days. I've been here
3.5 years, I'm a senior engineer, and I have an offer from another company.
Walk me through everything I should do before I give notice.
```

### Example: ChatGPT

Create a custom GPT at [chatgpt.com](https://chatgpt.com), paste any agent into the System prompt field. Or start a conversation and paste the agent directly.

### Example: Cursor / VS Code

Open any agent file, use "Add to context" or attach it in the AI chat pane. Tables and structured output render in markdown preview.

### Example: API

```python
import anthropic

with open("agents/legal-case-screener.md") as f:
    system = f.read()

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=4096,
    system=system,
    messages=[{"role": "user", "content": "I was laid off yesterday after reporting safety violations. Walk me through the screener."}]
)
```

---

## See it work: the severance that almost wasn't

From [`examples/leverage-severance.md`](examples/leverage-severance.md) — a mid-level marketing director at a tech company gets wind of upcoming layoffs. She runs through `agents/before-you-quit.md`, then `agents/legal-case-screener.md`, then `agents/severance-negotiator.md`.

The screener turns up a wage claim — two years of unpaid overtime she'd been misclassified away from. The severance negotiator gives her the framework:

```
Opening ask:   6 months base + COBRA + unvested RSUs accelerated
Leverage:      documented wage claim (FLSA, 3-year lookback, $18,400 in OT)
Walk-away:     3 months cash + COBRA + neutral reference
Final outcome: 4.5 months + COBRA + neutral reference + claim release

She left a $38,000 lawsuit. She took $22,500 and a clean exit.
That was the right call.
```

[Full walkthrough →](examples/leverage-severance.md)

---

## Agents

| Agent | Role |
|-------|------|
| [before-you-quit](agents/before-you-quit.md) | The pre-quit checklist — documentation, equity, benefits, legal preservation, reference lockdown |
| [resignation-letter](agents/resignation-letter.md) | Three tones: grace / professional / leverage — with framing guidance for each |
| [the-conversation](agents/the-conversation.md) | Script for telling your boss — what to say, what never to say, how to handle reactions |
| [counter-offer](agents/counter-offer.md) | Should you take the counter-offer? (Almost always no. Here's the framework.) |
| [severance-negotiator](agents/severance-negotiator.md) | What to ask for, how to ask, typical ranges by tenure and level, leverage levers |
| [exit-interview](agents/exit-interview.md) | What to say, what to never say, how to make it useful without burning bridges |
| [references-strategy](agents/references-strategy.md) | Locking in references before you go, managing bad references, reference verification |
| [benefits-rollover](agents/benefits-rollover.md) | 401(k), COBRA, equity vesting cliffs, FSA spend-down, last paycheck rules by state |
| [linkedin-announcement](agents/linkedin-announcement.md) | Multiple registers: graceful / excited / vague-but-professional / entrepreneurial |
| [non-compete-sniff-test](agents/non-compete-sniff-test.md) | State-by-state enforceability primer, reasonable-scope analysis, what to do if yours bites |
| [legal-case-screener](agents/legal-case-screener.md) | Master triage — 20+ diagnostic questions, heat map of potential claims, routing to deeper screeners |
| [discrimination-screener](agents/discrimination-screener.md) | Title VII / ADA / ADEA / GINA / state-equivalents — protected class, adverse action, nexus |
| [retaliation-screener](agents/retaliation-screener.md) | Protected activity → adverse action timeline, causation analysis, damages framework |
| [wage-theft-screener](agents/wage-theft-screener.md) | FLSA misclassification, unpaid overtime, off-the-clock work, missed breaks, tip theft |
| [hostile-work-environment-screener](agents/hostile-work-environment-screener.md) | Severity / pervasiveness framework, employer liability analysis, documentation checklist |
| [wrongful-termination-screener](agents/wrongful-termination-screener.md) | At-will exceptions, constructive discharge, public policy violations, state-specific protections |
| [find-an-employment-lawyer](agents/find-an-employment-lawyer.md) | Contingency vs. hourly, free consultation playbook, NELA directory, what to bring |

---

## Workflows

Workflows chain agents together in sequence for a specific situation. Each workflow is a short file that tells you which agent to run at each step and what to hand off next.

| Workflow | What it covers |
|----------|---------------|
| [quit-with-grace](workflows/quit-with-grace.md) | Clean exit, no drama — optimize the relationship and the transition |
| [quit-with-leverage](workflows/quit-with-leverage.md) | Leave professionally but extract maximum value: severance, equity, references, timing |
| [quit-with-receipts](workflows/quit-with-receipts.md) | Suspect a legal claim → document → run the screeners → decide whether to negotiate or escalate |
| [they-fired-me](workflows/they-fired-me.md) | Freshly terminated — immediate steps, screener flow, severance review, next moves |

---

## Featured examples

| Example | What it shows |
|---------|--------------|
| [Clean grace quit](examples/clean-grace-quit.md) | Senior engineer with another offer — executes a flawless transition, locks references, rolls over benefits |
| [Leverage severance](examples/leverage-severance.md) | Mid-level director with layoff rumor — discovers an FLSA wage claim mid-screener, negotiates 4.5 months |
| [Case discovery](examples/case-discovery.md) | Someone who "just felt treated differently" — discrimination screener surfaces a pattern, EEOC timeline starts |

---

## FAQ

**Is this legal advice?**
No. The agents are educational tools for issue-spotting and informed decision-making. Nothing here creates an attorney-client relationship, constitutes a legal opinion, or should be relied upon as the basis for any employment, settlement, or litigation decision. Read [DISCLAIMER.md](DISCLAIMER.md). If you believe you have a legal claim, consult a licensed employment attorney immediately — many offer free consultations and work on contingency for strong claims.

**Which tools does this work with?**
Any LLM with a system prompt or context field. Claude (recommended), ChatGPT, Gemini, Cursor, and any tool that can accept a long markdown block. The structured output formats (tables, sections) render best in tools with markdown support. Larger models follow the output formats more reliably.

**How much of US employment law does this cover?**
The agents cover federal law (Title VII, ADA, ADEA, FLSA, FMLA, NLRA) with notes on common state variations, particularly California, New York, and New Jersey, which have significantly stronger employee protections. For state-specific advice, supplement with a state-specific agent or a licensed attorney.

**Why markdown and not Python or a framework?**
Because markdown files work everywhere. No dependencies, no runtime, no API keys, no Docker. Paste into any LLM tool that exists today and any one that will exist in two years.

**Can I use this commercially?**
Yes. MIT license. Fork it, white-label it, build products on top of it, use it in client work. Attribution appreciated but not required.

**What if my situation isn't covered?**
Tell the agent what you have and what you're missing. The agents are designed to work with partial information — they'll flag assumptions and note where missing facts would change the analysis. For unusual situations, `agents/legal-case-screener.md` is the best starting point and will route you to the right deeper agent.

**How accurate is this?**
The legal frameworks and career guidance reflect standard US employment law and practice. The agents cannot verify your facts, review your actual documents, assess witness credibility, or account for jurisdiction-specific nuances the way a licensed attorney can. For anything you intend to act on, verify with a professional.

**What about statutes of limitations?**
This is critical. Employment claims — especially EEOC charges — have strict and short filing deadlines (as few as 180 days from the discriminatory act). Do not use this repo as a reason to delay consulting an attorney if you believe you have a claim. See [DISCLAIMER.md](DISCLAIMER.md) for specifics.

---

## Contributing

Contributions welcome — read [CONTRIBUTING.md](CONTRIBUTING.md) for the quality bar before submitting. The bar is high on purpose.

High-priority gaps: WARN Act specialist, unemployment insurance strategy, state-specific legal screeners (California in particular), international employment law (the biggest contributor opportunity — see CONTRIBUTING.md).

---

## License and Disclaimer

[MIT License](LICENSE) — free to use, fork, and build on.

[DISCLAIMER.md](DISCLAIMER.md) — read this before using any agent in a real situation. Not legal advice. Not career counseling. Not a substitute for licensed professionals.

---

*US-focused in v1. International employment law variants are the highest-priority contributor opportunity — see [CONTRIBUTING.md](CONTRIBUTING.md).*

*Quit your job. Maybe sue them too. Open source.*
