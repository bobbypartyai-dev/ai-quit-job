# Workflow: They Fired Me

**Situation**: You were just terminated. This may have been expected or it may have been a complete surprise. Either way, you are now dealing with immediate practical decisions and may have legal rights you need to understand before they expire.

**Agents used**: `legal-case-screener` → [specialized screeners] → `severance-negotiator` → `find-an-employment-lawyer` → `benefits-rollover` → `references-strategy`

---

## When to Use This Workflow

Use this workflow when:
- You were involuntarily terminated (fired, laid off, or part of a reduction in force)
- You were given a severance agreement and asked to sign it
- You suspect the termination may have been discriminatory, retaliatory, or otherwise unlawful
- You are trying to understand your rights and options in the immediate aftermath

This workflow applies whether the termination was for cause, without cause, or as part of a broader layoff. The steps adjust based on what you learn.

---

## The First 48 Hours: What to Do Immediately

Before anything else — before you sign anything, before you respond to anything, before you make any decisions:

### Do Not Sign Anything Today

If your employer has given you a severance agreement, you typically have:
- **21 days** to consider it (for ADEA/age discrimination waiver — applies to all employees 40+)
- **45 days** if it's part of a group reduction in force affecting multiple employees 40+
- Even if you're under 40, most agreements give you at least a few days

**Do not sign on the day of termination.** You are in shock, you're not thinking clearly, and the employer knows this. They are counting on you to sign before you understand what you're giving up.

The only thing you should say about the severance agreement on the day of termination: "I'll need time to review this."

### Get the Paperwork

Before you leave, ask for or confirm:
- [ ] Written termination notice or letter (what reason did they give in writing?)
- [ ] Severance agreement (if offered)
- [ ] COBRA election information (will be mailed; confirm your address is current)
- [ ] Information on your 401(k) and equity treatment at termination
- [ ] Your last paycheck date and method of delivery

### Note What Was Said

As soon as you're away from the building, write down everything you can remember from the termination meeting:
- Who was in the room
- Exactly what was said — as close to verbatim as possible
- The stated reason for termination
- Any documents shown to you or asked to sign
- Any statements made about severance, benefits, or other matters

This contemporaneous account is evidence. Write it now, while it's fresh.

### Do Not Say Anything That Waives Your Rights

In the shock of termination, people sometimes say things like "I understand" or "That's fair" or "I don't have any complaints about how I was treated." These statements, made to HR or a manager, can be used against you if you later pursue a claim.

You are not required to agree with anything. "I need some time to process this and review the documents" is the safest and most complete response.

---

## Step 1: Run the Legal Case Screener

**Agent**: `agents/legal-case-screener.md`

**Why this is urgent**: The clock on your legal rights started the moment you were terminated. EEOC charges for discrimination and retaliation must be filed within 180–300 days of the termination. You have no time to waste.

Complete the full diagnostic:
- Was there any protected class characteristic that may have influenced the decision?
- Did any protected activity (complaint, leave request, report) precede the termination?
- Was this a mass layoff that may trigger WARN Act obligations?
- Are there any wage and hour issues (unpaid hours, misclassification) that exist independent of the termination?
- Was the stated reason for termination the real reason?

**Output**: Claims heat map with confidence levels and filing deadlines.

**Hand off to Step 2**: Routing to relevant specialized screeners.

---

## Step 2: Run the Specialized Screeners

**Agents**: Based on Step 1 routing

Run the screeners for each flagged claim:

- `agents/discrimination-screener.md`: If protected class may have been a factor
- `agents/retaliation-screener.md`: If you engaged in protected activity before termination
- `agents/wrongful-termination-screener.md`: For all terminations — public policy exception, contract breach, constructive discharge
- `agents/wage-theft-screener.md`: If there are any outstanding wage issues independent of termination
- `agents/hostile-work-environment-screener.md`: If termination followed a pattern of harassment

**Output**: Claim assessments with strength ratings and documentation guidance.

---

## Step 3: The WARN Act Check

**Agent**: `agents/severance-negotiator.md` (WARN Act section)

If your termination was part of a layoff:
- Did your employer have 100+ employees? (Federal WARN Act threshold)
- Were 50 or more employees terminated within a 30-day period at your facility?
- Did you receive 60 days advance written notice? (If not, WARN Act may apply)

State WARN Acts: California (75+ employees, 60 days), New York (50+ employees, 90 days), New Jersey (100+ employees, 60 days). These have lower thresholds than federal.

If WARN Act was violated, you may be owed up to 60 days of back pay and benefits (up to 90 days in New York).

**Note**: WARN Act violations are separate from discrimination claims and can exist in a clean, non-discriminatory layoff.

---

## Step 4: Review and Negotiate the Severance Agreement

**Agent**: `agents/severance-negotiator.md`

**This is the highest-leverage moment.** Once you sign a severance agreement, you have released your claims. Everything you identified in Steps 1–3 is what you are being asked to release in exchange for the severance offered.

### Before Signing

Assess the offer against market:
- Is the cash component in line with market for your tenure and level?
- Is COBRA addressed (employer-paid months)?
- Is equity treatment addressed?
- Is the non-disparagement agreement mutual?
- Is a reference letter included?

### What to Negotiate

Based on your specific situation:
- If you have a viable legal claim (Steps 1–3): The release of that claim has real dollar value. The severance should reflect it.
- If the WARN Act was violated: That liability is a negotiating chip.
- If the severance is below market: Argue from tenure-based norms.
- If there is no cash severance: Argue from WARN Act, claim potential, or tenure.

### Critical Agreement Provisions to Scrutinize

- **Release of claims**: Is it overly broad? Does it purport to release EEOC filing rights? (It cannot — you always retain the right to file with the EEOC.) Does it release ADEA claims without the required 21-day consideration period and 7-day revocation right?
- **Non-disparagement**: Is it mutual? Does it carve out truthful statements to government agencies?
- **Cooperation clause**: What are you agreeing to cooperate with? For how long? At whose expense?
- **Non-compete / non-solicitation**: Are there new or extended restrictions beyond your original employment agreement?

**Do not sign any severance agreement without reviewing it with a licensed employment attorney** if: (a) you have identified a potential claim, (b) the amounts are significant, (c) the non-compete provisions are broad, or (d) you have any uncertainty about what you are releasing.

---

## Step 5: Consult an Employment Attorney

**Agent**: `agents/find-an-employment-lawyer.md`

If your screener results show any potential claims, or if the severance offered is significant, an attorney consultation is essential — and you typically have 21 days before you need to sign. Use that time.

What an attorney will tell you:
- Whether your claim is viable
- Whether the severance offered is adequate given your potential claims
- What you would realistically recover if you pursued litigation vs. settled
- What the EEOC charge process looks like and whether to file
- Whether to accept the severance or try to negotiate

**Remember**: Many attorneys offer free consultations for employment claims. Strong claims are often taken on contingency (no fee unless you recover).

---

## Step 6: Immediate Benefits Actions

**Agent**: `agents/benefits-rollover.md`

While you're evaluating legal options, handle the time-sensitive benefits decisions:

### Health Insurance (Most Urgent)

Your coverage likely ended on your last day (or end of month). You have 60 days to elect COBRA retroactively if needed.

- [ ] Confirm exact date your coverage ended
- [ ] If going to a new job soon: plan the gap (COBRA as backstop)
- [ ] If in job search: compare COBRA vs. ACA marketplace (ACA Special Enrollment Period opens immediately)
- [ ] If income will drop significantly: check Medicaid eligibility

### Unemployment Insurance

File for unemployment immediately. Unemployment is available to employees who are involuntarily terminated without misconduct. "Laid off" and "fired without cause" typically qualify. "Fired for cause" may be contested.

**File now, even if you're not sure you'll qualify.** The determination process takes time and benefits are not paid retroactively to before the application date.

**State unemployment websites**: Find yours by searching "[your state] unemployment insurance apply."

**Note**: If your employer contests your unemployment claim (sometimes happens when they allege "cause"), you have the right to appeal. Document the facts of your termination clearly in your application.

### 401(k) and Equity

- [ ] Check your equity treatment at termination (unvested RSUs forfeit; options have exercise window — typically 90 days)
- [ ] If options are in-the-money, evaluate whether to exercise within the window
- [ ] Note your 401(k) vested balance and rollover options (no immediate rush — you have time)
- [ ] Check for any outstanding 401(k) loan (may become due)

---

## Step 7: References Strategy for Terminated Employees

**Agent**: `agents/references-strategy.md`

Being terminated complicates your reference picture, but does not ruin it.

**What your former employer can say**: In most states, employers can share factual information about your employment. Many employers have "HR only" policies that limit responses to dates, title, and sometimes compensation. Find out your former employer's policy.

**Your risk areas**:
- If you were fired "for cause," the stated cause may be communicated to future employers
- If the stated cause is false, that may be defamatory — consult an attorney if it's affecting your search
- Former colleagues and managers may be contacted — manage these relationships

**What to do**:
- Identify references outside your terminated company (clients, vendors, former employers, professional contacts)
- Consider proactively informing your network that you've moved on: "I was part of a reduction at [Company] and I'm exploring what's next"
- "Reduction" and "restructuring" are accurate characterizations of most involuntary terminations and carry no stigma in a job search

---

## Step 8: LinkedIn and Professional Communications

**Agent**: `agents/linkedin-announcement.md`

**For a termination**: Use Register 3 (Vague-but-Professional).

- Update your LinkedIn profile to show separation (without stating "fired" or "laid off")
- "Open to Work" — use recruiter-only visibility if still mid-process
- When asked in interviews: "The company underwent a restructuring/reduction, and my role was eliminated" (if true). Do not volunteer more detail than asked.

**Do not post about your termination on social media** while you are in any legal process or negotiation. Everything is discoverable.

---

## Workflow Summary

| Step | Timeline | Agent | Key Output |
|------|---------|-------|-----------|
| 1. Legal screener | Day 1–3 | legal-case-screener | Claims heat map; EEOC clock noted |
| 2. Specialized screeners | Day 1–7 | [relevant agents] | Claim assessments; documentation gaps |
| 3. WARN Act check | Day 1–3 | severance-negotiator | WARN Act liability (if applicable) |
| 4. Severance review | Day 1–21 | severance-negotiator | Counter-offer or decision to accept |
| 5. Attorney consultation | Day 3–14 | find-an-employment-lawyer | Professional assessment and strategy |
| 6. Benefits | Day 1–60 | benefits-rollover | No coverage gaps; unemployment filed |
| 7. References | Week 1–2 | references-strategy | Reference roster confirmed |
| 8. LinkedIn | When ready | linkedin-announcement | Professional presence updated |

---

## The Most Important Message

The day you are terminated is the worst day to make decisions. Take the time you are given. Do not sign the severance agreement under pressure. Talk to an attorney. File for unemployment. Handle the benefits clock. Then make considered decisions about what to pursue.

Most people who leave $20,000–$80,000 on the table do so because they signed the severance agreement on the day they were let go.

---

*This workflow is an educational guide. If you believe your termination was illegal — or if you are being asked to sign a severance agreement — consult a licensed employment attorney before taking action. EEOC filing deadlines are strict. Do not delay. See DISCLAIMER.md.*
