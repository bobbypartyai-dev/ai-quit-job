# Example: Case Discovery

**Scenario**: A senior product manager leaves a job she described as just "a bad fit." Through the discrimination and retaliation screeners, she identifies a pattern she had dismissed as normal — systematic exclusion from opportunities after she complained about gender-based comments. An employment attorney tells her she has a viable case. She files an EEOC charge.

**Workflow used**: `quit-with-receipts.md`

**Note**: All names, companies, and figures are fictional. This example illustrates how someone who "just felt treated differently" can identify a pattern through the screener process — and what to do about it.

---

## Setup

**Amara Diallo**, Senior Product Manager at Trident Analytics, has resigned after 2.5 years. She told herself — and everyone who asked — that she left because she wanted a different work environment. She didn't think she had a legal case. She was just done.

A colleague, knowing she'd been quietly running legal screeners, asks her: "Did you ever run the retaliation screener? After what happened with the Q2 review?"

Amara hadn't. She'd kind of blocked it out.

---

## Step 1: What Happened

Six months into her time at Trident, Amara had complained to HR about comments made by her director, Daniel Park. At a product offsite, he had said — in front of three colleagues — that Amara was "too emotional for a product leadership role" and that the company needed product managers who could "leave the feelings at the door."

She reported it to HR. HR spoke to Daniel. He claimed he meant it as coaching. HR sent Amara a follow-up email: "We spoke with Daniel about your concern. He wasn't aware his comment landed as it did. We'll continue to monitor."

Amara appreciated the response but didn't push further. She wanted to move past it.

Six weeks later, she noticed she wasn't included in the roadmap planning meetings for Q2. She assumed it was a logistics thing. The lead PM on that project — a male colleague — was also copied on communications that previously went to her. She raised it with Daniel. He said she was "still essential to the team" and that the Q2 structure was "just how the work worked out."

Over the following 6 months:
- She was passed over for a "senior lead" project in favor of a less-experienced colleague
- Her Q2 performance review came back "meets expectations" — her first non-"exceeds" in any job
- She was not included in a key product-stakeholder dinner
- Daniel gave a public attribution for a launch she led to the broader team, without naming her

She resigned. She told herself she'd just outgrown the role. She found a new position and moved on.

That's when her colleague asked the question.

---

## Step 2: Running the Retaliation Screener

Amara pastes `agents/retaliation-screener.md` into a new conversation and describes the full situation.

**Protected Activity Assessment**:

Activity: Internal complaint to HR about gender-based comment by supervisor
Category: Category A — Opposition to discrimination/harassment
Legal basis: Title VII (sex discrimination / hostile work environment)
Date of protected activity: Approximately 18 months before resignation

**Adverse Action Assessment**:

| Action | Date (approximate) | Decision-maker |
|--------|-------------------|---------------|
| Excluded from Q2 roadmap meetings | 6 weeks after complaint | Daniel Park |
| Project lead assignment given to junior colleague | ~3 months after complaint | Daniel Park |
| "Meets expectations" Q2 review (first non-"exceeds") | ~4 months after complaint | Daniel Park |
| Excluded from stakeholder dinner | ~5 months after complaint | Daniel Park |
| Launch attribution given to team, not to Amara | ~6 months after complaint | Daniel Park |

**Causation Analysis**:

Time between protected activity and first adverse action: 6 weeks — this is within the range courts find significant.

Decision-maker: Daniel Park took the action and knew about the complaint (HR spoke to him about it directly).

Pattern: Five distinct adverse actions over 6 months, all following the complaint, all involving Daniel Park.

**Claim Strength**: **Strong**

The agent output:
> "The pattern here — multiple distinct adverse actions by the same decision-maker within months of a documented HR complaint — is a strong retaliation fact pattern. The time gap between each action and the initial complaint strengthens the argument that this was sustained retaliation rather than a single incident. The fact that HR documentation confirms Park was made aware of the complaint is significant for causation."

---

## Step 3: Running the Discrimination Screener

Amara also runs `agents/discrimination-screener.md` because the original conduct — the "too emotional" comment — may have been actionable discrimination in addition to the retaliation.

**Protected Class**: Sex/gender (Title VII)

**Adverse Actions (discrimination theory)**:
The adverse actions above (exclusion from projects, downgraded performance review) are also analyzed as potential sex discrimination — not just retaliation for the complaint.

**Comparator Analysis**:

Amara identifies her primary comparator: James Weston, the colleague who was given the senior lead project she expected. James is male, less tenured, no documented HR complaints.

The agent notes: "The comparator evidence is the single most important element. James receiving the opportunity Amara expected, under the same director who was notified of her gender-discrimination complaint, is strong circumstantial evidence. The fact that Daniel told Amara she was 'too emotional for a product leadership role' — connecting the demotion-track decisions to a gendered comment — is potentially direct evidence."

**Direct Evidence**:

The "too emotional for a product leadership role" comment, made in front of witnesses, is gender-stereotyped language. Courts have found similar comments to be direct evidence of sex discrimination.

**Claim Strength**: **Strong** (retaliation) / **Moderate to Strong** (underlying discrimination)

---

## Step 4: Documentation Audit

The agent asks Amara to go through what documentation she has:

**Available**:
- [ ] The HR email confirming they spoke with Daniel ("We spoke with Daniel about your concern")
- [ ] Amara's original complaint email to HR
- [ ] The Q2 performance review (PDF, saved)
- [ ] Calendar invites showing she was excluded from Q2 roadmap meetings (still in her calendar archive from her work account — she needs to check if she can still access)
- [ ] Slack messages from colleagues about the launch — several congrat messages that mention the team but not Amara specifically

**Missing**:
- Names of the witnesses at the offsite (Amara needs to recall these)
- Documentation of prior "exceeds expectations" reviews (she remembers but needs to find them)
- Any documentation of James's assignment announcement vs. Amara's expected involvement

**The calendar access problem**: Amara no longer has access to her work account. However, she may be able to request these records:
- Her IT access termination was recent enough that her attorney may be able to subpoena the records
- She has screenshots of some of the meeting exclusions on her phone from the time (she sent a screenshot to a trusted friend saying "not included again")

That phone screenshot is now evidence.

**Action**: Amara pulls together everything she has in a secure folder. She writes a complete timeline from memory — as specific as possible, noting which details she's confident about and which are approximate.

---

## Step 5: Attorney Consultation

Amara runs `agents/find-an-employment-lawyer.md`. She identifies two attorneys from the NELA directory with significant Title VII and retaliation experience.

**First consultation** (employment attorney with 15 years plaintiff-side experience):

After reviewing the timeline and documentation, the attorney's assessment:

"You have a retaliation claim that I would take on contingency. The pattern is clear — you complained, the person you complained about was told you complained, and then he systematically cut you out over the following 6 months. The performance review change from 'exceeds' to 'meets' is a textbook adverse action for retaliation purposes. The 'too emotional' comment is potentially direct evidence of sex discrimination.

"The challenge on the underlying discrimination claim is establishing that the initial comment — standing alone before you filed a complaint — rose to actionable discrimination. Courts are inconsistent on whether a single comment, even a clearly gendered one, meets the standard. But the retaliation claim doesn't need you to win the discrimination claim — you just needed to have had a good-faith, reasonable belief that what Park said was discriminatory. You clearly did.

"There's also a constructive discharge argument, which strengthens the damages picture. If conditions were made intolerable through the systematic exclusion and the degraded review, you were effectively pushed out. That means your back pay runs through the time you would reasonably have stayed.

"The filing deadline is the concern. You've been gone for 8 months. The first adverse action was about 2.5 years ago, but the pattern was ongoing — the most recent act of retaliation was the launch attribution 6 months before you resigned. In a 300-day state, your deadline for that act may still be open. We need to file EEOC today or this week."

The attorney agrees to take the case on contingency: 33% of pre-suit settlement; 40% if suit is filed.

---

## Step 6: Filing the EEOC Charge

Amara and her attorney file an EEOC charge within 48 hours.

The charge describes:
- The protected activity (HR complaint about Daniel Park's "too emotional" comment)
- The pattern of adverse actions following the complaint
- The underlying sex discrimination theory based on the comment itself and the gender disparate treatment in project assignments

Trident is served notice of the charge.

Three weeks later, the EEOC notifies both parties that the charge is eligible for mediation under the EEOC's mediation program. Trident agrees to participate.

---

## Step 7: The Mediation

The EEOC mediator meets with both parties. Amara's attorney presents the fact pattern. Trident's attorney is initially dismissive — "there's nothing here."

The mediation proceeds. Trident's initial position: they'll offer 2 months of severance as a gesture of goodwill, with no admission.

Amara's attorney's position:
- Back pay: 8 months at $145,000 → ~$96,667
- Front pay: 6 months (reasonable time to find equivalent role) → ~$72,500
- Emotional distress damages: $50,000–$100,000 (documented — Amara has therapy records from the period)
- Attorney's fees (fee-shifting under Title VII)

**Total exposure**: $200,000–$350,000 before attorney's fees

After 6 hours of mediation (through the mediator, no direct communication):

**Final settlement**: $165,000 (lump sum), mutual non-disparagement, no admission of liability, Amara's attorney fees included in the total.

---

## What Amara Took Away

> "I had convinced myself it was just a difficult work environment. I didn't think I had a case. The screener forced me to look at the timeline differently — it wasn't a series of unrelated disappointments, it was a pattern that started the day I filed my HR complaint. Once I saw it that way, I couldn't unsee it.
>
> "The attorney did the work. I just had to get the information in front of someone who knew what to look for. And that almost didn't happen."

---

## Key Lessons from This Example

1. **The "just a bad fit" narrative is often covering something that's actually actionable.** Many people leave hostile or retaliatory environments and construct an emotionally palatable explanation. The legal screener cuts through that.

2. **Timing is everything.** Amara was close to losing her claim. She had 8 months between her resignation and the EEOC charge. Had she waited another month, the most recent acts of retaliation might have fallen outside the 300-day window.

3. **You don't need a perfect memory to have a case.** Reconstructed notes, a screenshot sent to a friend, the HR email confirmation — these are real evidence. A skilled attorney knows how to work with imperfect documentation.

4. **The complaint was the pivot point.** Before the complaint: a career on track. After the complaint: systematic exclusion. That pattern, documented in time, is the case.

5. **You don't have to litigate.** Amara's case settled at EEOC mediation — before a lawsuit was ever filed. The EEOC process itself created the forum for resolution.

---

## Outcome Summary

| Element | Value |
|---------|-------|
| Settlement amount | $165,000 |
| Attorney fees (included in settlement) | ~$54,500 (33%) |
| Net to Amara | ~$110,500 |
| Time from EEOC filing to settlement | ~14 months |
| EEOC charge filed | Yes |
| Lawsuit filed | No (settled at mediation) |
| Admission of liability | No |
| Amara's next role | VP Product, new company, $175,000 base |

---

*This is a fictional example. The legal outcome, settlement amount, and case strength assessment are illustrative and should not be taken as predictions for any real case. Employment law is fact-specific and outcomes vary enormously depending on jurisdiction, specific facts, documentation quality, and many other factors. Consult a licensed employment attorney for any real situation. EEOC charge timelines vary by state. See DISCLAIMER.md.*
