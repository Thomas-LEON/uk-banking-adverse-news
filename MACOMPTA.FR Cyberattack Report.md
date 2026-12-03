# MACOMPTA.FR Cyberattack & Alleged Data Leak Report

**Date:** December 3, 2026

---

## 1. What Happened

**MACOMPTA.FR**, a French **SaaS** (Software as a Service, meaning cloud-hosted software accessed online rather than installed locally) provider of accounting, invoicing, payroll, and business management tools based in Lagord, France, confirmed it suffered a cyberattack targeting its information systems. The company is publicly traded on Euronext Growth under the ticker **ALCPA** and **ISIN** (International Securities Identification Number, a unique identifier for traded securities) `FR001400NQB6`.

* **What we know (Confirmed):**
  * **Monday, November 30, 2026 (9:00 PM CET):** MACOMPTA.FR detected a cyberattack against its information systems and suspended access to its platform as a precautionary measure.
  * **Wednesday, December 2, 2026 (6:00 PM CET):** The company published a formal regulatory press release via Actusnews confirming the cyberattack and the temporary service outage, while also notifying users via email.
  * **Thursday, December 3, 2026:** Service restoration was projected for Thursday morning following security checks, though full confirmation of recovery had not yet been publicly verified in morning press reports.

* **What is a hypothesis / unverified claim:**
  * On **December 1–2, 2026**, a threat actor operating under the alias **"kolde"** advertised a **25 GB** database for sale on a cybercrime forum, claiming it was stolen from MACOMPTA.FR.
  * No sample data accompanied the listing in publicly cross-checked reports, and MACOMPTA.FR has neither confirmed any **data exfiltration** (the unauthorized copying or extraction of data from a network) nor commented on the forum listing. The link between the advertised database and the confirmed cyberattack remains unproven.

* **What we don't know:**
  * Whether the attackers actually accessed, copied, altered, or encrypted any customer data.
  * The exact scope of compromised systems within MACOMPTA.FR's infrastructure.

---

## 2. What Is the Impact

MACOMPTA.FR serves small businesses, freelancers, associations, and accountants, reporting over 100,000 users since its founding in 2007 and 25,000 active clients as of June 30, 2025.

* **Confirmed Operational Impact:**
  * **Multi-day service outage:** From Monday night through at least Thursday morning, clients were locked out of the platform.
  * **Disrupted financial workflows:** Affected organizations could not issue or send client invoices, consult accounting entries, prepare **VAT** (Value-Added Tax, a mandatory consumption tax declaration) filings, access payroll data, review supplier invoices, or share accounting files with their chartered accountants.
  * **No confirmed data loss:** MACOMPTA.FR has not reported any file destruction or database corruption.

* **Potential / Unverified Data Impact (If the "kolde" claim is authentic):**
  * The threat actor claims the 25 GB archive includes nearly **60,000 user accounts**, over **56,000 IBANs** (International Bank Account Numbers, standardized bank account identifiers used for transfers and direct debits—specifically listed as 56,079 in one tracker), roughly **1.2 million invoices**, several million documentary records, identity documents, company records, payroll/social declarations, and bank transaction histories.
  * **Downstream fraud risks (Hypothesis):** If authentic, combining real invoices, IBANs, and identity documents would create a high risk of **wire-transfer fraud** (scams where criminals impersonate a legitimate supplier to request a fraudulent bank account change), unauthorized **SEPA** (Single Euro Payments Area) direct debits, and identity theft.

* **What we don't know:**
  * The exact number of affected client organizations.
  * Whether the outage disrupted only the customer web portal or also the back-end pipelines responsible for transmitting and receiving electronic invoices.

---

## 3. What Is Being Done

* **Actions Confirmed by MACOMPTA.FR:**
  * **Containment:** Immediate precautionary shutdown of platform access upon detection on November 30.
  * **Remediation & Recovery:** Internal technical teams were mobilized to analyze the intrusion, secure the infrastructure, and execute final pre-launch verification checks ahead of the targeted December 3 morning restoration.
  * **Ongoing Investigation & Disclosure:** Forensic investigations continue, and the company committed to informing financial markets of any significant developments.

* **Recommended Precautionary Actions for Clients (Industry Guidance):**
  * **Financial vigilance:** Accounting and payroll teams are advised to strictly verify any vendor requests to change bank details (IBANs) through an independent phone call and monitor bank statements for unauthorized direct debits.
  * **Regulatory documentation:** Under the **GDPR** (General Data Protection Regulation, the European Union's data privacy law), a client company's **DPO** (Data Protection Officer, the individual overseeing data privacy compliance) is advised to log the outage and unconfirmed leak claim in their internal incident register, even if no formal regulatory notification is yet required.

* **What we don't know:**
  * Whether MACOMPTA.FR has filed a formal criminal complaint.
  * Whether the company has notified **ANSSI** (Agence Nationale de la Sécurité des Systèmes d'Information, France's national cybersecurity agency) or **CNIL** (Commission Nationale de l'Informatique et des Libertés, France's data protection regulator).
  * Whether external third-party incident response firms have been brought in to assist.

---

## 4. Potential Root Cause

* **What we know:**
  * MACOMPTA.FR has held **ISO 27001** certification (an international standard verifying that an organization operates a structured Information Security Management System) since June 2025.
  * No official technical details regarding the intrusion vector have been released.

* **Hypotheses (Unconfirmed):**
  * Cybersecurity observers note that the incident could stem from one of three standard intrusion vectors typical of SaaS accounting platform attacks:
    1. **Ransomware** (malicious software that encrypts files or locks systems to extort a payment), which often forces a prolonged multi-day platform shutdown for clean restoration.
    2. **Compromise of administrator accounts** (stolen or phished privileged credentials giving attackers broad access to databases and infrastructure).
    3. **Exploitation of a software vulnerability** (a technical flaw in an internet-facing application, API, or server component).

* **What we don't know:**
  * The initial entry point, the attackers' **modus operandi** (operational method), how long they had access before detection on November 30, and whether any third-party hosting or software supplier was involved.

---

## 5. Sources and References

* **MACOMPTA.FR Official Press Release (via Boursorama / Actusnews):** *MACOMPTA.FR informe le marché d'une cyberattaque ayant entraîné une interruption temporaire de ses services* (December 2, 2026) — https://www.boursorama.com/bourse/actualites/macompta-fr-macompta-fr-informe-le-marche-d-une-cyberattaque-ayant-entraine-une-interruption-temporaire-de-ses-services-0c578c06bb483b3024e1b414b19a06c2
* **MACOMPTA.FR Original PDF Release (Actusnews):** *Communiqué de presse Cyberattaque* (December 2, 2026) — https://www.actusnews.com/news/101627-cp-cyberattaque_vf.pdf
* **Cyberattaque.org:** *macompta.fr : une cyberattaque paralyse la comptabilité et la facturation des entreprises* (December 2, 2026) — https://www.cyberattaque.org/macompta-fr-une-cyberattaque-paralyse-la-comptabilite-et-la-facturation-des-entreprises/
* **Fuites Infos:** *MaCompta.fr : cyberattaque et base de 25 Go mise en vente sur un forum* (December 1, 2026) — https://fuitesinfos.fr/article/2026-12-01-macompta-fr
* **Mac4Ever:** *macompta.fr victime d'une cyberattaque : quelles données touchées ?* (December 3, 2026) — https://www.mac4ever.com/securite/199460-macompta-fr-victime-d-une-cyberattaque-quelles-donnees-touchees
* **Business Times:** *Macompta.fr : accès au logiciel attendu jeudi matin après la cyberattaque* (December 3, 2026) — https://business-times.fr/macompta-fr-cyberattaque-acces-plateforme-jeudi/
* **Leto Legal:** *Cyberattaque MACOMPTA.FR : plateforme SaaS comptable suspendue* (December 2, 2026) — https://www.leto.legal/news/macompta-cyberattaque-plateforme-suspendue-comptabilite-facturation-paie-2026
* **TinyNews:** *Macompta.fr piraté : quels risques pour vos factures ?* (December 3, 2026) — https://www.tinynews.be/macompta-fr-cyberattaque-factures-iban/
* **Ostraca:** *Fuite MaCompta.fr 2026 : 56 079 IBAN et factures revendiqués* (December 3, 2026) — https://ostraca.fr/fuites-de-donnees/fuite-macompta-2026/