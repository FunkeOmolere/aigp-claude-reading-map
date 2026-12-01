# AIGP Claude Reading Map

A free, open study kit for anyone preparing to write the **IAPP AIGP (Artificial Intelligence Governance Professional)** exam, with Claude as your study partner.

![BoK v2.1](https://img.shields.io/badge/AIGP%20BoK-v2.1-brightgreen.svg)
![Content: CC BY-NC 4.0](https://img.shields.io/badge/Content-CC%20BY--NC%204.0-lightgrey.svg)
![Code: MIT](https://img.shields.io/badge/Code-MIT-blue.svg)
![Built with Claude](https://img.shields.io/badge/Built%20with-Claude-orange.svg)
![Version 1.0](https://img.shields.io/badge/Version-1.0-brightgreen.svg)

Aligned to the **AIGP Body of Knowledge and Exam Blueprint v2.1**, effective 2 February 2026. If you are reading notes written for v1.0 (seven domains) or v2.0.1, check them against v2.1 first.

> **A personal note**
>
> While preparing for my AIGP exam, I used Claude as a study companion to explore concepts, challenge my understanding and connect what I was learning to my background in cybersecurity, governance, risk and compliance.
>
> After passing the exam in November 2026, I decided to bring together my research, study notes and preparation approach to help others on their AIGP journey.
>
> My hope is that this resource makes your preparation easier and helps you build knowledge beyond the exam.
>
> This is based on my personal experience, not official IAPP guidance. Always refer to the official Body of Knowledge and primary sources.
>
> Happy studying!
>
> *Funke Omolere*

> **Planning for 2027?** IAPP announces Body of Knowledge and exam changes at least 90 days ahead. Read [bok-versions.md](bok-versions.md) for which version applies, what usually carries over, and how to gap-check a new BoK. This repo checks the IAPP BoK every week and will be updated when it changes.

---

## What's in the kit

| Folder / file | What it gives you |
| --- | --- |
| [`index.html`](index.html) | The website: the AIGP Reading Map landing page |
| [`full-reading-map.html`](full-reading-map.html) | The full reading map: detailed guide, checklists, prompts and scenarios |
| [`reading-map.md`](reading-map.md) | The core reading stack, in order, mapped to the BoK |
| [`bok-versions.md`](bok-versions.md) | Which BoK version applies to your exam date, booking guidance and how to handle a new BoK |
| [`domains/`](domains/) | One study guide per domain: what to read, key ideas, Claude prompts, self-check questions with answers |
| [`prompts/prompt-library.md`](prompts/prompt-library.md) | Copy-and-paste Claude prompts for tutoring, quizzing and drilling weak spots |
| [`study-plan/8-week-tracker.md`](study-plan/8-week-tracker.md) | An 8-week plan with checkboxes and a BoK confidence tracker |
| [`cheat-sheets.html`](cheat-sheets.html) | Four printable A4 cheat sheets, one per domain |
| [`glossary.md`](glossary.md) | The terms the exam expects you to know cold |
| [`skill/aigp-study-coach/`](skill/aigp-study-coach/SKILL.md) | An installable Claude Skill that turns Claude into an AIGP exam coach |
| [`downloads/aigp-study-coach.zip`](downloads/aigp-study-coach.zip) | The skill, zipped and ready to upload |

---

## Exam at a glance

100 questions in 165 minutes, split into two halves of 50, with an optional 15-minute break between. **You cannot return to the first half once submitted.** Domains III and IV together account for roughly half the questions, so prioritise how governance, law and risk management apply across the AI lifecycle.

| Domain | Questions | Study guide |
| --- | --- | --- |
| I. Foundations of AI governance | 16 to 20 | [01-foundations.md](domains/01-foundations.md) |
| II. Laws, standards and frameworks | 19 to 23 | [02-laws-standards-frameworks.md](domains/02-laws-standards-frameworks.md) |
| III. Governing AI development | 21 to 25 | [03-governing-development.md](domains/03-governing-development.md) |
| IV. Governing AI deployment and use | 21 to 25 | [04-governing-deployment.md](domains/04-governing-deployment.md) |

Source: [AIGP Body of Knowledge v2.1](https://iapp.org/certify/aigp). Check the IAPP site for current price, booking and the candidate handbook.

---

## Three common preparation pitfalls

1. **Weak on Domain I.** Its terms run through the whole exam. Learn the key terminology in the current BoK.
2. **Shaky on the AI lifecycle.** Know the seven stages forwards and backwards, and what happens in each. See [Domain III](domains/03-governing-development.md).
3. **No exam strategy.** IAPP questions are a reading test as much as a subject test. Identify what is asked, spot the role and the stage, and pick the best answer for the scenario, not how your organisation does it. My personal recommendation for this is the free [IAPP Exam Secrets](https://www.drdavidprivacy.com/course/iapp-exam-secrets) class by Dr. Kyle David.

## Quick start (15 minutes)

1. **Download the official BoK v2.1** from the [IAPP AIGP page](https://iapp.org/certify/aigp).
2. **Install the AIGP Study Coach skill**: download [`aigp-study-coach.zip`](downloads/aigp-study-coach.zip) and keep it zipped. In Claude, turn on **Code execution and file creation** (Settings > Capabilities), then go to **Customize > Skills**, click **+**, choose **Create skill > Upload a skill**, and select the ZIP.
3. **Create a Claude Project** called "AIGP prep" and upload the BoK PDF to it, so Claude's answers stay anchored to the blueprint.
4. **Rate yourself**: open the [tracker](study-plan/8-week-tracker.md) and score every BoK line 1 to 5.
5. **Start week 1**: say to Claude *"Coach me on AIGP Domain I. Start with a diagnostic of 10 questions."*

---

## How to use Claude well

Claude is strongest as a tutor and quiz partner. It is weakest on exact article numbers, recent amendments and enforcement dates.

**Do**
- Ask for the *best* answer, not just a correct one. AIGP options are often all plausible.
- Ask Claude to explain why each wrong option is wrong.
- Paste in the primary text (an EU AI Act article, a NIST AI RMF subcategory) and ask Claude to work from that.
- Teach it back: explain a concept to Claude and ask what you got wrong.

**Don't**
- Trust article numbers, fines or dates without checking EUR-Lex or the regulator's site.
- Upload confidential workplace information, personal data, restricted exam content or copyrighted material you don't have permission to share. Check your AI tool's privacy settings.
- Treat Claude's practice questions as a stand-in for the official IAPP practice exam.
- Study from material written for an older BoK without checking it against v2.1.

---

## Contributing

Passed AIGP recently? Spotted something out of date? Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Good first contributions: new self-check questions, better prompts, and BoK change notes when IAPP releases a new version. Use the **BoK update** issue template if you spot a new blueprint first.

---

## About

Created by **Funke Omolere** (CISM, CRISC, CIPM, AIGP, ISO/IEC 42001 Lead Auditor), Senior Technology Compliance Product Owner and GRC Lead, London. Version 1.0 · Applicable BoK v2.1 · Last reviewed 1 December 2026.

## Disclaimer

Independent educational resource. Not affiliated with or endorsed by IAPP. Contains no real examination questions. Not legal advice. The IAPP Body of Knowledge is the authoritative source for what is tested. The AIGP Study Coach skill is an independent study aid, not an IAPP product, and does not guarantee exam success.

## Licence

This repository uses two licences.

| What | Licence | File |
| --- | --- | --- |
| **Original educational content**: the AIGP Reading Map, website text, cheat sheets, domain guides, self-check questions, glossary, study plan, study prompts, memory stickers, scenarios and the AIGP Study Coach skill instructions | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) | [LICENSE-CONTENT.md](LICENSE-CONTENT.md) |
| **Website source code**: HTML structure, CSS, JavaScript, the GitHub Actions workflow and other code | MIT | [LICENSE](LICENSE) |

Under CC BY-NC 4.0 you may use the content for personal learning, and share and adapt it for noncommercial purposes, with appropriate attribution ("AIGP Reading Map by Funke Omolere, CC BY-NC 4.0"). **Commercial use requires my permission.**

**Not covered by either licence:** IAPP materials (including the AIGP Body of Knowledge, Candidate Handbook, Study Guide, Key Terms and exam content), the IAPP and AIGP names and marks, laws, regulations, standards and frameworks referred to here, linked third-party resources such as IAPP Exam Secrets by Dr. Kyle David, and third-party assets such as fonts. These remain subject to their owners' terms.

© 2026 Funke Omolere. Original educational content licensed under CC BY-NC 4.0.
Free for personal learning, noncommercial sharing and adaptation with appropriate attribution. Commercial use requires permission.
Independent educational resource. Not affiliated with or endorsed by IAPP.
