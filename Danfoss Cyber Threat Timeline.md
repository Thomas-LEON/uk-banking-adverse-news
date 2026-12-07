# Executive Brief: Danfoss (DK) Cyber Threat Timeline

**Date:** December 7, 2026 | **Focus:** OT / Cold-Chain Risk

## Oct 11–13, 2026 — Wave 1: French Supermarkets & Blood Banks
* **Known:** Attackers hijacked internet-exposed refrigeration controllers across ~700 French supermarkets (Intermarché, Carrefour, Coopérative U, Monoprix, E.Leclerc) and attempted to overheat three French Blood Establishment (EFS) plasma fridges (stopped by staff). Forced defrost cycles pushed temperatures to 50–80°C, causing tens of millions of euros in spoiled inventory. Impacted devices were primarily End-of-Life Danfoss units (AK-SM 800, AK-SC 355) and unpatched AK-SM 800A controllers, alongside Copeland/Dixell XWEB units.
* **Unknown / Hypotheses:** Authorities have not confirmed the exact initial access vector (chaining 2025 flaws `CVE-2025-41450`/`41451` vs. default/stolen credentials). Motive is unconfirmed (no ransom or data theft); French authorities attributed the wave to Iran’s IRGC (*Shahid Kaveh*), with analysts hypothesizing retaliation for France’s Sept 2026 military deployment to Saudi Arabia.

## Nov 2, 2026 — Wave 2: Pan-European Retail Expansion
* **Known:** Similar defrost-cycle attacks disrupted 115+ supermarkets across Belgium, Sweden, Ireland, the Netherlands, Luxembourg, Portugal, Italy, Germany, and Estonia. Danfoss confirmed targeted units were on unsecured networks using default passwords.
* **Unknown / Hypotheses:** Unclear if Wave 2 was solely the original state-backed actor or included opportunistic copycats. Public reporting has also accused unnamed China/Russia-based groups without official confirmation.

## Nov 20–24, 2026 — Critical Unpatched RCE (`CVE-2026-129713`)
* **Known:** Danfoss (`DSA-2026-12-01`) and CISA (`ICSA-26-328-03`) disclosed a critical pre-authentication buffer overflow affecting AK-SM 8xxA controllers (v5.4.0 and earlier). No patch is available yet (slated for v5.5.x); CISA reports no known exploitation to date.
* **Unknown / Hypotheses:** Exact global exposure today (Claroty identified 2,765 internet-facing AK-SM 800A units in August 2026, prior to the October takedowns).

## Dec 3, 2026 — Icon2 Mobile App Flaw (`CVE-2026-133635`)
* **Known:** Danfoss (`DSA-2026-12-03`) disclosed hard-coded credentials in the Icon2 app (≤ v1.3.15) exposing Danfoss online storage. Main Icon2 controllers were unaffected; patched in v1.3.16.

## Dec 9, 2026 (Upcoming) — CISA KEV Deadline (`CVE-2025-41450`)
* **Known:** U.S. federal remediation deadline for the actively exploited 2025 AK-SM 800A authentication bypass.

---

## Immediate Action Required
Remove all Danfoss controllers from public IP exposure, enforce VPN-only access and Strict Mode, rotate default credentials, upgrade Icon2 to v1.3.16, and decommission End-of-Life AK-SM 800 / AK-SC 355 units.

## Sources
* **Danfoss Security Advisories:** [DSA-2026-12-01, DSA-2026-12-03 & 2025 Advisories](https://www.danfoss.com/en/service-and-support/coordinated-vulnerability-disclosure/danfoss-security-advisories/)
* **CISA ICS Advisory:** [ICSA-26-328-03 (Danfoss AK-SM 8xxA)](https://www.cisa.gov/news-events/ics-advisories/icsa-26-328-03)
* **Sekoia (Nov 10, 2026):** [Cold Chain Attack: Unpatched Danfoss Controllers Exploited](https://www.sekoia.com/blog/the-cold-chain-on-fire-unpatched-danfoss-controllers-exploited)
* **FlawFence (Oct 16, 2026):** [Danfoss Cyberattack Timeline & CVEs](https://flawfence.com/blog/en/danfoss-refrigeration-controller-cyberattack-french-supermarkets/)
* **Cloud Security Alliance (Oct 13, 2026):** [Danfoss Controller Hijacking: Facts vs. Hypotheses](https://labs.cloudsecurityalliance.org/research/csa-research-note-danfoss-controller-french-retail-sabotage/)