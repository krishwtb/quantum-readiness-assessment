# Quantum Readiness Assessment: Kestrel Mutual Bank

**Prepared by:** Krish Chadha
**Date:** December 2026
**Type:** Simulated client assessment. Kestrel Mutual Bank is fictional, and every system and figure in this report was created for practice.

---

## 1. Executive summary

Kestrel Mutual Bank is not on track to meet ASD's recommendation to stop using traditional public-key cryptography (RSA, Diffie-Hellman and elliptic curves) by the end of 2030.

Key points for the Board:

- **18 of 21** cryptographic uses we found rely on algorithms that a large quantum computer would break.
- **11 are already exposed.** Assuming a capable quantum computer exists by 2035, data these systems send or store today will still need to be secret (or their signatures still need to be trusted) at that point. Attackers can record encrypted traffic now and decrypt it later.
- **Mortgage and core banking data carry the most risk**, because they must stay confidential for 30 years or more.
- **9 systems are Priority 1** and should start migrating in 2027. **7 of those 9 depend on a vendor or partner**, so Kestrel cannot fix them alone.
- **Kestrel has no transition plan.** ASD expects a refined plan by the end of 2026, so Kestrel has already missed its first milestone.

**Recommendation:** Approve a funded post-quantum transition program in Q1 2027 with a named owner, start vendor and partner engagement straight away, and complete three quick wins (sections 4 and 5) by mid-2027.

---

## 2. Why this matters now

Public-key cryptography protects almost every connection Kestrel makes: customers logging in, payments to the processor, branch VPNs and signed loan contracts. A cryptographically relevant quantum computer (CRQC) running Shor's algorithm would break RSA, Diffie-Hellman and elliptic-curve cryptography.

That creates two separate threats:

- **Harvest now, decrypt later.** Encrypted traffic recorded today can be decrypted once a CRQC exists. This affects key exchange and encryption.
- **Forgery.** Once a CRQC exists, attackers could forge signatures on certificates, firmware or contracts. This affects anything that must stay trusted for years.

Symmetric encryption such as AES-256 is not broken this way, so Kestrel's encrypted databases and backups are in good shape.

ASD's transition milestones:

| By | ASD expects organisations to have |
|---|---|
| End of 2026 | A refined transition plan |
| End of 2028 | Started the transition, beginning with critical systems and data |
| End of 2030 | Completed the transition |

As an APRA-regulated bank, Kestrel must also show under CPS 234 that its information security keeps pace with the threats it faces, including in its third-party arrangements.

---

## 3. Approach

The assessment follows the first three phases of ASD's LATICE framework and sets up the last two.

| LATICE phase | What was done |
|---|---|
| Locate | Built a cryptographic bill of materials (CBOM) of 21 uses across 11 business areas, drawn from architecture documents and system owner interviews (simulated). |
| Assess | Estimated how long each system's data or signatures must stay trustworthy, how long migration would take, and how critical the system is to the business. |
| Triage | Applied Mosca's inequality and the priority rules below in the [risk model workbook](../workbook/Kestrel-CBOM-and-Risk-Model.xlsx). |
| Implement | Roadmap in section 5. |
| Communicate and educate | Board recommendations, roadmap and the [vendor questionnaire](../vendor/Vendor-PQC-Questionnaire.md). |

### Mosca's inequality

A system is already exposed if **X + Y > Z**, where:

- **X** is how many years the data or signature must stay trustworthy
- **Y** is how many years it will take to migrate the system
- **Z** is how many years until a CRQC exists

Z is a planning assumption, not a prediction. This assessment uses 2035 (Z = 9 years). ASD's 2030 deadline is earlier and builds in a margin for surprises. The results change with the assumption, but not by enough to change the conclusion:

| Assumed CRQC year | Systems exposed now |
|---|---|
| 2030 | 15 |
| 2035 | 11 |
| 2040 | 4 |

Even under the most optimistic assumption, four systems are exposed today.

### Priority rules

| Priority | Rule | Target |
|---|---|---|
| P1 | Quantum-vulnerable, exposed now, and business-critical | Start in 2027, migrated by end of 2028 |
| P2 | Quantum-vulnerable and either exposed now or business-critical | Migrated by end of 2029 |
| P3 | Any other quantum-vulnerable use, or AES keys shorter than 256 bits | Migrated by end of 2030 |
| Monitor | AES-256 and other symmetric uses | Review annually |

![Mosca's inequality chart](../images/mosca_chart.png)

---

## 4. Findings

### F1. No owner and no transition plan (High)

Nobody at Kestrel owns cryptography as a risk, and before this assessment there was no inventory. ASD's first milestone, a refined plan by the end of 2026, has been missed.

**Recommendation:** Name an executive owner (for example the CISO), add quantum risk to the enterprise risk register, and approve a funded plan in Q1 2027.

### F2. Long-lived customer data is exposed to harvest now, decrypt later (High)

Loan origination (CBOM-07) and core banking key wrapping (CBOM-09) protect data that must stay confidential for 30 years or more. Recorded traffic or stolen backups could be decrypted well within that time. Internet banking (CBOM-01), the mobile banking API (CBOM-03) and the branch VPN (CBOM-05) carry customer data with a ten-year lifetime and are also exposed.

**Recommendation:** Move these paths to ML-KEM key exchange first. For the HSM, get the vendor's post-quantum firmware roadmap and plan any hardware refresh by 2028.

### F3. Vendors and partners set the pace (High)

Seven of the nine Priority 1 systems depend on someone else: the payments processor (CBOM-04), the ATM vendor (CBOM-15), the loan origination provider (CBOM-07), the HSM vendor (CBOM-09), the firewall vendor (CBOM-05), the CDN provider (CBOM-01) and the regulators and auditors who receive file transfers (CBOM-16).

**Recommendation:** Send each the [vendor questionnaire](../vendor/Vendor-PQC-Questionnaire.md) by mid-2027, rate the answers, and add post-quantum requirements to new and renewing contracts.

### F4. The internal root certificate authority is a long-lived trust anchor (High)

The internal root CA (CBOM-12) uses RSA-4096 and is valid until 2041. Every internal certificate chains back to it, and a new post-quantum hierarchy takes years to build and roll out to every device.

**Recommendation:** Design a new ML-DSA certificate hierarchy in 2027 and 2028, and run it alongside the current one until every system trusts it.

### F5. Some devices are weak even before quantum computers arrive (Medium)

Branch door access and CCTV firmware (CBOM-19) is signed with RSA-1024, which is already below today's accepted minimum. These devices cannot be updated to post-quantum signatures.

**Recommendation:** Replace them at the next hardware refresh, and add post-quantum support to purchasing requirements for all new devices.

### F6. Internet banking sessions use 128-bit AES (Low)

Internet banking sessions (CBOM-21) use AES-128. Quantum computers do not break AES, but ASD's ISM approves only 256-bit AES keys after 2030.

**Recommendation:** Prefer AES-256 cipher suites at the CDN. This is a configuration change.

### What is in good shape

The core banking database (CBOM-08) and cloud backups (CBOM-10) use AES-256, which stays approved. Short-lived uses such as staff Wi-Fi, single sign-on tokens and public TLS certificates can follow vendor timelines without adding much risk.

---

## 5. Roadmap

| When | Activity | Systems |
|---|---|---|
| Q1 2027 | Approve the program, name an owner, add quantum risk to the risk register, brief the Board | All |
| Q1 to Q2 2027 | Quick wins: turn on hybrid ML-KEM key exchange at the internet banking CDN, upgrade the SFTP server to an OpenSSH release with hybrid ML-KEM, prefer AES-256 cipher suites | CBOM-01, 16, 21 |
| 2027 | Ask vendors and partners for post-quantum roadmaps; add requirements to contracts | All with dependencies |
| 2027 to 2028 | Priority 1: mobile API to TLS 1.3 then hybrid key exchange, branch VPN, loan origination, payments link, HSM refresh, ATM key loading, new root CA design | P1 |
| 2029 | Priority 2: e-signing, door access and CCTV hardware, issuing CA, single sign-on, public certificates | P2 |
| 2030 | Priority 3, then switch off remaining classical algorithms | P3 |
| After 2030 | Re-run the CBOM every year and watch for new guidance and vulnerabilities | All |

**A note on hybrids.** Most products available today pair a classical algorithm with ML-KEM-768. ASD does not recommend hybrid schemes but does not prohibit them, and expects organisations to move to purely post-quantum algorithms in the end. Its approved list sets ML-KEM-1024 for key agreement and ML-DSA-65 at minimum (ML-DSA-87 preferred) for signatures. Hybrids are a useful first step, not the finish line.

---

## 6. Priority register

The full register, with actions for every entry, is in the [risk model workbook](../workbook/Kestrel-CBOM-and-Risk-Model.xlsx). Changing the assumed CRQC year there updates every figure.

| Priority | ID | System | Algorithm | Threat | X | Y | Gap (X+Y-Z) | Dependency |
|---|---|---|---|---|---|---|---|---|
| P1 | CBOM-09 | Core banking key wrapping (HSM) | RSA-OAEP 2048 | Harvest now, decrypt later | 30 | 4 | 25 | Vendor (HSM) |
| P1 | CBOM-07 | Loan origination system (SaaS) | ECDHE (X25519) | Harvest now, decrypt later | 30 | 3 | 24 | Vendor (SaaS) |
| P1 | CBOM-12 | Internal PKI root CA | RSA 4096 | Forgery once a CRQC exists | 15 | 4 | 10 | None |
| P1 | CBOM-03 | Mobile banking API | ECDHE (P-256) | Harvest now, decrypt later | 10 | 3 | 4 | None |
| P1 | CBOM-05 | Branch site-to-site VPN | DH (MODP Group 14) | Harvest now, decrypt later | 10 | 2 | 3 | Vendor (firewall) |
| P1 | CBOM-01 | Internet banking portal | ECDHE (X25519) | Harvest now, decrypt later | 10 | 1 | 2 | Vendor (CDN and WAF) |
| P1 | CBOM-04 | Payments gateway link | ECDHE (P-384) | Harvest now, decrypt later | 7 | 4 | 2 | Partner (payments processor) |
| P1 | CBOM-16 | Regulatory file transfers (SFTP) | ECDH (curve25519) | Harvest now, decrypt later | 10 | 1 | 2 | Partner (regulators and auditors) |
| P1 | CBOM-15 | ATM remote key loading | RSA 2048 | Harvest now, decrypt later | 5 | 6 | 2 | Vendor (ATM) |
| P2 | CBOM-17 | Loan contract e-signing | RSA 2048 | Forgery once a CRQC exists | 30 | 3 | 24 | Vendor (e-signature SaaS) |
| P2 | CBOM-19 | Branch door access and CCTV firmware | RSA 1024 | Forgery once a CRQC exists | 8 | 5 | 4 | Vendor (security devices) |
| P2 | CBOM-13 | Internal issuing CA | RSA 2048 | Forgery once a CRQC exists | 5 | 3 | -1 | None |
| P2 | CBOM-02 | Internet banking TLS certificate | RSA 2048 | Forgery once a CRQC exists | 1 | 3 | -5 | Vendor (public CA) |
| P2 | CBOM-14 | Staff single sign-on | RSA (RS256) 2048 | Forgery once a CRQC exists | 1 | 3 | -5 | Vendor (cloud identity provider) |
| P3 | CBOM-06 | Staff remote access VPN | ECDHE (P-256) | Harvest now, decrypt later | 7 | 2 | 0 | Vendor (VPN) |
| P3 | CBOM-11 | Email transport | ECDHE (P-256) | Harvest now, decrypt later | 7 | 2 | 0 | Vendor (cloud email) |
| P3 | CBOM-20 | Member CRM (SaaS) | ECDHE (X25519) | Harvest now, decrypt later | 7 | 2 | 0 | Vendor (SaaS) |
| P3 | CBOM-18 | Staff Wi-Fi | ECDHE (P-256) | Harvest now, decrypt later | 1 | 2 | -6 | Vendor (wireless) |
| P3 | CBOM-21 | Internet banking session encryption | AES-GCM 128 | Key length | 10 | 1 | | Vendor (CDN and WAF) |
| Monitor | CBOM-08 | Core banking database | AES 256 | None (symmetric) | 30 | 1 | | Vendor (core platform) |
| Monitor | CBOM-10 | Cloud backups | AES 256 | None (symmetric) | 10 | 1 | | Vendor (cloud) |

---

## 7. Assumptions and limitations

- Kestrel Mutual Bank is fictional. The CBOM, ratings and timelines are illustrative.
- X and Y are estimates. In a real engagement they would come from data owners, records retention schedules and written vendor confirmations.
- Z is a planning assumption. Section 3 shows how the results change under other assumptions.
- The inventory comes from documents and interviews. A real engagement would confirm it with discovery tools and written vendor answers, because cryptography hidden inside applications and hardware is easy to miss.

---

## References

- Australian Signals Directorate, [Planning for post-quantum cryptography](https://www.cyber.gov.au/business-government/secure-design/planning-post-quantum-cryptography)
- Australian Signals Directorate, [Information Security Manual: Guidelines for cryptography](https://www.cyber.gov.au/ism/2026-12/guidelines-for-cryptography)
- Queensland Government, [Planning for quantum computing impacts on encryption factsheet](https://www.forgov.qld.gov.au/information-technology/queensland-government-enterprise-architecture-qgea/qgea-directions-and-guidance/qgea-policies-standards-and-guidelines/planning-for-quantum-computing-impacts-on-encryption-factsheet) (summary of ASD-approved algorithms)
- NIST, [FIPS 203: ML-KEM](https://csrc.nist.gov/pubs/fips/203/final), [FIPS 204: ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) and [FIPS 205: SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final), August 2024
- Mosca, M. (2018). Cybersecurity in an era with quantum computers: will we be ready? *IEEE Security & Privacy*, 16(5).
- APRA, Prudential Standard CPS 234 Information Security
