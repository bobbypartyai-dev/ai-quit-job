# Workflow: Quit with Receipts

**Situation**: You suspect your employer has done something legally actionable — discrimination, harassment, retaliation, wage theft, wrongful treatment — and you want to make an informed decision about how to handle it before you leave or after you go. You may or may not have already decided to leave. The legal question comes first.

**Agents used**: `legal-case-screener` → [specialized screeners] → `before-you-quit` → `severance-negotiator` → `find-an-employment-lawyer` → `resignation-letter` → `the-conversation` → `exit-interview`

---

## When to Use This Workflow

Use this workflow when:
- You believe you have been discriminated against, harassed, or retaliated against
- You have experienced or witnessed wage theft or misclassification
- You have an open HR complaint that has not been resolved
- You are being pushed out and believe it is connected to illegal conduct
- You have documentation of something that felt wrong and you're not sure what to do with it

Do not use this workflow if:
- Your departure is clean and voluntary — see `workflows/quit-with-grace.md`
- You want leverage but have no specific legal concern — see `workflows/quit-with-leverage.md`
- You were just terminated — see `workflows/they-fired-me.md` (though that workflow loops back to this one)

---

## A Critical Principle: The Order of Operations Matters

In a legal situation, the sequence of what you do matters as much as what you do. Some actions preserve your rights; others inadvertently waive them. Before you give notice, negotiate anything, or sign anything, you need to understand where you stand legally.

**Do not sign anything an employer puts in front of you until you have completed this workflow and spoken with an employment attorney.**

---

## Step 1: Run the Legal Case Screener (Master Triage)

**Agent**: `agents/legal-case-screener.md`

**What this step does**: Systematically evaluates your situation against each potential employment law claim category. Generates a heat map of potential claims with confidence ratings.

**Complete the full diagnostic modules**:
- Module 1: Discrimination (protected class + adverse action + discriminatory intent)
- Module 2: Retaliation (protected activity + adverse action + causal connection)
- Module 3: Wage and hour (classification, off-the-clock, overtime)
- Module 4: Harassment / hostile work environment (severity, pervasiveness, basis)
- Module 5: Wrongful termination / constructive discharge

**Output from this step**:
- Claims heat map (which claims, what confidence level)
- Routing to the relevant specialized screeners
- EEOC deadline calculation (start the clock)

**Key outputs to capture**:
- The date your EEOC clock started (the date of the most recent adverse act)
- The claims that have the strongest factual basis
- The documentation gaps you need to address

---

## Step 2: Run the Specialized Screeners

**Agents**: Use the relevant agent(s) based on Step 1 routing

| If the screener flagged | Run this agent |
|------------------------|----------------|
| Discrimination | `agents/discrimination-screener.md` |
| Retaliation | `agents/retaliation-screener.md` |
| Wage and hour | `agents/wage-theft-screener.md` |
| Hostile work environment | `agents/hostile-work-environment-screener.md` |
| Wrongful termination / constructive discharge | `agents/wrongful-termination-screener.md` |

Run each screener that was flagged. Don't stop at the first one — claims often overlap (discrimination + retaliation is common; wage theft + misclassification often co-occur).

**Output from this step**: A detailed assessment of each potential claim, including:
- Elements present and missing
- Estimated strength (strong / moderate / weak)
- Documentation recommendations
- Filing deadlines for each claim type

---

## Step 3: Documentation — Before Anything Else Moves

**Before you give notice, before you negotiate, before you resign**:

### Preserve What Exists

- [ ] Forward to personal email: any emails documenting discriminatory comments, retaliatory actions, wage irregularities, HR complaint communications
- [ ] Screenshot (on personal device): any Slack, Teams, or chat messages relevant to your claims
- [ ] Save copies (personal device only): any HR records you have access to, including performance reviews, written warnings, accommodation requests, complaint responses
- [ ] Download your pay stubs: at least 2–3 years back if you have a wage claim

**Important**: Review your employment agreement and company policies about what you can copy. Do not take trade secrets or confidential business information. Focus on communications about your own employment, your own compensation, and the conduct directed at you.

### Start or Formalize Your Documentation Journal

If you haven't already:
- Begin writing contemporaneous entries documenting every relevant incident (see `agents/before-you-quit.md` Section 1.3)
- Go back and reconstruct what you can remember with as much specificity as possible, clearly noting which entries are reconstructed vs. written at the time
- Courts know people reconstruct; reconstructed notes are still useful, especially if corroborated

### Request Your Personnel File

In states where you have the right (see `agents/before-you-quit.md` for state-by-state rules), request your complete personnel file now — before you give notice. This is especially important in legal situations because:
- It preserves the record at a point in time
- It may reveal disciplinary documentation you didn't know existed
- It can surface discrepancies between what you were told and what was documented

---

## Step 4: Understand Your Strategic Options

Before deciding on a path, understand the full option set:

| Option | Description | Best For |
|--------|-------------|---------|
| **Internal report / HR complaint** | File or escalate a formal complaint through HR channels | Preserves the record; required in some claim types to preserve rights; may resolve the situation without legal process |
| **EEOC charge** | File a charge with the EEOC (or state equivalent) | Required before filing a federal discrimination/retaliation lawsuit; can result in mediation or investigation; does not require an attorney |
| **Negotiate enhanced severance** | Use the potential claim as leverage to negotiate a better exit package | Where you want a clean exit and the claim is real but you'd rather resolve it than litigate |
| **Litigation** | File a lawsuit in state or federal court | For strong claims, significant damages, and where you're willing to invest the time |
| **Walk away** | Leave without pursuing the claim | Where the claim is weak, the cost of pursuing is too high, or you have other priorities |

**These options are not mutually exclusive**: Filing an EEOC charge is not the same as filing a lawsuit. Negotiating enhanced severance does not preclude an EEOC charge (you can negotiate while a charge is pending, or settle before a charge is filed). Consult an attorney on the best sequencing for your specific situation.

---

## Step 5: Consult an Employment Attorney Before Taking Action

**Agent**: `agents/find-an-employment-lawyer.md`

**This is not optional if you have a real claim.** An employment attorney should advise you on:

- Whether your claim is viable
- What your filing deadlines are and whether you're at risk of missing them
- The best sequencing of steps (file EEOC before or after negotiating? resign before or after filing?)
- What to say and not say in the resignation conversation and exit interview
- Whether any actions you've taken have affected your rights

**Many attorneys offer free consultations**. The NELA directory is the best starting point: [nela.org](https://www.nela.org).

**What to bring** (from `agents/find-an-employment-lawyer.md`):
- Your documentation journal
- Relevant emails and communications
- Your employment agreement and offer letter
- Your personnel file if you obtained it
- A clear timeline of events
- Any severance or settlement offer you've received

**Output from this step**: An attorney's assessment of your claim strength, filing deadlines, and recommended sequencing.

---

## Step 6: Severance Strategy with Legal Leverage

**Agent**: `agents/severance-negotiator.md`

If you are negotiating severance (whether you're being terminated or negotiating a departure), legal claim leverage changes the math significantly.

**With a viable claim, you are not negotiating for goodwill — you are negotiating a settlement.**

**What changes when a claim exists**:
- The employer is not just paying for a transition — they are buying a release of claims
- The value of that release is tied to the damages you could recover in a successful case
- Typical severance is 1–2 weeks per year. Settlement with a viable discrimination or retaliation claim can be multiples of that.

**The "mention but don't threaten" approach**:
> "Before I sign anything, I want to make sure I've had a chance to review the release with an attorney. I want to understand what I'm releasing."

That statement alone signals awareness without making threats. It is professional, reasonable, and appropriate.

**Your attorney should advise on whether and how to mention your claim in negotiations.**

---

## Step 7: The Resignation (Or Termination) Handling

**Agents**: `agents/resignation-letter.md` (if resigning), `agents/the-conversation.md`, `agents/exit-interview.md`

**Critical guidance for legal situations**:

If you have an open claim, active EEOC charge, or pending legal matter, your resignation letter and the exit interview are legally sensitive. Specific language can:
- Affect constructive discharge arguments
- Affect unemployment insurance eligibility
- Be used in litigation

**Do not draft your resignation letter or attend your exit interview without attorney guidance if you have a live legal situation.**

General principles:
- Resignation letter: Tone 3 (Leverage) from `agents/resignation-letter.md`. Document the conditions without making legal claims in the letter itself.
- Exit interview: Type 4 (Legal Situation) from `agents/exit-interview.md`. Keep it minimal. "I'm consulting with an attorney regarding some aspects of my departure" is a complete answer.

---

## Step 8: After You're Out

Once separated:

- [ ] File your EEOC charge by your deadline (if pursuing federal discrimination/retaliation claims)
- [ ] Contact the Department of Labor if you have wage claims
- [ ] Contact your state employment agency for state-specific claims
- [ ] Keep copies of all documentation in a secure personal location
- [ ] Do not post about your situation on social media (it will be discoverable)
- [ ] Continue working with your employment attorney on the case timeline

---

## Workflow Summary

| Step | Agent | Key Output |
|------|-------|-----------|
| 1. Master triage | legal-case-screener | Claims heat map; EEOC clock started |
| 2. Specialized screeners | [relevant agents] | Claim strength assessments; filing deadlines |
| 3. Documentation | before-you-quit | Personnel file requested; evidence preserved; journal started |
| 4. Strategic options | — | Option assessment complete |
| 5. Attorney consultation | find-an-employment-lawyer | Attorney assessment; sequencing advice |
| 6. Severance strategy | severance-negotiator | Negotiation position; release reviewed |
| 7. Resignation / exit | resignation-letter, the-conversation, exit-interview | Departure handled per attorney guidance |
| 8. Post-departure | — | EEOC charge filed; state claims filed; documentation secured |

---

## The Key Principle

You are not obligated to choose between leaving and fighting. Many people successfully negotiate enhanced severance while preserving their right to pursue legal claims, or file an EEOC charge and reach a settlement without ever going to court. An experienced employment attorney will help you understand your options.

The worst outcome is leaving without knowing what you had — and only finding out three years later when it's too late to act.

---

*This workflow is an educational guide. If you believe you have a legal claim, consult a licensed employment attorney before taking any of the steps described here. The sequence of actions in legal situations has significant consequences for your rights and your case. Filing deadlines are strict and do not pause. See DISCLAIMER.md.*
