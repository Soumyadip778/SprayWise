# SprayWise
An Odia-first pesticide-use recording and traceability assistant designed to help farmers, Farmer Producer Organisations (FPOs), and supply-chain stakeholders maintain clearer records and review relevant pesticide safety information.

## The Problem
Pesticide-use details can be difficult to record consistently when information is spread across package labels, handwritten notes, and spoken instructions. Missing or unclear records can make it harder to review pre-harvest intervals, destination-market residue limits, and produce-lot history.

## Our Approach
SprayWise combines pesticide-use recording and review in one workflow. It supports Odia voice input, typed details, and pesticide-pack photos; extracts candidate details for user confirmation; checks available label and compliance rules; adds weather warnings; and connects records to QR-based lot traceability.

## Key Features
- Odia voice, typed, and photo-based input.
- Extraction of crop, pesticide product, dose, and application date.
- Farmer confirmation before a record is saved.
- Product matching against the available product database.
- Photo-based reading for packs that are not confidently matched.
- Uncertain or AI-read product details marked for expert review.
- Checks for label directions, pre-harvest interval (PHI), and destination-market maximum residue limits (MRLs), where verified rule data is available.
- Weather forecasts and spray-window warnings.
- QR codes for accessing produce-lot history.
- Offline-friendly Progressive Web App (PWA) support and local storage for queued records.
- Traceable records intended to support review and auditability.

## How It Works
1. **Capture:** The farmer speaks in Odia, types details, or photographs a pesticide pack.
2. **Understand and confirm:** The system extracts candidate crop, product, dose, and application-date details, reads them back, and saves only after confirmation.
3. **Identify the product:** Text and photo matching suggest a product. Uncertain results are marked unverified and can be referred for expert review.
4. **Check safety information:** The application checks available label claims, PHI requirements, and destination-market MRL rules. Weather adds warnings but does not override pesticide-label directions.
5. **Guide and trace:** The farmer receives a clear summary. FPO or supply-chain users can review lot status and use a QR code to access traceability records.

## Core Technology Stack
- **Frontend:** React + Vite
- **Backend:** Node.js + Express.js
- **Database and file storage:** Supabase, PostgreSQL, and Supabase Storage
- **Odia voice interaction:** Sarvam AI
- **Product-detail extraction and pack-photo reading:** Gemini API
- **Weather data:** Open-Meteo API
- **Offline support:** Progressive Web App (PWA) and IndexedDB
- **QR generation:** `qrcode` library
- **Hosting:** Vercel for the frontend; Render or Railway for the backend

The final integrations may vary by deployment. Configure credentials and service URLs through environment variables. Never commit secrets to the repository.

## Data the Application May Handle
Depending on enabled features, SprayWise may store:
- Crop and farm-related entries supplied by the user.
- Pesticide product name and active-ingredient details.
- Dose, application date, and other spray-log fields.
- User-confirmed transcripts and voice-session metadata.
- Pesticide-pack photographs and extracted text.
- Product-identification confidence or review status.
- PHI and destination-market MRL rule references and check results.
- Weather warnings associated with a spray record.
- Produce-lot identifiers, QR references, and audit/traceability events.

Collect only the data needed, explain its use, and apply appropriate access controls and retention policies. Do not store audio or photos unless the feature and user consent require it.

## Important Safety Note
SprayWise is a decision-support and recordkeeping tool, not a substitute for the pesticide label, official regulatory guidance, a qualified agronomist, or a competent authority. AI-extracted details can be wrong. Product identity and regulatory data must be verified, and uncertain results must not be presented as confirmed. Weather alerts must never override label instructions. The system should not declare a product safe or compliant unless relevant, current, verified data supports that result.

## Getting Started
Exact commands and environment variable names depend on the implementation in this repository.

1. Install a supported version of Node.js.
2. Clone the repository and install dependencies with `npm install` in the relevant app directories.
3. Create the required environment files for the frontend and backend.
4. Configure required service credentials and URLs, such as:
   - Supabase project URL and public client key
   - Supabase server-side key, stored only on the backend
   - Sarvam AI API key
   - Gemini API key
   - Backend API base URL
5. Start the frontend and backend using the scripts defined in their respective `package.json` files.
6. Configure database tables, access policies, storage buckets, and verified pesticide-rule data before using real records.

Never expose private API keys in frontend code or commit `.env` files. Use placeholder values in `.env.example`.

## Suggested Repository Structure
- `client/` — frontend application
- `server/` — backend API and business logic
- `docs/` — architecture, data model, and compliance-rule documentation
- `.env.example` — required environment variable names without secrets

The actual repository structure may differ.

## Data and Rule Quality
Safety checks depend on the quality, jurisdiction, and freshness of pesticide label and MRL data. Each rule should record its source, market or jurisdiction, effective date, and last verification date. If a rule or product match is missing or uncertain, show the result as unknown or requiring review—not approved.

## Project Goals
- Make pesticide-use records easier to capture in Odia.
- Reduce avoidable data-entry errors through read-back and confirmation.
- Help users review relevant label, PHI, MRL, and weather information.
- Improve visibility into produce-lot history through QR traceability.
- Make uncertainty visible and support expert review when needed.

## Team
**Team:** Byte Forge  
**Project:** SprayWise

## Status
SprayWise is a project concept/prototype. Feature availability, verified data coverage, security controls, and production readiness depend on the implemented version and deployment configuration.
