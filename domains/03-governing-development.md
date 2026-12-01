# Domain III: Governing AI Development

**21 to 25 questions**

## What the BoK tests

| Competency | Questions | In plain words |
| --- | --- | --- |
| III.A Govern design and build | 6 to 8 | Business context and use case; impact assessment; policies applied to model selection, human oversight, metrics, operational controls; risk tools (probability/severity matrix, mitigation hierarchy, stakeholder mapping, benchmarking, pilots); documentation |
| III.B Govern data for training and testing | 6 to 8 | Lawful rights, quality, quantity, integrity, fit-for-purpose; lineage and provenance; unit, integration, validation, performance, security, bias and interpretability testing; managing issues; documentation |
| III.C Govern release, monitoring and maintenance | 8 to 10 | Release readiness (model cards, conformity); monitoring and retraining schedule; audits, red teaming, threat modelling, security testing; incidents from brittleness, poor data, drift; public disclosures and post-market monitoring |

III.C (8 to 10 questions) is the highest-weighted competency in Domain III.

## Read

- BoK v2.1, Domain III
- ISO/IEC 42005 (AI system impact assessment)
- NIST AI RMF Map and Measure, and the Playbook actions for them
- A few real model cards (search "model card" on any major model provider's site)
- EU AI Act Articles 9 to 15 and 72 (post-market monitoring)

## The OECD AI system lifecycle (learn it forwards and backwards)

A seven-stage study model adapted from the OECD. It is iterative, not strictly sequential: impact assessment, risk management, documentation, human oversight and stakeholder engagement run throughout. Learn the seven stages and two sub-activities for each.

| # | Stage | Sub-activities |
| --- | --- | --- |
| 1 | Plan and design | Business case, objectives, impact assessment, requirements |
| 2 | Collect and process data | Cleaning, pre-processing, transformation, privacy-enhancing tech, bias audit of the data, provenance |
| 3 | Develop and train the model | Model selection, training, fine-tuning, feature engineering, documentation |
| 4 | Verify and validate | Performance, bias, security and interpretability testing, red teaming |
| 5 | Deploy | Release readiness, model card, conformity, user training, pilot |
| 6 | Operate and monitor | Drift monitoring, incidents, retraining, audits, user feedback |
| 7 | Retire | Decommission, data retention or deletion, notify users, archive records |

## Key ideas to know cold

- **Impact assessment early:** do it at design, before data collection, and revisit it at each major change.
- **Risk treatment options:** avoid, reduce, transfer, accept. Often presented as a hierarchy, but the right choice depends on the risk; document any residual risk.
- **Data lineage vs provenance:** provenance is the origin and history of data, including its sources and collection context (ownership and usage rights are assessed separately); lineage is how it moved and changed through the pipeline.
- **Test types:** unit, integration, validation, performance, security (including adversarial), bias, interpretability.
- **Failure causes:** brittleness, lack of robustness, poor data quality, model drift, data drift.
- **Drift:** *data drift* means the input distribution has changed. *Concept (model) drift* means the relationship between inputs and the right output has changed.
- **Red teaming:** structured adversarial testing to find harmful or unintended behaviour before and after release.
- **Release readiness:** documentation complete, model card written, conformity requirements met, monitoring and incident plan in place.

## Claude prompts

```
Walk me through an AI impact assessment for a CV-screening model, step by step, as an auditor reviewing it.
At each step, tell me what evidence I would expect to see.
```

```
Quiz me on data drift, concept drift and brittleness. Give me a scenario for each and make me name it.
```

```
What should a model card contain? Compare it with EU AI Act technical documentation for high-risk AI.
```

```
Give me a release-readiness checklist for a high-risk AI system. Then ask me 5 scenario questions where one item is missing.
```

## Self-check

**1.** A fraud model performs well at launch but accuracy drops six months later because fraudsters change tactics. This is best described as:
- A. Data poisoning
- B. Concept drift
- C. Overfitting at training
- D. Brittleness

<details><summary>Answer</summary>B. The relationship between inputs and the right output has changed.</details>

**2.** When should the first AI impact assessment be done?
- A. After deployment
- B. At design, before building, then updated through the lifecycle
- C. Only if a regulator asks
- D. After the first incident

<details><summary>Answer</summary>B. Early assessment shapes design choices and is revisited at each major change.</details>

**3.** A team finds a bias risk it cannot remove. What should happen before the risk is accepted?
- A. Ignore it if the model is accurate
- B. Reduce it with controls and transfer what can be transferred, then document any residual risk
- C. Release and monitor
- D. Disclose it publicly

<details><summary>Answer</summary>B. Avoid, reduce, transfer, then formally accept and document residual risk.</details>

**4.** Which activity is most useful for finding harmful outputs a generative model could produce under adversarial prompting?
- A. Unit testing
- B. Red teaming
- C. Load testing
- D. Benchmarking against competitors

<details><summary>Answer</summary>B. Red teaming deliberately probes for misuse and harmful behaviour.</details>
