# Quantum Readiness Assessment: Kestrel Mutual Bank

A post-quantum readiness assessment of a simulated Australian bank, run the way a cyber risk consultant would run it. It follows ASD's LATICE framework and ends with a board report, a prioritised migration roadmap lined up with ASD's 2028 and 2030 milestones, and a questionnaire for the vendors who control most of the timeline.

> Kestrel Mutual Bank is fictional. All systems and figures are simulated.

## The client's question

ASD recommends that Australian organisations stop using traditional public-key cryptography (RSA, Diffie-Hellman and elliptic curves) by the end of 2030, because a large enough quantum computer will break it. Kestrel's board asked: **how exposed are we, what do we fix first, and what do we need to decide now?**

## What I found

- **18 of 21** cryptographic uses rely on algorithms a quantum computer would break.
- **11 are already exposed.** Their data needs to stay secret (or their signatures trusted) for longer than the time left before a capable quantum computer, once you add the time it takes to migrate. Attackers can record traffic today and decrypt it later.
- **Mortgage and core banking data carry the most risk**, because they must stay confidential for 30 years or more.
- **9 systems are Priority 1, and 7 of those depend on a vendor or partner**, so the bank can't fix them on its own.
- **The bank has no transition plan**, so it has already missed ASD's first milestone (a plan by the end of 2026).

![Mosca's inequality chart](images/mosca_chart.png)

## How I prioritised

I used **Mosca's inequality**: if **X + Y > Z**, a system is already exposed.

- **X**: how many years the data or signature must stay trustworthy (mortgage data: 30 years)
- **Y**: how many years it will take to migrate the system
- **Z**: how many years until a quantum computer can break RSA and elliptic curves. This is a planning assumption (2035), so I also tested 2030 and 2040.

Exposed systems that are also business-critical became Priority 1. The result holds up under different assumptions: 15 systems are exposed if you assume 2030, and 4 are still exposed if you assume 2040.

## Deliverables

| Deliverable | What it is |
|---|---|
| [Assessment report](report/Quantum-Readiness-Assessment.md) | Executive summary, six findings, roadmap and assumptions |
| [Inventory and risk model (Excel)](workbook/Kestrel-CBOM-and-Risk-Model.xlsx) | The cryptographic inventory with Mosca's inequality and priorities built in. Change the assumed quantum year and every figure updates. |
| [Vendor questionnaire](vendor/Vendor-PQC-Questionnaire.md) | Twelve questions for the third parties behind Priority 1 systems, with a green, amber and red rating scale |

## Why I did this

I presented on the quantum threat to RSA and elliptic-curve cryptography at the SCONES conference in 2025, focusing on the threat and on quantum key distribution. I later learned that ASD doesn't support quantum key distribution and recommends moving to post-quantum algorithms instead. I wanted to see what that move really involves for an organisation, so I ran the assessment a consultant would.

## Sources

- ASD, [Planning for post-quantum cryptography](https://www.cyber.gov.au/business-government/secure-design/planning-post-quantum-cryptography)
- ASD, [ISM Guidelines for cryptography](https://www.cyber.gov.au/ism/2026-12/guidelines-for-cryptography)
- NIST, [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)
- Mosca, M. (2018). Cybersecurity in an era with quantum computers: will we be ready? *IEEE Security & Privacy*, 16(5).
