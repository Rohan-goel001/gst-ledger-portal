# GST & Inventory Ledger Portal

A full-stack B2B billing and inventory management platform built with Spring Boot, MongoDB Atlas, React + Vite, and Flutter. It streamlines GST-compliant invoicing, real-time stock control, role-based access control (RBAC), and secure authentication via Google Sign-In ID token verification and stateless JWTs.

---

## Overview

- **B2B Billing & GST Compliance:** Manage invoices with automated GST calculations (CGST/SGST/IGST), tax breakdowns, and ledger reporting using MongoDB aggregation pipelines.
- **Inventory & Stock Control:** Track SKUs, stock levels, adjustments, and low-stock states synchronized with billing events.
- **Role-Based Access Control (RBAC):** Enforce granular permissions across endpoints and UI flows (e.g., `ADMIN`, `STAFF`, `VIEWER`) via Spring Security.
- **Google Sign-In ID Token Flow:** Clients authenticate with Google and submit the ID token to the backend, where it is verified against `GOOGLE_CLIENT_ID`. The backend then issues a signed, stateless JWT for subsequent API requests.

```text
Client (Web / Android)
  -> Google Sign-In -> Google ID Token
  -> POST /api/auth/google
  -> Spring Boot verifies token with GOOGLE_CLIENT_ID
  -> Issues signed JWT (role-scoped claims)
  -> Client attaches Authorization: Bearer <JWT> on protected requests
```

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Backend** | Java 17 / 21, Spring Boot, Spring Security, JWT, Maven |
| **Database** | MongoDB Atlas (Document store & Aggregation Framework) |
| **Web Frontend** | React, Vite (deployed on Vercel) |
| **Mobile App** | Flutter (Android APK) |
| **CI/CD & API Docs** | GitHub Actions, Swagger / OpenAPI |

---

## Repository Structure

```text
gst-ledger-portal/
├── backend/    # Spring Boot REST API, Security/JWT filters, MongoDB models & aggregations
├── frontend/   # React + Vite web dashboard (hosted on Vercel)
├── mobile/     # Flutter Android application
├── docs/       # Architecture notes, API specs, and demo assets
├── .gitignore
└── README.md
```

---

## Local Setup & Environment Variables

### Prerequisites

- Java 17 or 21 & Maven
- Node.js (LTS) & npm
- Flutter SDK (for Android builds)
- A MongoDB Atlas cluster (or local MongoDB instance)
- A Google Cloud OAuth 2.0 Client ID (for Sign-In)

### Environment Variables

Configure these in your local environment or `.env` / `application-local.yml` (never commit real secrets):

| Variable | Description | Example Placeholder |
| --- | --- | --- |
| `MONGODB_URI` | MongoDB Atlas connection string | `mongodb+srv://<user>:<password>@<cluster>.mongodb.net/gst_ledger` |
| `JWT_SECRET` | Strong secret key used to sign/verify JWTs (min 256-bit) | `replace-with-a-secure-random-base64-secret` |
| `GOOGLE_CLIENT_ID` | OAuth 2.0 Client ID for verifying Google ID tokens | `<client-id>.apps.googleusercontent.com` |
| `CORS_ALLOWED_ORIGINS` | Comma-separated origins allowed by backend CORS policy | `http://localhost:5173,https://<your-app>.vercel.app` |

### Running Locally

1. **Backend (`backend/`):**
   Export the environment variables above (or configure `backend/src/main/resources/application-local.yml`) and run:
   ```bash
   cd backend
   mvn spring-boot:run
   ```

2. **Frontend (`frontend/`):**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

3. **Mobile (`mobile/`):**
   ```bash
   cd mobile
   flutter pub get
   flutter run
   ```

---

## Free Hosting & Demo Strategy

Designed to be interview-ready and cost-free to host:

- **Frontend (Vercel):** Continuous deployment of the React + Vite app on Vercel's free tier with HTTPS and custom environment configuration.
- **Backend & Swagger (Free Tier):** Host the Spring Boot API on a free-tier cloud service (e.g., Render / Railway / Koyeb) and expose interactive Swagger / OpenAPI docs for quick endpoint exploration and API verification.
- **Android APK Releases (GitHub Actions):** Automated workflow builds a release APK from `mobile/` and publishes it to GitHub Releases for easy sideloading and review.
- **Cold-Start Mitigation:** Free-tier backends spin down when idle. Keep a short, polished screen recording in `docs/` (or linked here) showcasing end-to-end flows—Google Sign-In, GST invoice creation, stock updates, and dashboard aggregations—so reviewers can evaluate the app instantly even if the API is waking up.

---

## Build Slices (Step-by-Step Roadmap)

### Slice 1: Auth & Security Filter
- Set up Spring Boot project skeleton and Spring Security configuration.
- Implement Google ID token verification endpoint and stateless JWT issuance.
- Add JWT authentication filter, RBAC role guards, and CORS configuration driven by `CORS_ALLOWED_ORIGINS`.

### Slice 2: Models, GST Logic & Aggregations
- Define MongoDB documents for Users, Products/Inventory, Customers, and Invoices/Ledger entries.
- Implement stock adjustment logic and automated GST calculations (CGST/SGST/IGST).
- Build MongoDB aggregation pipelines for monthly GST summaries, revenue totals, and low-stock reporting.
- Expose and document REST endpoints with Swagger/OpenAPI.

### Slice 3: Web & Mobile Clients
- Build the React + Vite portal (`frontend/`) with Google Sign-In, role-aware navigation, inventory CRUD, GST invoice builder, and ledger dashboards.
- Build the Flutter Android app (`mobile/`) connected to the same JWT-protected REST API.
- Configure Vercel deployment and GitHub Actions APK release pipeline.
