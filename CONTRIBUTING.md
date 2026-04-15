# Contributing to ai-quit-job

Contributions are welcome and appreciated. This is a community resource — the better the prompts, the more useful it is for everyone who uses it to navigate one of the highest-stakes decisions of their working life.

## What makes a good contribution

**Quality over quantity.** Each agent should reflect how a seasoned employment attorney or senior career coach actually thinks. Generic, hedged, boilerplate prompts get rejected. If an agent wouldn't impress a 15-year employment attorney, revise it.

A high-quality agent:
- Has a clearly defined methodology (not just vibes)
- Asks for the right inputs before proceeding
- Produces structured, consistent outputs
- Acknowledges its own limitations and edge cases
- Cites specific legal standards or frameworks where applicable
- Includes appropriate disclaimers, especially for any legal content

## Types of contributions we want

### New agents

- WARN Act specialist (mass layoff / plant closing notice rights)
- Unemployment insurance strategy (qualifying, appealing denials)
- Stock/RSU/option vesting specialist (detailed equity treatment at departure)
- FMLA / leave rights (medical leave protections and employer obligations)
- Whistleblower protections specialist
- Non-solicitation agreement analyzer (separate from non-compete)
- PIP survival / documentation guide (responding to performance improvement plans)
- Reference verification specialist (what employers can legally say)
- Background check rights (FCRA, adverse action notices)

### New workflows
- Layoff response workflow (WARN Act → severance → unemployment → job search)
- PIP-to-exit workflow (document, negotiate, decide)
- Whistleblower escalation workflow
- Hostile workplace escalation workflow (internal HR → EEOC → lawsuit)

### State-specific variants
The base legal screener agents describe federal law with general state notes. State-specific variants are extremely valuable:
- California employment law is dramatically different (at-will exceptions, PAGA, FEHA, non-compete ban)
- New York (NYCHRL, the strongest discrimination law in the country)
- Texas, Florida (limited employee protections; BATNA shifts significantly)
- Any state with specific wage-and-hour laws, predictive scheduling requirements, or stronger discrimination protections

### International employment law
This is the biggest contributor opportunity. US-centric v1 — international readers deserve equivalent coverage:
- UK (statutory redundancy pay, Employment Tribunals)
- Canada (provincial employment standards, constructive dismissal doctrine)
- Germany (Kündigungsschutzgesetz, Betriebsrat)
- Australia (Fair Work Act, unfair dismissal)
- Any jurisdiction with meaningful employment protections

### Example walkthroughs
Realistic, detailed examples are the repo's best marketing. Good examples:
- Use plausible but fictional scenarios (no real names, companies, or identifying details)
- Run a situation through the relevant agents and show the full output
- Capture the nuance: the situation that looked like discrimination but wasn't, the severance negotiation that almost failed, the EEOC charge that changed the math

## Contribution process

1. Fork the repo
2. Create a branch (`git checkout -b agent/warn-act`)
3. Write your agent or workflow
4. Test it: paste the prompt into Claude, ChatGPT, or your LLM of choice and verify the output quality
5. Open a pull request with a short description of what the agent does, how you tested it, and any limitations you're aware of

## Style guide

- Use `##` and `###` for sections within agent files
- Use tables for comparison outputs, scoring rubrics, and decision frameworks
- Use code blocks for diagnostic sequences and structured outputs
- Keep the tone professional, direct, and specific — these agents are domain experts, not assistants
- Include mandatory disclaimers for all legal-adjacent agents (see the legal screener agents for format)
- No emoji in agent prompts (tasteful use in README and docs is fine)

## Legal content guidelines

Legal screener agents must:
- Lead with the required disclaimer block (see `agents/legal-case-screener.md` for format)
- Describe standards for educational issue-spotting, not legal conclusions
- Direct users to licensed employment attorneys for actual advice
- Note applicable statutes of limitations prominently
- Call out state variation where it significantly changes the analysis

## Quality checklist before submitting

- [ ] Agent is 200+ lines with substantive content (not padding)
- [ ] Methodology section has specific legal standards, formulas, or decision criteria
- [ ] Output format is explicitly defined
- [ ] Agent asks for missing inputs rather than proceeding blind
- [ ] Edge cases and common pitfalls are covered
- [ ] Appropriate disclaimers are included (mandatory for legal agents)
- [ ] You tested it with at least one LLM

## License

By contributing, you agree that your contributions are licensed under the MIT License.

## Questions

Open an issue if you're unsure whether a contribution fits the scope of the project, or if you want feedback on an idea before writing a full agent.
