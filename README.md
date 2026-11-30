<div align="center">
  <img src="public/brand/logo-full.svg" alt="Internyra" width="260" />

  # Internyra

  **Check the internship before you share anything.**

  A student-focused web application for examining internship links and recruiter messages, understanding potential warning signs, and reviewing evidence before paying money or sharing sensitive information.

  <p>
    <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16.4.2-000000?logo=nextdotjs&logoColor=white" />
    <img alt="React" src="https://img.shields.io/badge/React-19.3-149ECA?logo=react&logoColor=white" />
    <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" />
    <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white" />
    <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Auth_%26_Firestore-FFCA28?logo=firebase&logoColor=black" />
  </p>
</div>

---

## Overview

Internship scams can involve advance-fee requests, suspicious recruiter messages, lookalike domains, requests for identity or banking details, and pressure to move conversations to unofficial channels. Internyra helps students inspect the information they have received and understand what can—and cannot—be established from the available evidence.

A student can submit an internship URL or paste a recruiter message. Internyra combines a **deterministic verification engine**, controlled public-page retrieval for link submissions, and **optional AI-assisted research**. The resulting report separates observations, risk signals, source-backed facts, assessment, confidence, and coverage.

> **Important:** Internyra is an investigation aid, not a certification service. It does not guarantee that an opportunity is genuine or fraudulent. A result with no detected warning signs is not proof that an offer is safe.

## Application Screenshots

The following screenshots are taken from the project's Software Requirements Specification and show the application interface documented for this release.

### 1. Landing page

The landing page introduces Internyra and lets visitors start by submitting an internship link or recruiter message.

![Internyra landing page](docs/screenshots/01-landing-page.webp)

### 2. Forensic workflow

An overview of the checks and evidence layers used when examining an opportunity.

![Internyra forensic workflow](docs/screenshots/02-forensic-workflow.webp)

### 3. How it works

The three-step user journey: submit an opportunity, examine available evidence, and review the report.

![How Internyra works](docs/screenshots/03-how-it-works.webp)

### 4. Authentication

The authentication interface supports Google sign-in and email/password account access.

![Internyra authentication modal](docs/screenshots/04-authentication.webp)

### 5. Student dashboard

The private workspace presents inspection totals, status summaries, and recent inspection history.

![Internyra student dashboard](docs/screenshots/05-student-dashboard.webp)

### 6. Account settings and PWA

The settings screen includes account information and the option to install Internyra as a Progressive Web App where supported.

![Internyra account settings](docs/screenshots/06-account-settings.webp)

### 7. Privacy controls and account deletion

The settings area explains data handling and provides an account-deletion control.

![Internyra privacy and account deletion settings](docs/screenshots/07-privacy-and-deletion.webp)

---

## Key Features

- **Internship link and message submission** — inspect a URL or paste recruiter communication for analysis.
- **Visitor-to-account continuation** — a pending visitor submission can be continued after sign-up or sign-in without entering it again.
- **Authentication** — Firebase Authentication with Google and email/password sign-in, account creation, and password recovery.
- **Deterministic verification** — versioned TypeScript rules examine URL structure, hostname patterns, and message content.
- **Safe page retrieval** — link research uses a server-side fetch guard designed to reduce SSRF risks.
- **AI-assisted research** — Google Gemini is the preferred provider, with a controlled OpenAI fallback for eligible provider failures. AI processing is controlled by a server-side feature switch and is disabled by default in the supplied environment template.
- **Evidence-oriented reports** — findings are presented with supporting evidence, source references, assessment, and coverage information.
- **Private report history** — signed-in users can view and delete their own inspections.
- **Account and data deletion** — users can request deletion of their account and associated application records.
- **Administrator workspace** — a single authorised administrator can access operational data and audit information.
- **Progressive Web App support** — install guidance and an offline fallback are included for supported browsers.

## How It Works

```mermaid
flowchart TD
    A[Student submits an internship URL or recruiter message] --> B[Pending request is saved]
    B --> C[Student signs up or signs in]
    C --> D[Server verifies identity and claims the request]
    D --> E[Inspection is queued]
    E --> F[Deterministic verification engine]
    F --> G{URL provided?}
    G -- Yes --> H[SSRF-hardened public-page retrieval]
    G -- No --> I[Use submitted message and local observations]
    H --> J[Optional AI-assisted research]
    I --> J
    J --> K[Validate research output and source evidence]
    K --> L[Save report in the user's Firestore records]
    L --> M[Student reviews findings, assessment and coverage]
```

1. **Submit:** A visitor submits a URL or recruiter message. The request is saved as pending authentication; analysis does not begin until the request is associated with a signed-in user.
2. **Authenticate:** The visitor signs up or signs in. The server verifies Firebase identity and safely associates the pending request with the account.
3. **Inspect:** The deterministic engine evaluates available URL and message signals. For link submissions, the research pipeline can retrieve public page text through the server-side fetch guard.
4. **Research:** When AI inspections are enabled and a provider is configured, Gemini is tried first where available. OpenAI can be used as a controlled fallback for eligible provider-side failures. Research output is schema-validated and unsupported facts are not retained as verified evidence.
5. **Review:** The report is stored in the user's private Firestore inspection history and can be opened again from the dashboard.

## Assessment Categories

Internyra uses qualitative categories rather than an uncalibrated numerical trust score.

| Assessment | Meaning |
|---|---|
| `HIGH_RISK` | High-severity warning signals were detected, such as a request for an advance payment. |
| `NEEDS_REVIEW` | Medium-severity signals or multiple lower-severity signals need closer examination. |
| `LOWER_CONCERN` | Available official confirmation supports the opportunity and no higher-severity signal overrides it. This is not a guarantee of safety. |
| `INSUFFICIENT_DATA` | The available information is not enough to make a meaningful assessment. |

## Technology Stack

| Area | Technology | Responsibility |
|---|---|---|
| Framework | Next.js 16.4.2 (App Router) | Web application, server components, route handlers, and application routing |
| UI | React 19.3.0 | Interactive user interface |
| Language | TypeScript 5 | Typed application and server logic |
| Styling | Tailwind CSS 4 | Responsive interface styling |
| 3D visuals | Three.js 0.186 | Evidence Lens visual experience |
| Authentication | Firebase Authentication | Anonymous, Google, and email/password identity flows |
| Database | Cloud Firestore | User profiles, inspections, jobs, usage events, and audit records |
| Server SDK | Firebase Admin SDK | Server-side identity verification and privileged Firestore access |
| Cache and coordination | Upstash Redis | Optional caching, rate limiting, and distributed locks |
| AI research | Google Gemini, OpenAI fallback | Optional company and opportunity research |
| Validation | Zod 4 | Request and AI response schema validation |
| HTTP retrieval | Undici 8 | Controlled server-side page retrieval |
| Unit testing | Vitest 5 | Unit and route-level tests |

| Browser testing | Playwright 1.64 | End-to-end and browser workflow tests |
| Hosting | Firebase App Hosting | Managed application deployment |

## Project Structure

```text
Internyra/
├── public/
│   ├── brand/                 # Logos, icons, and brand assets
│   ├── images/internyra/      # Optimised product imagery
│   ├── manifest.json          # PWA manifest
│   ├── sw.js                  # Service worker
│   └── offline.html           # Offline fallback page
├── docs/
│   ├── screenshots/           # README application screenshots
│   ├── ARCHITECTURE.md        # Data model and security boundaries
│   ├── DEPLOYMENT.md          # Firebase setup and deployment guide
│   └── verification-engine.md # Deterministic engine notes
├── src/
│   ├── app/                   # Pages, layouts, and API route handlers
│   ├── components/            # UI, auth, report, web, and 3D components
│   ├── lib/
│   │   ├── auth/              # Pending request claiming and redirects
│   │   ├── cache/             # Redis cache and lock helpers
│   │   ├── engine/            # Deterministic verification rules
│   │   ├── firebase/          # Firebase client and admin setup
│   │   ├── pipeline/          # Inspection orchestration
│   │   ├── research/          # AI providers, prompts, and evidence validation
│   │   ├── security/          # Safe fetch and IP validation
│   │   ├── server/            # Server-side request guards
│   │   └── store/             # Firestore persistence layer
│   └── types/                 # Shared TypeScript types
├── tests/
│   ├── e2e/                   # Playwright browser tests
│   ├── rules/                 # Firestore rules tests
│   └── unit/                  # Vitest unit and route tests
├── scripts/                   # Admin and service smoke-test scripts
├── .env.example               # Environment variable template
└── package.json
```

## Getting Started

### Prerequisites

- Node.js **20.9.0 or newer**
- npm
- A Firebase project with Authentication and Cloud Firestore configured
- Java installed if you plan to run Firebase Emulator-based tests
- Optional: Upstash Redis and AI provider credentials for the corresponding services

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Internyra
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a local environment file from the example:

**macOS / Linux**

```bash
cp .env.example .env.local
```

**Windows PowerShell**

```powershell
Copy-Item .env.example .env.local
```

Add your Firebase web configuration to `.env.local`:

```env
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
```

For local Firebase Admin access, use Application Default Credentials (for example, `gcloud auth application-default login`) or configure the server-only credentials described in `.env.example` and `docs/DEPLOYMENT.md`.

AI and Redis settings are optional for local setup. The example file deliberately keeps `AI_INSPECTIONS_ENABLED=false`. To enable AI inspections, configure the provider key(s), run the AI smoke test, and only then set the server-side switch to `true`. Web search remains separately controlled by `AI_WEB_SEARCH_ENABLED`.

> Never commit `.env.local`, service-account JSON files, private keys, or API tokens. Never prefix server secrets with `NEXT_PUBLIC_`.

### 4. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server locally |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run TypeScript type checking |
| `npm test` | Run Vitest unit and route tests |
| `npm run test:rules` | Run Firestore Security Rules tests with the Firestore emulator |
| `npm run test:e2e` | Run Playwright end-to-end tests with Firebase Auth and Firestore emulators |
| `npm run smoke:ai` | Check configured AI provider connectivity (uses local environment values) |
| `npm run smoke:redis` | Check Upstash Redis connectivity, TTL, and lock operations |
| `ADMIN_EMAIL=... npm run admin:claim` | Grant the admin claim to the verified account matching the supplied email |

Emulator-based test commands require Java and may download Firebase emulators on the first run.

## Application Routes

| Route | Description |
|---|---|
| `/` | Public landing page and submission entry point |
| `/auth?mode=signup` | Authentication experience in sign-up mode |
| `/auth?mode=login` | Authentication experience in login mode |
| `/signup` | Sign-up route |
| `/login` | Login route |
| `/app` | Protected student dashboard and inspection history |
| `/app/verify` | Start a new inspection |
| `/app/reports/[caseId]` | View an inspection report and its status |
| `/app/settings` | Account, privacy, and deletion settings |
| `/app/admin` | Restricted administrator dashboard |
| `/privacy` | Privacy notice |
| `/terms` | Terms and investigation disclaimer |

### API Routes

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` / `GET` | `/api/inspections` | Create an inspection or list the signed-in user's inspections |
| `GET` / `DELETE` | `/api/inspections/[id]` | Retrieve or delete an individual inspection |
| `POST` | `/api/inspections/[id]/run` | Start or refresh an inspection run |
| `POST` | `/api/inspections/claim` | Claim a pending visitor inspection after authentication |
| `DELETE` | `/api/user/account` | Delete the current user's account and associated data |
| `GET` | `/api/admin/data` | Retrieve authorised administrator data |
| `GET` | `/api/status` | Return application service status |

## Security and Privacy Notes

- Firebase ID tokens are verified on the server before protected data is accessed.
- Inspection records are scoped to the authenticated user's UID.
- State-changing API requests use same-origin protections.
- Public-page retrieval is performed server-side through a fetch guard that validates destinations and blocks non-public IP targets.
- AI responses are schema-validated; facts are only retained as source-backed when their quotations can be matched to retrieved source text.
- Completed pasted-message content is removed from the stored submission; the record retains its length and a short hash for reference.
- Redis is an optional cache/coordination layer; Firestore remains the source of truth.
- Account and individual inspection deletion are available from the application.

For the detailed trust boundaries, Firestore structure, retention behaviour, and deployment configuration, see [Architecture](docs/ARCHITECTURE.md) and [Deployment](docs/DEPLOYMENT.md).

## Current Limitations

Internyra is designed to make available evidence easier to review, but it does not replace independent verification. The current release has known limitations:

- WHOIS/RDAP domain-registration-age checks, DNS checks, external threat-intelligence feeds, and official company-registry integrations are not connected.
- End-to-end PDF offer-letter analysis is not implemented.
- Community reporting and moderation are not implemented.
- AI research is disabled by default and requires valid server-side provider configuration to be enabled.
- Provider web search is separately disabled unless explicitly configured.
- Rule-based text patterns primarily target English and may miss warning signs in other languages.
- A numerical risk score is not provided because there is no labelled dataset to calibrate one reliably.
- A lack of detected warning signs must never be interpreted as proof that an internship is legitimate.

## Documentation

- [Architecture and data model](docs/ARCHITECTURE.md)
- [Deployment and Firebase configuration](docs/DEPLOYMENT.md)
- [Verification engine notes](docs/verification-engine.md)

## Contributing

Contributions and suggestions are welcome. For a change, create a focused branch, describe the problem and proposed solution, and include tests for changes to verification rules, API behaviour, authentication, or data handling.

## Disclaimer

Internyra provides informational research support only. It is not legal, financial, cybersecurity, or employment advice and does not certify employers, recruiters, job listings, or internship offers. Always verify an opportunity through independently obtained official contact details, and never pay an upfront fee or share passwords, OTPs, banking credentials, or identity documents merely to secure an interview or internship.

---

<div align="center">
  **Built as a student project to encourage safer, more informed internship decisions.**
</div>
