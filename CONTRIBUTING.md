# Contributing

Thank you for helping other candidates. This kit stays useful only if it stays current.

## Good contributions

- New self-check questions in the domain guides (scenario style, four options, answer in a `<details>` block with a one-line reason)
- Better or new prompts for the prompt library
- Corrections: anything out of date, wrong or unclear
- BoK change notes when IAPP releases a new version
- Translations

## Licence of contributions

By contributing, you agree that your content contributions are licensed under CC BY-NC 4.0 and code contributions under MIT, matching this repository.

## Rules

1. **No real exam content.** Do not share questions you saw in the AIGP exam. That breaks the IAPP candidate agreement.
2. **Cite primary sources** for legal points (EUR-Lex, NIST, ISO, OECD, IAPP).
3. **Map to the BoK.** Tag new content with its competency, for example `III.C`.
4. **Plain English, British spelling.**

## How to contribute

1. Fork the repo
2. Create a branch: `git checkout -b add-domain-iii-questions`
3. Make your change
4. Open a pull request saying what you changed and which BoK line it covers

If you update `skill/aigp-study-coach/SKILL.md`, bump its `version` and rebuild the zip:

```bash
cd skill && zip -r ../downloads/aigp-study-coach.zip aigp-study-coach && cd ..
```
