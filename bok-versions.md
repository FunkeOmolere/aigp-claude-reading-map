# AIGP Body of Knowledge Versions

**Check your exam date first.** The version you study must match the version in force on the day you sit the exam.

| Version | In force for exams from | Status in this repo |
| --- | --- | --- |
| v1.0 | 2024 launch | Retired. Seven domains. Ignore material written for it |
| v2.0.1 | 3 February 2025 | Retired. First four-domain version |
| **v2.1** | **2 February 2026** | **Current. Everything in this repo is aligned to v2.1** |
| Next version | Not announced as of 1 December 2026. IAPP announces changes at least 90 days ahead | Watching. This repo will be updated when IAPP publishes it |

## Which version should I study?

| Your exam date | Study |
| --- | --- |
| Before any announced change takes effect | v2.1, as in this repo |
| On or after a new BoK's effective date | The new BoK. Use this repo for concepts, but check every domain guide against the new blueprint |
| Not booked yet | Book before the change if you are ready, or wait for the new BoK and the updated repo |

IAPP periodically updates the AIGP blueprint and announces changes at least 90 days ahead. Always confirm on the [IAPP AIGP page](https://iapp.org/certify/aigp).

## When to book your exam

As of 1 December 2026, the AIGP exam follows BoK v2.1, effective 2 February 2026. The IAPP Candidate Handbook says Body of Knowledge and exam changes are announced at least 90 days ahead on the IAPP website, so there is no need to rush.

- **Book when you feel sufficiently prepared**, and allow for limited availability during holiday periods.
- **Rescheduling:** test-centre appointments up to 48 hours before; OnVUE remote appointments up to 15 minutes past the scheduled time.
- **Retakes:** you cannot schedule a retake sooner than seven days after a previous attempt, and a retake means buying a new exam.
- **Testing online?** Complete Pearson VUE's system check before exam day.
- **Study time:** IAPP recommends at least 30 hours. The 8-week plan here is 40 to 56.

Source: IAPP Candidate Handbook v5.3.2, effective 1 June 2026, and the IAPP AIGP Study Guide. Check current versions before booking.

## What usually carries over

Past updates kept the core and changed the edges. From v2.0.1 to v2.1, IAPP kept the four domains and shifted weight towards operational lifecycle work and third-party governance. Expect the next version to work the same way:

- **Likely to stay:** the four-domain structure, responsible AI principles, roles, impact assessments, the lifecycle approach, NIST AI RMF, ISO/IEC 42001, EU AI Act risk tiers
- **Likely to change:** newly passed AI laws, EU AI Act implementation details and amendments, agentic AI, GPAI obligations, question ranges per competency

So if you are studying now for an exam in 2027, nothing here is wasted. Focus on concepts, then do a gap check when the new BoK lands.

## Gap check when a new BoK is published

Use this prompt with both PDFs uploaded to Claude:

```
I've uploaded AIGP BoK v2.1 and the new AIGP BoK.
Compare them line by line. Give me a table: competency, what's new, what's removed, what's reworded, and the change in question range.
Then list the three areas I should study more because of the change.
```

## Maintainer checklist for a new BoK

- [ ] Add the new version to the table above and mark v2.1 as retiring
- [ ] Update question ranges in `README.md`, every file in `domains/`, and `skill/aigp-study-coach/SKILL.md`
- [ ] Add new or changed performance indicators to each domain guide
- [ ] Review the reading map for new laws or standards
- [ ] Add rows to the tracker in `study-plan/8-week-tracker.md` for any new competencies
- [ ] Bump the skill version, rebuild `downloads/aigp-study-coach.zip`
- [ ] Add a CHANGELOG entry and tag a release
- [ ] Update `.github/bok-hash.txt` so the watcher stops alerting

The [BoK watcher](.github/workflows/bok-watch.yml) checks the IAPP BoK PDF every week and opens an issue if it changes.
