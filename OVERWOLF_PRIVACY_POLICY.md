# Privacy Policy

**Effective date:** 2026-01-19  
**Product:** Statlock Overlay (Overwolf App)  
**Author:** 14yearsold

---

## 1. Overview

This Privacy Policy explains how **Statlock Overlay** (the “App”, “we”, “our”) handles information when you use the app as a **player** on Overwolf.

The App is designed to:

- Display **real-time Deadlock match data** (heroes, items, statistics) in an in‑game overlay.
- Collect **only the minimum data necessary** to power the overlay and match ingestion.
- Avoid long‑term storage of gameplay data whenever possible.

Your use of Overwolf and Deadlock remains governed by their own Terms of Service and Privacy Policies.

---

## 2. Information We Process

The App focuses on **gameplay and match data**, not on building personal profiles.

Depending on how you interact with the App, we may process the following categories of information:

### 2.1 Overwolf / Game Events Information

- **Game Events / GEP data** (provided by Overwolf Game Events Provider for Deadlock)  
  - Used to detect match state, players, heroes, and statistics necessary for the overlay.
  - Not used to track you outside of the App.

- **Overwolf app context** (for example, window size or overlay state)  
  - Used only to size and position the overlay correctly.

The App does **not** have access to your Overwolf password, payment details, or private messages.

### 2.2 Deadlock Match Data

The App may process and transmit gameplay data, such as:

- In‑game player identifiers (for example, **Steam ID** or equivalent IDs embedded in Deadlock data).  
- In‑game player names.  
- Team and hero identifiers (team side, hero IDs, icons).  
- Match statistics:
  - Kills, deaths, assists;  
  - Souls, damage, healing;  
  - Net worth, last hits/denies;  
  - Items and upgrades (IDs, images, costs, descriptions).

This data is processed **only to render the live overlay** and to support match ingestion services.

### 2.3 Local File Scanning (Steam httpcache)

If enabled in settings, the App can scan your **local Steam httpcache folder** to extract match “salt” identifiers used for match ingestion.  
This scanning:

- Reads local httpcache files on your machine (path configurable in settings).  
- Extracts only replay / match identifiers.  
- Sends extracted identifiers to a backend ingestion endpoint.

The App does **not** upload the full content of your httpcache files, only the minimal extracted identifiers needed for match ingestion.

### 2.4 Debug and Technical Information

For stability and diagnostics, the App may process:

- Connection or request state (success/failure).  
- Event names and timestamps (for example, “match started”, “match ended”).  
- Non‑identifying logs related to overlay lifecycle or ingestion status.

---

## 3. How We Use the Information

We use the information described above **only** for the following purposes:

- **Real‑time overlay rendering**  
  - To display heroes, items, and statistics for the current match.  
  - To separate teams and show player data.

- **Match ingestion**  
  - To submit match identifiers to backend services for processing.

- **Stability and diagnostics**  
  - To detect connection issues or failures.  
  - To reset overlay state when a match ends.

We do **not**:

- Use this data for advertising or behavioral tracking.  
- Combine App data with third‑party datasets for profiling.  
- Sell user or player data.

---

## 4. Data Storage and Retention

The App is designed primarily for **ephemeral, in‑memory processing**:

- Match data and player state are held in memory while a match is active.  
- When a match ends, the overlay clears its internal state and waits for the next one.  
- Any server‑side logs, if present, are kept only as needed for stability, debugging, and abuse prevention.

We do **not** intentionally maintain a long‑term, queryable history of every player’s match statistics via the App.

---

## 5. Cookies and Similar Technologies

The App itself:

- Does **not** set browser cookies (as it runs inside Overwolf).  
- Does **not** use browser fingerprinting to track users across sites.

Third‑party services used by Overwolf (such as ads or analytics) may use their own cookies or similar technologies, as described in their privacy policies. Those are outside the control of this App.

---

## 6. Data Sharing and Disclosure

We do **not** sell or rent your personal data.

Information may be shared in the following limited ways:

- **With Overwolf**  
  - Overwolf provides the app runtime and game events, and may process app traffic as part of its platform services.

- **With infrastructure and hosting providers**  
  - Backend services (for example, Statlock servers or match ingestion endpoints) may process match identifiers and basic connection metadata as part of delivering the service.

- **Legal requirements**  
  - If required by law, regulation, or a valid legal process, we may disclose certain information to comply with such obligations.

We do not otherwise disclose personal data to third parties for marketing or unrelated purposes.

---

## 7. Security

We use **reasonable technical and organizational measures** to protect the data processed by the App, including:

- HTTPS/TLS for network communication where supported.  
- Minimizing the amount of data stored and the duration of retention.  
- Limiting local file scanning to user‑configured paths.

However, no system is completely secure. We cannot guarantee absolute security of information transmitted over the internet or stored on servers.

---

## 8. Children’s Privacy

This App is intended for use on Overwolf and Deadlock, which have their own age requirements and policies. We do not knowingly collect personal information directly from children.

If you believe that we may have inadvertently processed personal information of a child in a manner inconsistent with applicable law, please contact us so we can review and address the situation.

---

## 9. International Users

Servers and infrastructure used by the App and backend may be located in different countries.  
By using the App, you understand that your information may be processed in countries that may have data protection laws different from those in your country of residence.

We strive to handle data in a way that is consistent with common privacy principles (data minimization, security, and limited purpose).

---

## 10. Your Choices and Controls

You can control your interaction with the App in several ways:

- **Players**  
  - You can disable or uninstall the App at any time from Overwolf.  
  - You can disable the httpcache scan feature in settings.

If you have specific privacy concerns or requests about the data handled by the App, you may contact the author (see Section 12).

---

## 11. Changes to this Privacy Policy

We may update this Privacy Policy from time to time. When we do, we will update the “Effective date” at the top of this document.

Material changes will generally apply going forward and will not retroactively change how previously collected data was used, except as required by law.

By continuing to use the App after changes become effective, you accept the updated Privacy Policy. If you do not agree, you should stop using the App.

---

## 12. Contact

If you have questions, feedback, or requests regarding this Privacy Policy or the App, you can contact the author:

- **Author:** 14yearsold
- **Discord server:** https://discord.com/eb8ZjdPY3x
