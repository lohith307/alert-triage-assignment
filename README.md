# Alert Triage Workflow

**Video walkthrough:** https://www.loom.com/share/cfbf2133a20640ddbc0eba3d01ddeda3

**Figma wireframes:** https://www.figma.com/design/d1kCbZjY1Nmk5OIdpMUbgg/Alert-Triage-Workflow?node-id=0-1&t=31XTRQg5jrEu2lXH-1

## 1. Problem and user

**Problem:** security engineers get many alerts but little information about each one. Checking and fixing them takes too long, so real risks stay open.

**User (assumed):** Priya, a cloud security engineer. She wants to fix real risks quickly without breaking anything.

| Her pain | Our answer |
| --- | --- |
| "Which alert first?" | Rank alerts by risk |
| "What is really happening?" | Show all details on one screen |
| "Will my fix break something?" | Show the impact before fixing |

**Goal:** take Priya from alert to safe, verified fix in one place. For the business, this means less exposure and more customer trust.

## 2. Workflow and wireframes

**Find** the riskiest alert → **Understand** it → **Fix** or assign it → **Check** it worked

Example: a storage folder holding customer data becomes public.

### Screen 1: Alert queue
![Alert queue](1-alert-queue.svg)

### Screen 2: Investigation
![Investigation](2-investigation.svg)

### Screen 3: Resolve and verify
![Resolve and verify](3-resolve-and-verify.svg)

## 3. Features, prioritization and success

| Option | Decision |
| --- | --- |
| Better filters only | Not enough: investigation stays slow |
| Guided workflow | **Chosen:** covers alert to fix |
| Fully automatic fixing | Later: a wrong fix could cause an outage |

| Priority | Features | Why |
| --- | --- | --- |
| Must | Risk-ranked queue, investigation screen, guided fix with rescan | Completes the whole job |
| Should | Assign to owner, dismiss with a reason and expiry date | Fewer handoffs and repeat alerts |
| Later | Automatic fixes for low-risk cases | Needs user trust first |

**My idea, "What could break?":** before fixing, show which services recently used the resource. If we lack that data, say the impact is unknown.

**How we measure success** (proposed 90-day targets)

- **Main:** typical (median) time to fix critical alerts drops 40%
- Typical time to decide what to do: under 15 minutes
- Alerts closed without leaving the product: above 60%
- **Safety checks:** under 2% of fixes undone, under 5% of alerts reopened

## Bonus: questions for developers

- What data can we collect, and how current is it?
- How should we calculate the risk score?
- What access is needed to apply or undo a fix?
- How do we find the owner and connected services?
