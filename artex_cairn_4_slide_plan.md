# Presentation Plan: Autonomous AI Cyberattacks (ARTEX & Cairn)

**Target Audience:** Non-technical internal staff
**Format:** 4 Slides (16:9)

---

## Slide 1: From "Copilot" to "Autopilot" — Meet ARTEX and Cairn

### Layout
* **Top Banner (20%):** Title + 1-sentence hook explaining the shift from *Copilot* to *AOF*.
* **Main Body (65%):** Two equal columns side-by-side — **ARTEX** on the left, **Cairn** on the right.
* **Bottom Bar (15%):** A simple 3-step visual flow showing how both work: *1-sentence goal → Multi-agent AI (plans, tests, fixes errors) → Autonomous attack*.

### Content
* **Hook:** Late 2026 marks a turning point: AI is no longer just a *copilot* helping a hacker write a phishing email. With **AOFs (Agentic Offensive Frameworks)**, AI is now on **autopilot**, running cyberattacks from start to finish.

* **Column 1 — ARTEX (Speed and Scale):**
  * *What is it?* An open-source security testing tool released in summer 2026, quickly hijacked by attackers. Its creator took it down in October, but hundreds of copies—and a paid version (*ARTEX Pro*)—are still circulating.
  * *How does it work?* Multiple AI agents (powered by models like Claude, GPT, or DeepSeek) split up the hacking tasks based on a single plain-English instruction.
  * *Why does it matter right now?* Between November and December 2026, **Google, the FBI, Microsoft, and CISA** all issued urgent warnings as attacks spiked.

* **Column 2 — Cairn (Endurance and Autonomy):**
  * *What is it?* Another open-source tool originally built for defensive research, also picked up by malicious actors.
  * *How does it work?* You give it a target and a simple goal (e.g., *"get access"*). Its AI agents explore, test, and change tactics completely on their own.
  * *Why is it a big deal?* In November 2026, Amazon uncovered an autonomous Cairn campaign proving that an AI can hammer a target for hours without ever getting tired.

---

## Slide 2: From Theory to Reality — What These Tools Have Already Done

### Layout
* **Top (30%):** 3 bold stat cards (*KPI cards*) so the audience grasps the scale in 3 seconds.
* **Bottom (70%):** Two clear sections — *What Has Been Hit (The What)* and *How the AI Adapts (The How)*.

### Content
* **3 Key Numbers:**
  * **Under 3 hours:** Record time measured by the FBI to go from a first scan to full admin access (compared to days for a human).
  * **16 hours non-stop:** Length of a 100% autonomous Cairn attack (148 actions in a row with zero human help).
  * **2,250+ companies:** Number of downstream clients targeted in a single supply-chain attack (ConnectWise) using ARTEX.

* **What Has Been Hit (The What):**
  * **Financial sector targeted:** South Korean banks were breached using ARTEX (exposing data from ~67,000 people), and Cairn was linked to a massive credit card theft.
  * **Industry and universities:** Cairn targeted a US aerospace company and Asian universities (testing 30,000 passwords in 6 hours).
  * **Finding unknown flaws:** On one target, Cairn discovered and exploited a brand-new, unknown vulnerability (*zero-day*) all by itself.

* **How It Actually Works (The How):**
  * Unlike old scripts that stop at the first obstacle, these AI agents **read error messages**, figure out why they were blocked, adjust their approach, and try again within seconds.

---

## Slide 3: What Does This Mean for Us? — 4 Concrete Takeaways

### Layout
* **2x2 Grid** (4 clean cards with one simple icon each). Bold title + 2 short lines max per card.

### Content
1. **Reaction time is shrinking fast**
   * When an intrusion takes under 3 hours (or even minutes), a 100% human response is too slow. Blocking threats has to be automatic.
2. **No "magic," just zero room for basic mistakes**
   * These tools don't have superpowers. They exploit classic oversights: an old test portal left online, a weak password, or overly broad access. Before, a mistake could go unnoticed for months; now, an AI finds it in minutes.
3. **Skill is no longer a barrier**
   * Low-skilled criminals can now run complex attacks at scale, while nation-state groups use the exact same tools to multiply their volume of attacks.
4. **The noise paradox (our advantage)**
   * Because these agents rely on trial and error, they are very "noisy" on the network. They trigger plenty of alarms—as long as our defenses are set up to block them right away, not the next morning.

---

## Slide 4: The Bottom Line — And How to Go Further

### Layout
* **Left Column (60%):** The main takeaway in a bold highlight box + the 3 defensive priorities.
* **Right Column (40%):** A visually distinct "Go Further" box (light tinted background).

### Content
* **Main Takeaway:**
  * *"Cyberattacks no longer sleep, and they now move at machine speed. To defend against automated attacks, we need two things: spotless security basics beforehand, and automated blocking when an attack happens."*

* **Our 3 Priorities:**
  1. **Lock down access:** Phishing-resistant MFA and permissions limited to what is strictly necessary.
  2. **Clean up what's exposed:** No forgotten test portals, old accounts, or weak passwords sitting on the internet.
  3. **Automate defense:** Allow security teams to automatically isolate an account or device at the first sign of trouble.

* **Go Further:**
  * *Read the official alerts:* FBI (FLASH), CISA, and Microsoft reports on ARTEX (Nov–Dec 2026); Amazon Threat Intelligence analysis on Cairn.
  * *Internal reflex:* Unsure about an exposed tool, a new AI project, or something unusual? Reach out to the **Cyber / Risk** team early—prevention is always faster than cleanup.