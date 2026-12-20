# Post-Quantum Readiness Questionnaire for Vendors and Partners

**Client:** Kestrel Mutual Bank (simulated)
**Send to:** every vendor or partner behind a Priority 1 system: CDN and WAF provider (CBOM-01), payments processor (CBOM-04), firewall vendor (CBOM-05), loan origination provider (CBOM-07), HSM vendor (CBOM-09), ATM vendor (CBOM-15), and the file transfer counterparties (CBOM-16)
**Due back:** 30 June 2027

Seven of Kestrel's nine Priority 1 systems depend on a third party. Kestrel cannot meet ASD's end-2028 and end-2030 milestones unless these providers move in time. This questionnaire asks each one for a clear, written position.

---

## A. Inventory

1. Which public-key algorithms (RSA, Diffie-Hellman, ECDH, ECDSA, EdDSA) does your product or service use, and for what (key exchange, signatures, key wrapping, firmware signing)?
2. Can you give us a cryptographic bill of materials (CBOM) for the product versions we run?

## B. Roadmap

3. Do you have a published post-quantum migration roadmap? Please attach it.
4. By what date will your product support ML-KEM for key exchange and ML-DSA for signatures in the versions available to us?
5. Will those changes need new hardware, a firmware update, a major version upgrade, or only a configuration change?

## C. Standards and settings

6. Which parameter sets will you support? ASD's approved list sets ML-KEM-1024 for key agreement and ML-DSA-65 at minimum (ML-DSA-87 preferred) for signatures.
7. Will you support hybrid modes (for example X25519 combined with ML-KEM) as an interim step, and can they be turned off once pure post-quantum options are available?
8. Do your products support AES-256 everywhere symmetric encryption is used?

## D. Crypto agility

9. Can algorithms be changed by configuration, without re-engineering the product?
10. How do you test that a change of algorithm doesn't break interoperability with your other customers and partners?

## E. Commitments and evidence

11. Will you agree to contract terms that commit you to the dates in your roadmap, with notice if they change?
12. Which independent testing or certification will back up your answers?

---

## How Kestrel will rate the answers

| Rating | Meaning | Kestrel's response |
|---|---|---|
| Green | Written roadmap, support for ASD-approved parameter sets before the end of 2028, contract commitment offered | Plan migration around the vendor's dates |
| Amber | Roadmap exists but dates are after 2028, unclear parameter sets, or no contract commitment | Escalate through the account relationship and add contract terms at renewal |
| Red | No roadmap, or no answer by the due date | Raise in the risk register, report to the Board, and start assessing alternative providers |
