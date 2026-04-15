# Example: Clean Grace Quit

**Scenario**: Senior software engineer leaves for a better offer. 3.5 years at a mid-size SaaS company. Genuinely good relationship with manager. No HR issues. Equity vesting in 6 weeks. Wants a clean exit and to protect the relationship.

**Workflow used**: `quit-with-grace.md`

**Note**: All names, companies, and figures are fictional. This example illustrates the agent outputs for a common, clean departure scenario.

---

## Setup

**Maya Chen**, Senior Software Engineer, has been at Velora Systems for 3.5 years. She's just received an offer from a Series B fintech startup — $195k base, up from her current $158k, plus a meaningful equity package. She's excited about the new role and wants to leave Velora well.

She pastes `agents/before-you-quit.md` into Claude and describes her situation.

---

## Step 1: Before You Quit Agent Output

**Situation Assessment**: Voluntary departure with strong external offer. No HR issues. 3.5-year tenure. Equity pending.

**High-Priority Actions Before Notice**

| Item | Status | Dollar/Risk Impact | Deadline |
|------|--------|-------------------|---------|
| Equity vest review | Urgent | ~$18,400 | 6 weeks out |
| Personnel file request | Action needed | Moderate | Before notice |
| FSA spend-down | Action needed | $640 balance | Last day |
| References locked | Action needed | High | Before notice |
| 401(k) loan check | Clear | None | N/A |

**Equity calculation**:
```
Next vesting date: March 14 (6 weeks from today)
Shares vesting: 800 RSUs
Current stock price: $23.00
Gross value of waiting: $18,400
Decision: Adjust resignation date to March 15 or later.
```

Maya had been planning to give 2 weeks notice starting next Monday. The agent flags she'd leave $18,400 on the table. She adjusts: she'll give notice on February 28, with a last day of March 14 — the day her RSUs vest. Her new employer is flexible on start date.

**FSA plan**:
- Current balance: $640
- Action: Schedule eye exam and new glasses before last day
- Dental cleaning already scheduled for February — confirm it falls before March 14

**Personnel file**: Maya sends an email to HR: "I'd like to request a copy of my complete personnel file per [state] law. Please let me know the process." HR confirms they'll have it ready within 5 business days.

**References**:
Maya identifies three people to approach before giving notice:
1. David Kim (her direct manager) — strong relationship, will ask today
2. Priya Ramirez (VP Engineering, skip-level) — has praised Maya's work publicly
3. Elena Torres (Head of Design at a partner company — external, often the strongest type of reference)

She asks each before Monday. All three say yes enthusiastically. She requests LinkedIn recommendations from Priya and Elena while she has momentum.

---

## Step 2: Resignation Letter

Maya pastes `agents/resignation-letter.md` into a fresh conversation.

**Situation**: Grace departure, warm relationship, 3.5 years tenure.
**Recommended tone**: Tone 1 (Grace)

**Draft letter**:

---

*February 28*

*David Kim*
*Engineering Manager, Velora Systems*

Dear David,

I am writing to formally notify you of my resignation from Senior Software Engineer, effective March 14.

This has not been an easy decision. The past three and a half years have given me more than I expected when I joined — the data infrastructure work we did in 2022 was genuinely the most challenging engineering I've done, and I'm proud of what the team built. I'm grateful to you for creating an environment where that kind of work was possible.

I'm joining a fintech startup where I'll be leading infrastructure work at an earlier and more critical stage than I've had the chance to do here. The timing felt right.

Over the next two weeks, I'm committed to making the transition as clean as possible. I'll document the authentication service, hand off the vendor relationships I own, and make sure whoever takes over the on-call rotation has everything they need. Please let me know how I can be most useful.

Sincerely,
Maya Chen

---

**Agent note on what to omit**: Maya did not mention where exactly she's going (her new employer is not a direct competitor, but there's no reason to introduce that). She did not list accomplishments (résumé-stuffing reads as performative in a resignation letter). She kept it to one specific acknowledgment that was genuine.

---

## Step 3: The Conversation

Maya schedules a 15-minute meeting with David for Monday morning. She chooses morning because she wants the day to process before sending the letter.

**Preparation from `agents/the-conversation.md`**:

**Opening line**:
> "I want to let you know that I've made the decision to leave Velora. My last day will be March 14."

**If David asks where she's going**:
> "I'm joining a fintech startup — it's not a competitor, so there's no awkward situation there. I'm excited about the scope."

**If David asks why**:
> "Honestly, this wasn't about anything wrong here. The role I'm moving to is earlier stage and the equity story is different. The timing felt right."

**If David makes a counter-offer**:
Maya has decided in advance she won't take a counter-offer, and she prepares the exact response:
> "I really appreciate that. It genuinely means something. I've made this decision, and I want to be honest with you about that rather than string it along. I'm committed to a good transition."

**Walk-out risk**: Low. Velora is not a company that walks engineers out. David is likely to be disappointed but professional.

**What actually happened**:

David is quiet for a moment after Maya delivers the news. Then:

"I'm not surprised you'd get a great offer — I've been waiting for it honestly. I'm really disappointed, and I'd be lying if I said otherwise. Let me check on whether there's anything we can do."

Maya:
> "I appreciate that, and I want to be honest — I've made this decision. I'd rather not put you in the position of going through that process if it's not going to change the outcome. I'm committed to leaving things in great shape."

David respects it. They spend the rest of the conversation talking about the transition plan.

Maya sends the resignation letter that afternoon.

---

## Step 4: Benefits Transition (from `agents/benefits-rollover.md`)

**Health insurance**: Maya's new employer starts coverage on day one of employment (April 3). Her Velora coverage ends March 14 (last day of employment) — plan goes through end of month per Velora's policy, so coverage actually ends March 31. Her new coverage starts April 3. The 3-day gap is technically uncovered but she's healthy and the risk is minimal. She notes COBRA is available as a backstop if needed.

**FSA**: Gets the glasses appointment in. Submits all remaining receipts the week before her last day. Balance: $0.

**401(k)**: Vested 100% (4-year cliff had already passed). Balance: $47,200. She decides to roll over to an IRA — opens an account at Fidelity, requests a direct rollover. No rush; she completes it 3 weeks after her last day.

**Equity**: RSUs vest March 14 — $18,400 gross (subject to income tax withholding at vest). She confirms with HR that the vest will process on her last day.

---

## Step 5: Exit Interview

**Situation**: Type 1 — Leaving well, no drama.

**Maya's preparation**:

**"Why are you leaving?"**
> "This wasn't about anything wrong with Velora. The opportunity I'm moving to has a scope I haven't had the chance to own here — it's the right timing."

**"What could we have done to keep you?"**
> "Honestly, I think the things I could flag are things that are probably on your radar — more structured career pathing for senior ICs would have been meaningful. But the primary driver is that I found something I wanted to build, not that I was trying to leave."

**What she confirms**:
- Last day: March 14 confirmed
- Benefits cutoff: March 31 (end of month per plan)
- COBRA paperwork will mail to her home address
- Final paycheck: March 14 via direct deposit

---

## Step 6: LinkedIn Announcement

Posted March 17 (Monday after her last day, after she'd started the new role):

---

*After 3.5 years at Velora Systems, I've joined Meridian Financial as their founding infrastructure engineer.*

*The infrastructure work I got to lead at Velora — rebuilding the data pipeline from scratch under real production constraints — was the best engineering I've done. I'm grateful for it.*

*At Meridian, I'll be building the infrastructure layer from the ground up at a stage where it actually matters. I'm looking forward to the challenge.*

*If you're thinking about data infrastructure at scale or the startup-to-production gap in fintech, I'd love to connect.*

---

**Result**: 3 former colleagues reach out within a week. Two become ongoing professional connections. David sends a warm LinkedIn message.

---

## Outcome Summary

| Item | Result |
|------|--------|
| RSUs captured | $18,400 gross |
| FSA spent down | $640 |
| 401(k) rolled | $47,200 → IRA |
| Health insurance gap | 3 days (acceptable) |
| References locked | 3 confirmed; 2 LinkedIn recommendations |
| Manager relationship | Preserved; warm reference confirmed |
| LinkedIn | Professional, specific, well-received |
| Total value preserved vs. leaving 6 weeks early | ~$18,400 |

---

*This is a fictional example illustrating how the agents work together. Names, companies, and figures are invented. See DISCLAIMER.md.*
