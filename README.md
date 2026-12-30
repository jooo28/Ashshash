<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/logo-dark.svg">
  <img src="public/logo.svg" alt="আশ্বাস · Ashshash" width="380">
</picture>

### Every payment, trusted.

**One shared ledger and a Bangla digital passbook for microloan repayments in Bangladesh.**<br>
Wallet or cash, confirmed by the borrower and visible to everyone accountable for it.

![Aethermind 2026](https://img.shields.io/badge/Aethermind_2026-Track_2.4_FinTech-2d487f)
![UN SDG 8.10](https://img.shields.io/badge/UN_SDG-8.10-a21942)
![Status](https://img.shields.io/badge/status-Round_1_prototype-b84e2d)
![React 19](https://img.shields.io/badge/React-19-20232a?logo=react)
![Vite 8](https://img.shields.io/badge/Vite-8-646cff?logo=vite&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-2f7d4f)](LICENSE)

**[Live demo](https://aethermind-hackathon-ashshash.vercel.app)** ·
**[Pitch video](https://youtu.be/ZqFxM4jRYGo)** ·
**[Pitch deck](pitch/ashshash-pitch-deck.pdf)** ·
**[Project documentation](PROJECT_DOCUMENTATION.pdf)**

</div>

---

Amina owes ৳500 this week. She pays ৳300 from her mobile wallet and hands ৳200 in cash to her field officer. The field sheet, her paper passbook and the branch register can now tell three different stories, and if one of them is wrong, she has little way to prove that she paid.

**Ashshash** (আশ্বাস, "assurance") puts both payments on one installment, in one ledger. Amina confirms the cash amount herself, both receipts appear in her Bangla passbook, and the branch and head office see the same figures.

> [!IMPORTANT]
> This is a frontend-only Round 1 prototype. The workflows run in your browser, but **all people and payments are fictional, and the wallet, SMS and AI signals are simulated**. See [Implementation status](#implementation-status).

## Contents

- [The problem](#the-problem)
- [Our solution](#our-solution)
- [Why it matters](#why-it-matters)
- [Key features](#key-features)
- [Roles and workspaces](#roles-and-workspaces)
- [Try the demo](#try-the-demo)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Run locally](#run-locally)
- [Implementation status](#implementation-status)
- [Roadmap](#roadmap)
- [Competition](#competition)
- [Our Team — JnU_Noobs](#our-team--jnu_noobs)
- [AI tools and acknowledgements](#ai-tools-and-acknowledgements)
- [License](#license)

## The problem

Bangladesh has about **3.23 crore (32.3 million) microloan borrowers, roughly 91% of them women** (Microcredit Regulatory Authority data, June 2024, reported by Prothom Alo and cited in our [pitch deck](pitch/ashshash-pitch-deck.pdf)). At many small and mid-sized NGO branches, weekly collection still depends on paper.

| What goes wrong | Who it hurts |
|---|---|
| The same payment is copied by hand into a field sheet, a passbook and a branch register | Borrowers, when one copy is wrong; staff, who spend evenings finding the mismatch |
| Wallet payments and cash are tracked separately | Borrowers asked to pay again; officers visiting people who have already paid |
| Cash handed to the branch does not match the field sheet | Officers and managers, who must separate a staff shortage from an unpaid installment |
| Late and partial payments are scattered across sheets | Borrowers who needed help earlier; branches that see the risk only at default |

Existing options leave a gap. Paper and spreadsheets cost little but are hard to verify. Larger platforms, by our assessment in the [project documentation](PROJECT_DOCUMENTATION.pdf), are mainly built for larger institutions or cover only the digital payment channel. We designed Ashshash for the local branch that handles **cash and wallet payments together**.

## Our solution

```mermaid
flowchart LR
    A["Borrower<br/>pays by wallet or cash"] --> B["Borrower confirms<br/>the exact cash amount"]
    A -->|wallet| C["One shared ledger<br/>and digital passbook"]
    B --> C
    C --> D["Branch counts cash<br/>and closes the day"]
    D --> E["Head office reviews<br/>every branch"]
    D -.->|shortage| F["Staff review<br/>borrower receipt stays valid"]
    F -.-> E
```

Three ideas set it apart:

1. **The borrower confirms the cash.** An officer's entry stays a draft until the borrower agrees to the exact amount in the app, with a one-time code, or with branch assistance.
2. **A branch shortage is never the borrower's debt.** If the officer hands over ৳180 of an expected ৳200, the ৳20 gap becomes a staff case. The borrower's receipt stays valid.
3. **Corrections leave a trail.** A wrong entry is reversed by a linked entry that a second person approves. The original stays visible.

## Why it matters

We built Ashshash because a small record-keeping error can cost a low-income borrower money, dignity and trust.

- **Borrowers** would hold their own proof of payment in Bangla, and could ask for a private callback instead of discussing hardship in front of the *shomiti* (borrower group).
- **Field officers** would see who has already paid and keep recording when the network drops.
- **Branch managers** would compare expected and counted cash in one place at day's end.
- **NGO administrators** would see open shortages and portfolio risk across branches without merging spreadsheets.

Basic-phone SMS confirmation and Bangla labels matter because an inclusive system cannot assume a smartphone or English literacy.

**UN SDG 8.10** calls for strengthening "the capacity of domestic financial institutions to encourage and expand access to banking, insurance and financial services for all." Ashshash aims to contribute by making local NGO branches cheaper to run and easier to trust. This is intended impact: it has not been piloted. A first pilot would measure the time from collection to verified receipt, and the staff time needed to reconcile a day's cash.

## Key features

All of these work in the prototype on fictional data, within the limits listed under [Implementation status](#implementation-status).

| Area | What you can do |
|---|---|
| **Repayment and passbook** | Pay an installment in full or in part, preview pending and failed wallet attempts, and view the schedule and dated receipts |
| **Borrower-confirmed cash** | Confirm by app, one-time code or assisted path. Wrong and expired codes are rejected, and changing the amount cancels the old code |
| **Duplicate protection** | Retrying a posted payment returns the original receipt instead of crediting it twice |
| **Offline outbox** | Queue drafts while "offline", then sync. If a wallet payment settled the installment first, the cash goes to branch review |
| **Collection and follow-up** | Work from a *shomiti* sheet and a visit list ranked by days late, missed promises and callbacks, with reasons shown |
| **Cash handover and day close** | Record several physical counts, see shortages or excess, and save a dated close. Later changes attach as linked adjustments |
| **Disputes and private help** | Report a wrong payment, request a callback or ask for a new schedule. Disputed accounts leave the automatic collection queue |
| **Maker-checker approval** | Reversals and reschedules need a different authorised person. Self-approval is blocked |
| **Head-office oversight** | Compare branches, assign exceptions, manage branches and managers, and set follow-up rules that branches may override |
| **PAR30 and exports** | View the share of principal in loans more than 30 days overdue, and download real `.xlsx` and `.csv` files |
| **Audit history** | See who changed what, when and why, with previous and new values |
| **Bangla first** | Switch between Bangla, bilingual and English. Light and dark themes, phone and desktop layouts |

<sub>The full specification is in [FEATURES_AND_PROBLEMS.pdf](FEATURES_AND_PROBLEMS.pdf). It describes the wider product vision, including features beyond this prototype.</sub>

## Roles and workspaces

Everyone uses one sign-in page and lands in a workspace scoped to their role.

| Role | Workspace | Main tasks |
|---|---|---|
| **Borrower** | Installment, Passbook, Help | Pay, confirm cash, keep receipts, raise a dispute |
| **Field officer** | Collections, Outbox, Follow-up, Shift | Record cash, sync drafts, prioritise visits |
| **Branch manager** | Overview, Handover, Exceptions, Approvals, PAR30, Data & rules | Count cash, close the day, resolve cases |
| **NGO administrator** | Overview, Branches, Staff, Rules, Exceptions, Reports, Audit | Oversee branches, assign cases, export reports |

## Try the demo

<div align="center">

[![Watch the Ashshash pitch video](pitch/ashshash-youtube-thumbnail.jpg)](https://youtu.be/ZqFxM4jRYGo)

<sub>Watch the pitch on <a href="https://youtu.be/ZqFxM4jRYGo">YouTube</a> or <a href="pitch/ashshash-pitch-video.mp4">open the MP4</a> (3:14).</sub>

</div>

**Quickest route:** open the [live demo](https://aethermind-hackathon-ashshash.vercel.app) and choose one of the four guided stories. Each walks you through the app as that person.

**To explore yourself,** use these public demo accounts. They are fictional and protect nothing.

| Role | Name | User ID | Passcode |
|---|---|---|---|
| Borrower (৳500 due) | Amina Akter | `MF-1042` | `amina1042` |
| Borrower (paid in full) | Salma Begum | `MF-1048` | `salma1048` |
| Borrower (disputed entry) | Rina Das | `MF-1055` | `rina1055` |
| Borrower (overdue) | Nasima Begum | `MF-1061` | `nasima1061` |
| Field officer | Jamal Hossain | `FO-201` | `officer201` |
| Branch manager, Central | Farhana Rahman | `BM-101` | `branch101` |
| Second approver, Central | Rafiqul Islam | `BM-102` | `checker102` |
| Branch manager, River | Mahmudul Hasan | `BM-201` | `river201` |
| NGO administrator | Dr. Sabina Yasmin | `NGO-001` | `ngo001` |

<details>
<summary><b>Five-step walkthrough: follow one ৳500 installment</b></summary>

<br>

Start from the **Before repayment** scenario. You can return to it with **Reset Demo**.

1. **Amina pays by wallet** (`MF-1042`). Pay ৳300 digitally. Receipt `W-J6MT` appears and ৳200 remains.
2. **Jamal records cash** (`FO-201`). Enter ৳200 for Amina. The code `1111` is rejected and `4829` posts receipt `C-K7Q4`. Her balance is now ৳0.
3. **Farhana counts the cash** (`BM-101`). Record ৳180 against the expected ৳200. A ৳20 shortage opens, and Amina's receipt stays valid.
4. **Head office steps in** (`NGO-001`). Both branches total ৳1,600 in confirmed repayments and ৳580 in counted cash. Assign the shortage to Central Branch.
5. **The branch resolves it** (`BM-101`, then `NGO-001`). Record the missing ৳20 and close the day. Counted cash becomes ৳600, repayments stay at ৳1,600, and head office acknowledges the case.

**Also worth trying:** as `BM-101`, propose reversing Rina's ৳150 entry `W-R4PL`, try to approve it yourself, then approve it as `BM-102`.

</details>

## Architecture

### Round 1 prototype

There is no backend. Every screen reads the same browser ledger, and each action passes through one update function that applies the rules and writes an audit entry for financial and administrative changes.

```mermaid
flowchart TB
    subgraph UI["React interface"]
        direction LR
        S["Landing, sign-in<br/>and guided stories"]
        B["Borrower"]
        O["Field officer"]
        M["Branch manager"]
        N["NGO administrator"]
    end
    UI -->|"dispatch(action)"| R["update()<br/>ledger rules and audit entries<br/>src/demo.js"]
    R --> L[("Demo ledger<br/>localStorage")]
    L -->|"useSyncExternalStore"| UI
    M --> X["Excel and CSV builder<br/>src/export.js"]
    N --> X
```

- **Consistent totals:** borrower, branch and head-office figures are calculated from the same transactions.
- **Multiple tabs:** the browser's Web Locks API, where available, queues writes, and storage events refresh other tabs.
- **Safe stories:** guided stories run on a private in-memory ledger, so they do not alter your saved demo.

<details>
<summary><b>Project structure</b></summary>

```text
├── src/
│   ├── demo.js          Demo data, ledger rules, PAR30, sessions
│   ├── App.jsx          App shell, routing, role navigation
│   ├── landing.jsx      Home page and sign-in
│   ├── borrower.jsx     Borrower workspace
│   ├── officer.jsx      Field officer workspace
│   ├── manager.jsx      Branch manager workspace
│   ├── ngoAdmin.jsx     NGO administrator workspace
│   ├── dialogs.jsx      Forms, drawers, receipts, confirmations
│   ├── export.js        Excel/CSV builder and import validation
│   ├── i18n.js          Bangla and English text, digits, status labels
│   └── story/           Guided role stories
├── public/              Logos and self-hosted fonts
├── pitch/               Pitch deck, video and thumbnail
└── verification/        Comparison captures of an early design
```

</details>

### Proposed production design

```mermaid
flowchart LR
    W["Web app"] --> API["Java Spring Boot API"]
    API --> DB[("PostgreSQL ledger")]
    API --> SMS["SMS gateway"]
    API --> PAY["Mobile wallet"]
    API --> ML["Python risk service<br/>advisory only"]
```

None of this is built. It follows our pitch deck; the earlier project documentation proposed Next.js and Supabase instead.

## Technology stack

| Layer | Technology |
|---|---|
| Interface | React 19, plain CSS |
| Build | Vite 8 |
| Motion | GSAP 3, with reduced-motion support |
| State | A JavaScript store in `localStorage`, with Web Locks |
| Reports | `.xlsx` and `.csv` builder written for this project, with no spreadsheet library |
| Fonts | Noto Sans Bengali and Urbanist, self-hosted |

The app code calls no outside APIs.

## Run locally

**You need** [Node.js](https://nodejs.org) 20.19+ or 22.12+, with npm. No environment variables, database or API keys are required.

```bash
git clone https://github.com/Alphabtt/Aethermind-Hackathon-Ashshash.git
cd Aethermind-Hackathon-Ashshash
npm ci
npm run dev
```

Open **http://127.0.0.1:5174/**.

To build and preview the production version at **http://127.0.0.1:4174/**:

```bash
npm run build
npm run preview
```

If Windows PowerShell blocks `npm`, use `npm.cmd` instead. Both ports are fixed, so free them first if they are in use.

## Implementation status

| Working in the browser | Simulated for the demo | Not built yet |
|---|---|---|
| Shared ledger, balances and receipts | Sign-in and access control: demo passcodes, checked only in the browser | Backend, database and secure authentication |
| Cash drafts, confirmation and duplicate protection | Mobile wallet: no money moves | Payment gateway |
| Handover counts, day close and adjustments | Bangla SMS, shown on screen only | SMS delivery and scheduled reminders |
| Disputes, promises, approvals and audit entries | Offline mode: a switch, not network detection | Installable app that works without a connection |
| PAR30 calculated from the demo loans | Staff email invitations | Trained and validated AI model |
| Excel and CSV downloads | AI risk flag: prewritten text for fictional borrowers | Loan applications (a disabled sample form is shown) |

Some smaller limits are easy to miss:

- **QR codes** are illustrative and cannot be scanned. Officers look members up by typing a code.
- **Excel import** validates a built-in sample list. You cannot upload your own file yet.
- **Past days in the branch activity chart** are generated sample data; only the current day comes from the ledger.
- **Branch export** covers current borrower records. Its date range labels the file but does not filter the rows.
- **Payments** apply to the current installment. Allocation across several overdue installments is planned.

### The planned AI risk model

**No model has been trained.** The plan is a calibrated logistic regression that flags repeat loans for closer human review. It would show "insufficient history" for first-time borrowers, and staff would make every decision.

The proposed training data is the public replication package for a study of BRAC borrowers in Bangladesh ([Zenodo, DOI 10.5281/zenodo.8319584](https://doi.org/10.5281/zenodo.8319584), listed as CC BY 4.0). Those loans were repaid monthly, so the model would need checking against a partner NGO's own weekly records before any pilot.

> Battaglia, M., Gulesci, S. & Madestam, A. (2024). *Repayment Flexibility and Risk Taking: Experimental Evidence from Credit Contracts.* The Review of Economic Studies, 91(5), 2635–2675. [Study summary](https://povertyactionlab.org/evaluation/repayment-flexibility-and-risk-taking-experimental-evidence-credit-contracts-bangladesh) · [Working paper](https://repec.cepr.org/repec/cpr/ceprdp/DP13329.pdf)

## Roadmap

These are possible next steps, not scheduled commitments.

1. **Build the foundation:** API, PostgreSQL ledger, secure sign-in and server-side permissions.
2. **Connect real services:** mobile wallet, Bangla SMS, scannable QR codes and true offline storage.
3. **Validate the risk model:** compare it with a simple rule and report precision, recall, PR-AUC and calibration.
4. **Pilot with one NGO branch:** measure receipt time and reconciliation time, and test our proposed price of ৳1,200 per branch per month, with no fee for borrowers.
5. **Expand carefully:** more branches, then *somobay shomitis* and community cooperatives.

## Competition

Ashshash was our submission to **Aethermind 2026 — National Innovation Challenge**, organised by the **BRAC University Computer Club**.

| Detail | Our entry |
|---|---|
| **Team** | JnU_Noobs |
| **Category** | FinTech and Financial Inclusion |
| **Track** | 2.4, Paper-Based Micro-Loan Collection and High Default Risk |
| **Round** | Preliminary Round (Round 1) |
| **SDG target** | 8.10 |
| **Outcome** | Submitted to Round 1; not selected for the finals |

This repository preserves that submission and what we learned while building it.

## Our Team — JnU_Noobs

<div align="center">

| Sarkar Sadman Ragib Mugdho | Joyanonda Gosh | Md. Arifur Rahman | Sajib Al Hasan |
|:---:|:---:|:---:|:---:|
| Team member | Team member | Team member | Team member |

</div>

Ashshash is the shared work of four people. **All four members contributed equally, and the team had no designated leader.**

GitHub's contributor graph does not show this. Code was pushed through only some members' accounts, so commit counts and author names reflect who uploaded the work, not who did it. The equal contribution stated here is reported by the team.

## AI tools and acknowledgements

As the Aethermind rulebook requires, we disclose the AI tools used:

| Tool | Used for |
|---|---|
| **OpenAI Codex** | Helped build the original Round 1 mockup: the four workspaces, demo ledger and dialogs |
| **Claude Code (Anthropic)** | Helped with the guided stories, home page, layout fixes, Bangla and English captions, pitch deck, video animation code and documentation, including this README |
| **Kokoro TTS** | Generated the pitch video's English voiceover |
| **Azure AI Speech** | Checked the voiceover against the script |

We also thank the makers of [React](https://react.dev) and [Vite](https://vite.dev) (MIT), [GSAP](https://gsap.com) (GreenSock standard no-charge license), and Noto Sans Bengali and Urbanist (SIL Open Font License, [included with the fonts](public/fonts)).

## License

Released under the [MIT License](LICENSE). Third-party libraries and fonts keep their own licences.

<div align="center">
<br>
<img src="public/mark.svg" alt="" width="44">
<br>
<sub><b>আশ্বাস · Ashshash</b> — built by JnU_Noobs in Bangladesh</sub>
</div>
