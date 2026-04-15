# Example: Leverage Severance

**Scenario**: Mid-level marketing director at a tech company hears layoff rumors. 4 years of tenure. She runs the legal screener and discovers an FLSA wage claim she didn't know she had. She uses it as leverage in a severance negotiation and walks away with 4.5 months of pay plus COBRA — substantially more than the initial offer.

**Workflow used**: `quit-with-leverage.md`

**Note**: All names, companies, and figures are fictional. This example illustrates how a legal screener output can change the math in a severance negotiation.

---

## Setup

**Rachel Okonkwo**, Director of Product Marketing at Catalyst Technologies, has been hearing rumors about layoffs for six weeks. The company missed its Q3 revenue target and there have been headcount discussions she's been looped into tangentially. She's a director, 4 years in, $145,000 base.

She doesn't want to wait to be laid off. She wants to understand her position — what she's owed, what she could negotiate — before the company makes the move.

She pastes `agents/legal-case-screener.md` into Claude and describes her situation.

---

## Step 1: Legal Screener — An Unexpected Finding

The screener runs through the standard modules. Most come back clean. Then:

**Module 3: Wage and Hour**

> Q: Were you classified as "exempt" from overtime?
> Rachel: Yes, I'm on salary.
>
> Q: Did you regularly work more than 40 hours per week without additional compensation?
> Rachel: ...yes. Pretty regularly. I'd say 50+ hours most weeks. And I respond to Slack constantly — my job basically doesn't stop at 5pm.
>
> Q: What is your actual primary duty — what do you spend most of your time doing?
> Rachel: Mostly executing campaigns. Writing copy, coordinating with agencies, managing timelines. Some strategy work. I manage two people but I spend maybe 20% of my time actually managing. The rest is doing.

The screener flags this. The agent explains:

**The Administrative Exemption Concern**

The administrative exemption (which likely covers Rachel's classification) requires that her primary duty involve "the exercise of discretion and independent judgment with respect to matters of significance." An employee who primarily executes tasks — even sophisticated ones — rather than exercises discretion over significant matters may not meet the duties test.

The executive exemption is also uncertain: Rachel manages two people, but the exemption typically requires that management of a recognized department or subdivision be the "primary duty." At 20% of her time, it arguably isn't.

Rachel is potentially a misclassified exempt employee.

---

## Step 2: Wage Claim Calculation

Rachel pastes `agents/wage-theft-screener.md` into a fresh conversation.

**Classification Assessment**:
Current classification: Exempt (administrative)
Classification appears: Potentially incorrect
Primary basis for challenge: Duties test — administrative exemption may not be satisfied; executive exemption (20% management) likely not satisfied

**Hours and calculation**:

```
Average hours over 40/week: ~12 hours
Hourly equivalent: $145,000 ÷ 52 ÷ 40 = $69.71/hour
Overtime rate: $69.71 × 1.5 = $104.57/hour
Weekly overtime owed: 12 × $104.57 = $1,254.82
Annual overtime owed: $1,254.82 × 52 = $65,250.84

FLSA lookback — 2 years (standard): $130,501
FLSA lookback — 3 years (willful violation): $195,752

Liquidated damages (FLSA doubles the recovery for willful violations):
3-year lookback + liquidated damages: ~$391,504
2-year lookback + liquidated damages: ~$261,002
```

The agent notes that the actual recovery depends on establishing the misclassification, which requires a legal proceeding or negotiation. But the potential exposure is significant.

**Rachel's reaction**: She'd had no idea. She'd always just assumed "director" meant exempt. She'd been working 50+ hour weeks for four years because that's just what the role required.

---

## Step 3: Consultation with an Employment Attorney

Rachel runs `agents/find-an-employment-lawyer.md`. She calls two employment attorneys from the NELA directory.

**Attorney's assessment** (paraphrased):

The wage claim has merit. The primary weakness is that the administrative exemption duties test involves judgment calls, and Catalyst will argue Rachel had significant discretion. Her notes showing that most of her work was execution-level are helpful. Her Slack logs showing she was responding at 9pm and 6am are helpful. Her job description (which emphasizes "strategy") works against her somewhat.

Attorney's estimate of the claim's strength: Moderate to strong. Catalyst's exposure on a 2-year lookback with liquidated damages is meaningful — roughly $200,000–$260,000. On contingency, this is a case the attorney would take.

The attorney advises: "You don't have to sue anyone. But mentioning that you're consulting an attorney before signing a release, and that you're reviewing your compensation history as part of that, is a legitimate and legal thing to do. It signals awareness."

---

## Step 4: The Layoff Arrives

Three weeks later, Rachel is called into a meeting with her manager and HR. She's told her role is being eliminated as part of a company restructuring. She's offered a severance package:

**Initial offer**:
- Severance: 4 weeks base pay ($11,154)
- COBRA: Not covered (she pays full premium ~$820/month)
- References: Standard HR-only policy
- Signing deadline: 21 days (ADEA waiver language included because she's over 40)
- 7-day revocation period after signing

Rachel does not sign. She says: "I'll need time to review this."

---

## Step 5: Severance Strategy

Rachel pastes `agents/severance-negotiator.md` with her full situation.

**Market Assessment**:
Tenure: 4 years
Level: Director
Market range for clean exit: 2–4 months base pay
Current offer: 4 weeks — significantly below market

**Legal Claim Flag**: HIGH — viable FLSA misclassification claim
→ Employer's exposure if claim is pursued: $200k–$260k
→ Release of this claim is what the severance buys
→ Current severance does not reflect the value of what she's being asked to release

**Recommended Counter Package**:

| Element | Ask | Rationale |
|---------|-----|-----------|
| Cash severance | 6 months base ($72,500) | 4 years tenure, director level; claim exposure |
| COBRA | 6 months employer-paid (~$4,920) | Standard for director-level at layoff |
| Reference letter | Written, signed by CMO | Protects reference quality |
| Equity treatment | Pro-rata bonus for Q4 | She is 75% through the quarter |
| Non-disparagement | Mutual | Standard ask; rarely contested |

**Walk-away minimum**: 3 months cash + COBRA for the severance period + neutral reference

---

## Step 6: The Negotiation

Rachel sends an email to HR:

> "Thank you for the meeting last week. I wanted to reach out about the severance agreement. Before I can review the release of claims, I need to spend some time reviewing my compensation history with counsel. I expect I'll have feedback on the agreement within the next week."

HR calls her. She repeats the same message verbally: "I'm reviewing with an attorney before I sign any release. I expect to come back to you by [date]."

In her attorney consultation, the attorney sends a letter to Catalyst's general counsel noting that Rachel has retained counsel to review the severance agreement and her compensation history.

**Catalyst's response**: Their HR lead calls Rachel's attorney. They offer:

- 2 months base pay ($24,167)
- No COBRA
- Standard HR reference

Rachel's attorney counters:
- 5 months base pay ($60,417)
- 5 months COBRA ($4,100)
- Written reference from CMO

Catalyst comes back:
- 4.5 months base pay ($54,375)
- 5 months COBRA ($4,100)
- Written reference from Director of HR (not CMO, but named and in writing)
- Neutral characterization of departure in any reference check: "position eliminated due to restructuring"

**Rachel's attorney's recommendation**: Take it. The 4.5 months is strong for her level and tenure absent a claim. With the wage claim exposure, it reflects some credit for the release but not the full value — which is appropriate given the uncertainty in the claim.

---

## The Decision Framework (from `agents/counter-offer.md` applied to the settlement context)

Rachel and her attorney run through the math:

**Option A: Accept the offer**
- Cash: $54,375
- COBRA: $4,100
- Written reference
- Total: ~$58,500
- Risk: None. Certainty. Job search can start immediately.

**Option B: Pursue the wage claim**
- Potential recovery: $200k–$260k + attorney fees
- Probability of winning: Moderate (40–60% per attorney estimate)
- Timeline: 18–36 months
- Emotional cost: Significant
- Expected value: ($260k × 50%) = $130k — minus attorney fees at contingency (~$43k) = ~$87k net
- Risk: Protracted litigation, uncertain outcome, Catalyst may characterize departure as performance-related during the dispute

Rachel's take: "I want to move on. I don't want this hanging over me for two years."

**Decision**: Accept the offer.

---

## Outcome

**Total value received**:

| Element | Value |
|---------|-------|
| Cash severance | $54,375 |
| COBRA (employer-paid) | $4,100 |
| Written reference | Qualitative value |
| **Total** | **$58,475** |

**Initial offer**: $11,154 (4 weeks)

**Value captured through negotiation**: $47,321 above the initial offer

**The wage claim Rachel didn't pursue**: ~$130k expected value, with significant uncertainty and time cost

**Was accepting the right call?** In Rachel's judgment — yes. She wanted certainty and speed. She left money on the table relative to a successful litigation outcome. But she knew that going in. It was an informed decision, not an uninformed one.

**The key difference that made this possible**: Running the legal screener before signing anything. Rachel had no idea she had a wage claim. Without the screener, she would have signed the 4-week offer on the day of termination and been grateful for it.

---

## What Happened Next

Rachel filed for unemployment (approved — position eliminated, no misconduct). She took 6 weeks off before starting her search. Landed a VP Marketing role 3 months later at $175,000.

The FLSA lookback window didn't close until after she found her next job. She chose not to pursue the remaining claim.

---

*This is a fictional example. The wage claim calculations illustrate the FLSA methodology but are based on assumed facts. Actual misclassification determinations depend on specific duties, company structure, and legal interpretation. The decision to settle vs. litigate is highly personal and fact-specific. Consult a licensed employment attorney for any real situation. See DISCLAIMER.md.*
