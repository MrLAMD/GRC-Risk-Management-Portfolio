# Risk Register

**Project:** GRC & Risk Management Portfolio  
**Framework:** NIST CSF 2.0  
**Date:** 2025

---

## Purpose

This Risk Register identifies, scores, and prioritises key cybersecurity risks. Scoring uses a simple **Likelihood × Impact** scale (1–5 each).

| Risk ID | Risk Description | Likelihood (1-5) | Impact (1-5) | Risk Score | Priority | Related CSF Function | Suggested Treatment |
|---------|------------------|------------------|--------------|------------|----------|----------------------|---------------------|
| R-01 | Unauthorised access due to weak or reused passwords | 4 | 5 | 20 | High | Protect / Identify | Enforce MFA + password policy |
| R-02 | Phishing leading to credential compromise | 5 | 4 | 20 | High | Protect / Detect | Security awareness training + email filtering |
| R-03 | Unpatched systems exposing known vulnerabilities | 4 | 4 | 16 | High | Protect / Identify | Formal patch management process |
| R-04 | Data leakage through misconfigured cloud storage | 3 | 5 | 15 | Medium-High | Protect / Govern | Regular configuration reviews + least privilege |
| R-05 | Insider threat (accidental or malicious data exposure) | 3 | 4 | 12 | Medium | Protect / Detect | Access reviews + monitoring |
| R-06 | Ransomware encrypting critical systems | 3 | 5 | 15 | Medium-High | Protect / Respond | Backups + endpoint detection |
| R-07 | Lack of formal incident response process | 4 | 3 | 12 | Medium | Respond / Recover | Develop and test IR playbook |
| R-08 | Insufficient logging and monitoring | 3 | 3 | 9 | Medium | Detect | Implement centralised logging |

---

## Notes from Building This

I started with more than 8 risks and had to force myself to prioritise. It was tempting to list every possible threat, but a usable Risk Register needs focus.

I also learned that a high Likelihood + high Impact risk (like phishing or weak passwords) should usually sit at the top even if the technical fix seems “basic”.
