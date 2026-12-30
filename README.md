# AI Agent Hub · Zoho ERP

**A factory doesn't need an AI that talks. It needs one it can trust with a purchase order.**

How I designed AI agents that work inside manufacturing software, and why the hard part was judgment, not chat.

<img src="https://saravana.dznrfolio.in/github-profile/agent-hub.gif" alt="AI Agent Hub in Zoho ERP" width="100%">

<img src="agent-hub-cover.jpg" alt="Agent Hub in Zoho ERP: Production, Procurement and Quality agents working on the manufacturing dashboard (illustrative data)" width="100%">

**[Read the full case study →](https://saravana.dznrfolio.in/work/enterprise-ai-agent-hub)** · research, flows and design principles (the detailed screens are password-protected; ask me for access)

## What shipped

Four AI agents now work next to the people who run a factory's operations: a **Production Engineer**, **Sales**, **Procurement** and an **Inventory Manager**. Anything high-impact waits for a person to approve it.

## Impact

- **35% less planning effort** across the manufacturing workflows I design.

## The design problem

Making an agent answer questions is easy. Making a factory trust it is not. The decisions that mattered:

- **Think like the professional.** Each agent reasons the way a real production engineer or buyer would, inside industry standards and manufacturing ethics.
- **Know what needs a person.** Low-impact tasks run on their own. High-impact ones wait for approval, so people stay in control of what matters.
- **Respect access.** Agents only see and do what the person using them is allowed to.
- **Fit the industry.** Agents can be tailored to each manufacturing vertical.

## The reusable piece

The approval pattern at the heart of this work is open source: **[agent-approval-card](https://github.com/saravanakumar-ux/agent-approval-card)**, a React card where high-impact actions wait and low-impact ones run after a countdown.

## How I work with AI

I set the design direction, then build with AI in small, checked passes. Every decision I approve is saved as a reusable skill, so each session starts from the agreed direction instead of re-deciding it. That keeps the work fast, consistent and light on tokens, and leaves my time for the judgment calls above.

## Next

Voice for agent actions.

---

<sub>Product design by [Saravanakumar](https://github.com/saravanakumar-ux) and [Deepika](https://github.com/deepika20400-arch) at Zoho. Confidential details are left out.</sub>
