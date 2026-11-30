Project Documentation & Deployment Guide

Digaf Dire Dawa Daily Credit & Escalation Hub
Motto: "Access Beyond Limit" Branch: Dire Dawa Branch, Digaf Microfinance Institution Lead & System Admin: Dereje Solomon, Senior Loan Officer & Admin Contact: +251938666679 | derudreams@gmail.com

Overview
The Digaf Dire Dawa Daily Credit & Escalation Hub is a mobile-first, offline-capable Progressive Web App (PWA) designed to streamline daily credit operations, field verification, overdue risk tracking, and executive reporting across a strict 4-tier reporting chain.

Built with Digaf Microfinance's light-dark violet and white visual identity, the application enforces strict workspace isolation for Junior Loan Officers, works out-of-the-box with local browser persistence (localStorage), and supports optional real-time cloud synchronization via Firebase Realtime Database.

Key Features
1. Strict Role-Based Access Control (RBAC) & Junior Isolation
Role-Isolated Sign-In Gate: Users sign in with their assigned staff account and PIN. When signed in as a Junior Loan Officer, higher-tier escalation panels, branch-wide rollups, other officers' entries, the Admin GPS fleet monitor, and audit logs are completely excluded from the interface.
Tier 1 — Junior Loan Officers (Dire Dawa): Log daily field visits and credit applications across Minda 30, Demoz Salary Advance, Muya / SME, and ዱቤ በድጋፍ (BNPL), perform personal GPS check-ins, use the eligibility & fee helper, and view only their own assigned watchlist and submitted entries.
Tier 2 — Senior Loan Officer & Admin (Dereje Solomon): Reviews and verifies all Dire Dawa junior entries, monitors branch-wide overdue watchlists, configures Dire Dawa geofence/GPS policies, consolidates the daily report, and escalates to the Branch Manager.
Tier 3 — Dire Dawa Branch Manager: Reviews the consolidated daily report, appends branch leadership remarks, and forwards the package to Head Office.
Tier 4 — Operational CEO (Addis Ababa): Executive dashboard displaying escalated daily branch reports, volume summaries, and risk flags.
2. Default Branch Testing Accounts & PINs
Role / Tier

Account ID

Staff / Territory

Default PIN

Tier 1 (Junior LO)

JLO-01

Dawit Tadesse (Sabian / Railway Zone)

1111

Tier 1 (Junior LO)

JLO-02

Hana Bekele (Kezira / Megala Zone)

2222

Tier 1 (Junior LO)

JLO-03

Samuel Girma (Legehare / Industrial Zone)

3333

Tier 1 (Custom JLO)

JLO-CUSTOM

Custom Junior Loan Officer Profile

1234

Tier 2 (Senior LO & Admin)

SENIOR-ADMIN

Dereje Solomon (All Dire Dawa Zones)

2026

Tier 3 (Branch Manager)

BRANCH-MGR

Dire Dawa Branch Manager

3030

Tier 4 (Operational CEO)

OPS-CEO

Operational CEO (Addis Ababa HQ)

4040

3. Admin-Only GPS & Dire Dawa Geofence Control
Geofence Monitoring: Anchored to Dire Dawa (9.5911° N, 41.8661° E) with configurable radius (default 25 km) and GPS accuracy thresholds (default ±150m).
Haversine Distance Evaluation: Automatically calculates distance from the branch center and flags check-ins as Inside Geofence or Outside Geofence.
Officer Pings: Allows the Admin to trigger single or batch GPS check-in pings for active field officers.
4. Product Eligibility & Overdue Risk Tools
Indicative Credit Sizing: Quick calculator for Minda 30 (1/3 gross salary up to 10,000 ETB), Demoz Salary Advance (up to 5x gross salary up to 150,000 ETB), Muya / SME, and ዱቤ በድጋፍ (BNPL).
Overdue & Risk Follow-Up Tracker: Tracks Overdue, Due Soon, and On Track accounts by Dire Dawa kebele/zone with one-click loading into the daily log.
Repository Structure
digaf-dire-dawa-hub/
├── index.html      # Complete single-file PWA (UI, RBAC sign-in gate, JLO isolation, GPS engine)
├── manifest.json   # Standalone PWA manifest, violet/white theme colors, icons, and shortcuts
└── README.md       # Deployment, configuration, and staff onboarding guide

Deployment Guide (GitHub Pages / Static HTTPS Host)
Create a Repository:
Sign in to GitHub and create a new repository (e.g., digaf-dire-dawa-hub).
Add Files to Root:
Create index.html, manifest.json, and README.md in the root of your repository.
Mobile Browser Tip: If pasting index.html from a phone browser, switch Chrome to Desktop site or paste the HTML in 2–3 smaller chunks so the mobile keyboard buffer does not lag.
Enable HTTPS Hosting:
Open Settings → Pages.
Under Build and deployment, select Deploy from a branch, choose main and / (root), and click Save.
Once published, open your live https://<username>.github.io/<repo-name>/ link.
Firebase Realtime Database Setup (Optional Cloud Sync)
By default, data is saved locally on the device (localStorage). To enable multi-device synchronization across Junior Loan Officers, the Branch Manager, and the Operational CEO:

Create a project in the Firebase Console.
Enable Authentication and Realtime Database with strict server-side Security Rules matching staff roles.
Sign in as Senior LO & Admin (SENIOR-ADMIN), open 3. Audit Log & Sync, paste your Firebase Realtime Database URL (e.g., https://your-project-default-rtdb.firebaseio.com), and click Save & Sync.
Staff Mobile Installation (PWA)
Open the hosted https:// link in Google Chrome on Android (or Chrome/Edge on Desktop).
Tap the three-dot menu (⋮) → Install app or Add to Home screen and confirm.
Launch Digaf DD Hub from your home screen in standalone mode.
Compliance & Operational Notes
Workplace Location Notice: Ensure Junior Loan Officers receive and acknowledge the branch location-monitoring notice prior to field rollout. GPS capture occurs during active app submissions and check-ins rather than covert background tracking.
Data Confidentiality: Share the hosted URL only with authorized Digaf Microfinance staff. Always use Lock or Switch User / Sign Out when stepping away from a shared device.
