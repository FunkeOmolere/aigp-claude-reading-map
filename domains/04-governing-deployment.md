# Domain IV: Governing AI Deployment and Use

**21 to 25 questions**

## What the BoK tests

| Competency | Questions | In plain words |
| --- | --- | --- |
| IV.A Evaluate key factors and risks in the decision to deploy | 6 to 8 | Use case context (objectives, performance, data, ethics, workforce readiness); model types (classic vs generative, proprietary vs open source, small vs large, language vs multimodal); deployment options (cloud, on premises, edge; as is, fine-tuned, RAG, agentic) |
| IV.B Assess the AI system | 5 to 7 | Impact assessment on the selected system; vendor and licence terms; extra obligations and liability when deploying your own proprietary model |
| IV.C Govern deployment and use | 9 to 11 | Policies for data, risk, issues and user training; monitoring and retraining; periodic assessments; incidents and post-market monitoring; secondary and downstream uses; external communications; deactivation and localisation controls |

IV.C (9 to 11 questions) is the highest-weighted single competency on the exam.

## Read

- BoK v2.1, Domain IV
- EU AI Act Article 26 (deployer duties) and Article 27 (fundamental rights impact assessment)
- NIST AI RMF Manage function and Playbook
- Your study guide's chapters on deployment, vendors and monitoring

## Key ideas to know cold

- **Buy vs build:** buying moves some work to the vendor but not your accountability. Building your own model raises your obligations and liability.
- **Deployment approaches and their risks** (RAG, fine-tuning and agentic approaches can coexist in one system):

| Option | Main governance risk |
| --- | --- |
| Use model as is | Little control over behaviour; depend on vendor documentation |
| Fine-tuning | Data memorisation, privacy leakage, bias, IP and unintended behaviour changes |
| RAG | Data leakage, unauthorised retrieval, prompt injection; source quality |
| Agentic | Excessive permissions, unintended actions, tool misuse and inadequate human oversight |

- **Key contractual considerations** (depending on use case, risk and requirements): use of your data for training, IP ownership and indemnity, audit rights, incident notification, model change notice, sub-processors, data location, liability caps, exit and deletion.
- **Secondary uses:** plan for people using the system in ways it was not designed for, and for downstream harms.
- **Deactivation and localisation:** have a tested way to switch off or restrict a system (by region, user group or feature) when it misbehaves.

## Claude prompts

```
List the key contractual considerations I should check when buying a third-party generative AI tool, and the risk each one addresses.
```

```
Compare the governance risks of retrieval-augmented generation, fine-tuning and agentic AI systems. Explain how data sensitivity, system autonomy, access permissions and potential impact shape the controls and level of monitoring required. Give a practical example of each.
```

```
Give me 5 hard AIGP-style scenario questions on when to deactivate or localise an AI system.
```

```
I'm the deployer of a high-risk AI system bought from a vendor. Quiz me on my obligations versus the provider's.
```

## Self-check

**1.** A company licenses a vendor's large language model. Who stays accountable for how the company uses it with customers?
- A. Only the vendor
- B. The company, as deployer, even though some duties sit with the vendor
- C. The cloud host
- D. No one, if the vendor is certified

<details><summary>Answer</summary>B. Buying a model shifts some work to the vendor but not the deployer's accountability for its use.</details>

**2.** An AI agent can send emails and make purchases. Which control matters most?
- A. A larger context window
- B. Least-privilege permissions with human approval for high-impact actions
- C. Faster inference
- D. A better user interface

<details><summary>Answer</summary>B. Autonomous actions need tight permissions and human checkpoints.</details>

**3.** A chatbot starts giving harmful advice in one country after a local news event. What is the best immediate step?
- A. Retrain the model from scratch
- B. Localise or deactivate it in that market, following the incident plan
- C. Wait for the monthly review
- D. Add a disclaimer and carry on

<details><summary>Answer</summary>B. Contain first using deactivation or localisation controls, then investigate and fix.</details>

**4.** Which clause best protects a company that does not want its prompts used to train a vendor's model?
- A. Uptime SLA
- B. A no-training-on-customer-data clause with deletion terms
- C. Price lock
- D. Support hours

<details><summary>Answer</summary>B. It directly limits how the vendor can use your data.</details>
