# Domain I: Foundations of AI Governance

**16 to 20 questions**

## What the BoK tests

| Competency | Questions | In plain words |
| --- | --- | --- |
| I.A Understand what AI is and why it needs governance | 4 to 6 | Definitions and types of AI; risks and harms; why AI needs special governance; responsible AI principles |
| I.B Establish and communicate organisational expectations | 5 to 7 | Roles and responsibilities; cross-functional working; training; tailoring governance to size, maturity and risk appetite; developer vs provider vs deployer vs user |
| I.C Establish policies and procedures across the AI lifecycle | 6 to 8 | Oversight and accountability policies from use case intake to incident management; updating privacy, security, data and IP policies; third-party, procurement, HR and acceptable use |

## Read

- BoK v2.1, Domain I
- OECD AI Principles
- Your study guide's chapters on AI fundamentals and responsible AI

## Key ideas to know cold

- **Why traditional IT governance must be extended for AI:** complexity, opacity, autonomy, speed and scale, potential for harm or misuse, data dependency, and outputs that are often probabilistic rather than deterministic.
- **Responsible AI principles:** fairness; safety and reliability; privacy and security; transparency and explainability; accountability; human-centricity.
- **Harms by level:** individuals (discrimination, privacy loss), groups (bias against a protected class), organisations (reputational, legal, financial), society (misinformation, erosion of trust).
- **Roles:** a *developer* builds; a *provider* places on the market under its name; a *deployer* uses under its authority; a *user* interacts with the output. One company can be several at once.
- **Proportionality:** a 50-person start-up and a global bank need different governance. The exam rewards answers that fit the organisation's size, maturity, industry and risk tolerance.

## Claude prompts

```
Explain the difference between a developer, provider, deployer and user of AI.
Give one example from a bank and one from a retailer, and show where one company holds two roles.
```

```
Give me 10 scenario questions on responsible AI principles, AIGP style, four options each.
Ask one at a time. After I answer, tell me the best answer and why each other option is weaker.
```

```
Draft a one-page AI governance RACI for a 500-person SaaS company.
Then tell me what changes for a 50,000-person regulated bank.
```

```
I'm going to explain why AI needs governance beyond normal IT governance.
Mark my explanation against BoK v2.1 I.A and tell me what I missed.
```

## Self-check

**1.** A retailer buys an off-the-shelf chatbot and puts it on its website under the vendor's brand. In EU AI Act terms, the retailer is most likely the:
- A. Provider
- B. Deployer
- C. Distributor
- D. Developer

<details><summary>Answer</summary>B. It uses the system under its own authority but does not place it on the market under its own name. If it rebranded the chatbot as its own product, it could become a provider.</details>

**2.** Which characteristic best explains why traditional software testing is not enough for many AI systems?
- A. They run in the cloud
- B. Their outputs are probabilistic and can change with new data
- C. They are written in Python
- D. They need more storage

<details><summary>Answer</summary>B. Probabilistic outputs and data dependency mean the same input can give different results and behaviour can drift.</details>

**3.** A small start-up asks you to set up AI governance. What is the best first step?
- A. Adopt every control in ISO/IEC 42001 Annex A
- B. Build an AI inventory and agree risk appetite with leadership
- C. Hire a Chief AI Officer
- D. Ban all generative AI

<details><summary>Answer</summary>B. Governance should be proportionate. You cannot govern what you have not inventoried, and controls should follow risk appetite.</details>
