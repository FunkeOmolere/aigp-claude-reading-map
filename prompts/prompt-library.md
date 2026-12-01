# AIGP Prompt Library

Copy, paste, and replace anything in `[brackets]`. These work best in a Claude Project with the BoK v2.1 PDF uploaded, or with the [AIGP Study Coach skill](../skill/aigp-study-coach/SKILL.md) installed.

## 1. Set up a study session

```
You are my AIGP exam coach. Use the IAPP AIGP Body of Knowledge v2.1 as the syllabus and the sources I provide as the factual basis. If you cannot verify a source, say so.
Today we are working on [Domain / competency, e.g. III.C].
Ask me one scenario question at a time with four options.
After each answer, give the best answer, why it is best, and why each other option is weaker.
Keep score. After 10 questions, tell me my weakest BoK line.
```

## 2. Diagnose where you are

```
Give me a 20-question diagnostic across all four AIGP domains, weighted to the BoK v2.1 question ranges.
Don't show answers until the end. Then give me a score per domain and a study priority list.
```

## 3. Learn a concept

```
Explain [concept, e.g. concept drift] in plain English, then in AIGP exam language.
Give me one real-world example and one exam-style trap answer people fall for.
```

```
I'm going to explain [concept] back to you. Mark it against the BoK and tell me what I got wrong or missed.
```

## 4. Work from the primary text

```
Here is [EU AI Act Article 26 / NIST AI RMF MAP 1 / ISO/IEC 42001 clause 6.1]:
[paste text]
Summarise it in 5 bullets, then ask me 3 scenario questions based only on this text.
```

## 5. Compare and contrast

```
Make a comparison table of [X] vs [Y] (e.g. provider vs deployer, NIST AI RMF vs ISO/IEC 42001, RAG vs fine-tuning).
Then give me 3 questions where the difference decides the answer.
```

## 6. Drill weak spots

```
My weakest areas are [list BoK lines]. Give me 15 questions on only these, getting harder as I go.
If I get two wrong in a row on the same idea, stop and re-teach it.
```

## 7. Think like the exam

```
For this question, tell me which option a governance lead would choose, not an engineer, and why:
[paste question]
```

```
Show me the 5 most common ways AIGP questions try to trick candidates, with an example of each.
```

## 8. Final week

```
Make me a one-page cheat sheet for AIGP BoK v2.1, organised by domain. Key terms, frameworks, roles and lifecycle stages only.
```

```
Run a 50-question timed mock. Give me one question at a time. Tell me at the end if I was on pace for 100 questions in 165 minutes (about 1 minute 39 seconds each).
```

## Safety check (use often)

```
List every article number, date, fine or threshold you mentioned in this chat, so I can check each one against the source.
```
