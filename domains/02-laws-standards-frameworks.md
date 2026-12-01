# Domain II: How Laws, Standards and Frameworks Apply to AI

**19 to 23 questions**

## What the BoK tests

| Competency | Questions | In plain words |
| --- | --- | --- |
| II.A Existing data privacy laws | 4 to 6 | Transparency, choice, lawful basis, purpose limitation; minimisation and privacy by design; controller duties (PIAs, processors, transfers, rights, automated decisions, breach); sensitive data such as biometrics |
| II.B Other existing laws | 4 to 6 | IP (training data limits); non-discrimination in employment, credit, housing, insurance; consumer protection (unfair and deceptive practices); product liability |
| II.C AI-specific laws | 6 to 8 | Risk tiers; risk management, data governance, technical documentation, conformity and impact assessments, record keeping; human oversight, transparency, QMS; GPAI duties; enforcement and penalties; role-based duties |
| II.D Industry standards and tools | 3 to 5 | OECD; NIST AI RMF and Playbook; ISO/IEC 22989, 42001, 42005 |

v2.1 names the **EU AI Act**, the **South Korean AI Basic Law**, and **US federal and state AI laws** as examples of AI-specific law.

## Read

- EU AI Act (latest consolidated text on [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)): Articles 3, 5, 6, 9 to 17, 26, 27, 50, 51 to 55, 99 and Annex III first
- GDPR Articles 5, 6, 9, 13 to 15, 22, 28, 35, 44 to 49
- [NIST AI RMF 1.0](https://www.nist.gov/itl/ai-risk-management-framework) core and Playbook
- ISO/IEC 42001 clauses 4 to 10 and Annex A; ISO/IEC 22989 key terms; ISO/IEC 42005 overview
- [OECD AI Principles](https://oecd.ai/en/ai-principles)

## Key ideas to know cold

**EU AI Act risk tiers**

| Tier | Examples | What happens |
| --- | --- | --- |
| Prohibited (Art. 5) | Social scoring, manipulative techniques, untargeted facial image scraping, emotion recognition at work or school (with exceptions) | Banned |
| High risk (Art. 6, Annex I and III) | Employment screening, credit scoring, education, essential services, law enforcement, safety components of regulated products | Full obligations: risk management, data governance, documentation, logging, transparency, human oversight, accuracy and robustness, QMS, conformity assessment |
| Limited / transparency risk (Art. 50) | Chatbots, deepfakes, AI-generated content | Disclosure duties |
| Minimal risk | Spam filters, AI in games | No new obligations; voluntary codes |

**Dates changed in 2026:** the Digital Omnibus on AI amended the Act. High-risk rules for Annex III systems now apply from 2 December 2027, and for AI systems classified as high risk under Article 6(1) and Annex I from 2 August 2028 (originally 2 August 2026). Machine-readable labelling of AI-generated content applies from 2 December 2026, and new prohibited practices were added. Check the consolidated text on EUR-Lex.

**General-purpose AI model provider obligations (Art. 51 to 55):** technical documentation, information for downstream providers, copyright policy, training data summary. Extra duties for models with systemic risk.

**NIST AI RMF:** version 1.0 is still current (a revision is in progress; no new version yet). Companion: Generative AI Profile, NIST AI 600-1. Four functions: **Govern** (culture, policies, accountability) runs across **Map** (context and risks), **Measure** (assess and track), **Manage** (prioritise and act).

**ISO/IEC trio:** 22989 = concepts and terminology; 42001 = AI management system you can certify against; 42005 = AI system impact assessment guidance.

**Privacy law already regulates AI:** lawful basis for training data, purpose limitation when reusing data, DPIAs for high-risk processing, and GDPR Article 22 rights on solely automated decisions with legal or similarly significant effects.

## Claude prompts

```
Build a table of EU AI Act obligations for high-risk AI by role: provider, deployer, importer, distributor.
Cite the article for each. Flag anything you are unsure of so I can check it on EUR-Lex.
```

```
Map the NIST AI RMF functions to ISO/IEC 42001 clauses. Show where they line up and where they don't.
```

```
Here is a use case: [describe it]. Classify it under the EU AI Act, explain why, and list the top five obligations for the deployer.
```

```
Quiz me on how GDPR applies to AI training data. Use scenarios about lawful basis, purpose limitation and Article 22.
```

## Self-check

**1.** A company uses an AI tool to rank job applicants. Under the EU AI Act this is most likely:
- A. Prohibited
- B. High risk
- C. Limited risk
- D. Minimal risk

<details><summary>Answer</summary>B. Employment and recruitment uses are listed in Annex III.</details>

**2.** Which NIST AI RMF function is cross-cutting and informs the other three?
- A. Map
- B. Measure
- C. Manage
- D. Govern

<details><summary>Answer</summary>D. Govern sets culture, policies and accountability that run across Map, Measure and Manage.</details>

**3.** Which standard can an organisation be certified against for its AI management system?
- A. ISO/IEC 22989
- B. ISO/IEC 42001
- C. ISO/IEC 42005
- D. NIST AI RMF

<details><summary>Answer</summary>B. ISO/IEC 42001 is a certifiable management system standard. 22989 is terminology, 42005 is impact assessment guidance, and the NIST AI RMF is voluntary.</details>

**4.** A bank wants to reuse customer support transcripts to fine-tune a model. What should the privacy team check first?
- A. Model accuracy
- B. Whether the new purpose is compatible with the original purpose and has a lawful basis
- C. Cloud hosting costs
- D. Whether the model is open source

<details><summary>Answer</summary>B. Purpose limitation and lawful basis come first when reusing personal data for AI training.</details>
