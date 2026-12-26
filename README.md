# MediVault (MediLocker)

![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-19%20%2B%20Vite%208-61DAFB?logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%209-47A248?logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)

A full-stack **MERN** medical record management platform (**MediVault**, branded in the web UI as **MediLocker**) that centralizes patient health records, enables phone-number-based clinical lookup for doctors and helpers, and supports client-side PDF report generation.

---

## Overview

- **Problem:** Physical prescriptions, lab tests, and imaging reports are easily misplaced and fragmented across clinics, making it difficult for patients to maintain a complete history or share context quickly during consultations.
- **Solution:** MediVault provides a centralized digital vault indexed by patient phone number with JWT-secured, role-based dashboards (`patient`, `doctor`, `helper`), file attachments, chronological timelines, and instant PDF summaries.

---

## Key Features

- **Phone-Based Authentication & Profile Management**
  - Register and log in with phone number and password (`bcrypt` hashing + 7-day JWT Bearer tokens).
  - Update profile metadata (`name`, `age`) and change passwords securely from `/profile`.
- **Role-Based Dashboards (`patient`, `doctor`, `helper`)**
  - **Patient (`/dashboard`):** Summary counters (total records, uploaded reports, prescriptions, blood/X-ray tests), live title search, CRUD management of medical records across categories (`Prescription`, `Blood Test`, `X-Ray`, `MRI`, `Vaccination`), recent activity feed, and chronological **Medical History Timeline**.
  - **Doctor (`/doctor`):** Look up patient records by phone number, view attached medical reports, and save clinical prescriptions (`doctorName`, `department`, comma-separated `medicines`, `notes`).
  - **Helper (`/helper`):** Search patient records by phone number and inspect record summaries and uploaded files.
- **Record Details & Client-Side PDF Export**
  - Dedicated `/record/:id` view for full record metadata.
  - One-click **Download PDF** generation on record cards using `jsPDF`.
- **Medical File Uploads**
  - Multipart file upload via `multer`, persisted in `backend/uploads/` and served statically under `/uploads`.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Vite 8, React Router DOM v7, Tailwind CSS v4 (`@tailwindcss/vite`), Axios, jsPDF, ESLint 10 |
| **Backend** | Node.js (CommonJS), Express 5, `jsonwebtoken`, `bcrypt`, `multer`, `cors`, `dotenv`, `nodemon` |
| **Database** | MongoDB, Mongoose 9 |

---

## Architecture & API Overview

```mermaid
flowchart LR
    UI["React 19 + Vite SPA<br/>(Patient / Doctor / Helper)"] -->|Axios + JWT Bearer| API["Express 5 REST API<br/>(/api/auth, /api/records)"]
    API -->|JWT & Role Middleware| CTRL["Controllers<br/>(Auth & Medical Records)"]
    CTRL -->|Mongoose ODM| DB[("MongoDB<br/>Users & MedicalRecords")]
    CTRL -->|Multer Upload| FS["Local Storage<br/>(backend/uploads)"]
```

### Core Endpoints

| Area | Method & Route | Access | Description |
| --- | --- | --- | --- |
| **Auth** | `POST /api/auth/register` | Public | Register user (`patient`, `doctor`, or `helper`) |
| **Auth** | `POST /api/auth/login` | Public | Authenticate and issue 7-day JWT + user payload |
| **Auth** | `PUT /api/auth/profile` | Protected | Update logged-in user's `name` and `age` |
| **Auth** | `PUT /api/auth/change-password` | Protected | Verify old password and update password hash |
| **Profile** | `GET /api/profile` | Protected | Verify token and return decoded user payload |
| **Records** | `POST /api/records` | `patient`, `helper` | Create record with optional file upload (`file`) |
| **Records** | `GET /api/records/:phone` | `patient`, `helper`, `doctor` | Fetch records by patient phone (newest first) |
| **Records** | `GET /api/records/details/:id` | `patient`, `helper`, `doctor` | Fetch a single record by ID |
| **Records** | `PUT /api/records/:id` | `patient`, `helper`, `doctor` | Update record fields, file, or prescription (uploader check) |
| **Records** | `DELETE /api/records/:id` | `patient` | Delete a record (uploader check) |

---

## Project Structure

```text
MediVault/
├── backend/
│   ├── config/db.js                     # Mongoose MongoDB connection
│   ├── controllers/
│   │   ├── authController.js            # Register, login, profile & password updates
│   │   └── medicalRecordController.js   # Medical record CRUD & phone lookup
│   ├── middleware/
│   │   ├── authMiddleware.js            # JWT Bearer verification (protect)
│   │   ├── roleMiddleware.js            # Role-based access check (authorize)
│   │   └── uploadMiddleware.js          # Multer disk storage configuration
│   ├── models/
│   │   ├── User.js                      # User schema (unique phone, bcrypt hash, role)
│   │   └── MedicalRecord.js             # Medical record schema (patientPhone, medicines, fileUrl)
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── medicalRecordRoutes.js
│   ├── uploads/                         # Uploaded report files served at /uploads
│   ├── package.json
│   └── server.js                        # Express entry point, CORS, static uploads, and routes
└── frontend/
    ├── public/                          # Static assets (medilocker-bg.png, icons)
    ├── src/
    │   ├── components/
    │   │   ├── AddRecord.jsx            # Create/edit record form with 10-digit phone check
    │   │   ├── MedicalTimeline.jsx      # Chronological patient history view
    │   │   ├── ProtectedRoute.jsx       # Token check guard for /dashboard & /profile
    │   │   └── RecordsList.jsx          # Record cards, PDF export (jsPDF), edit/delete
    │   ├── pages/
    │   │   ├── Login.jsx                # Login & role-based redirect
    │   │   ├── Register.jsx             # Account registration with role selection
    │   │   ├── Dashboard.jsx            # Patient dashboard & metrics
    │   │   ├── DoctorDashboard.jsx      # Patient lookup & prescription form
    │   │   ├── HelperDashboard.jsx      # Patient lookup & report viewing
    │   │   ├── RecordDetails.jsx        # Individual record metadata page
    │   │   └── Profile.jsx              # Profile & password management
    │   ├── services/api.js              # Axios instance configuration
    │   └── App.jsx                      # Client-side route definitions
    ├── package.json
    └── vite.config.js
```

---

## Installation & Setup

### Prerequisites

- **Node.js** v18+ and **npm**
- **MongoDB** (local instance or MongoDB Atlas cluster)
- **Git**

### Setup Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/laasyalikhita970/MediVault.git
   cd MediVault
   ```

2. **Install backend dependencies and configure environment:**
   ```bash
   cd backend
   npm install
   ```
   Create `backend/.env`:
   ```env
   PORT=5000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   ```

   | Variable | Description | Required | Default |
   | --- | --- | --- | --- |
   | `PORT` | Express server port | No | `5000` |
   | `MONGO_URI` | MongoDB connection string | Yes | — |
   | `JWT_SECRET` | Secret key for signing/verifying JWTs | Yes | — |

3. **Install frontend dependencies:**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Local API Configuration Note:**
   `frontend/src/services/api.js` currently targets `https://medivault-xorl.onrender.com/api` (while report links in `AddRecord.jsx`, `DoctorDashboard.jsx`, and `HelperDashboard.jsx` point to `http://localhost:5000`, and `RecordsList.jsx` points to `https://medivault-xorl.onrender.com`). For full local development, update `baseURL` in `frontend/src/services/api.js` to `http://localhost:5000/api`.

---

## How to Run

### Backend (`backend/`)
```bash
# Development (with nodemon)
npm run dev

# Production
npm start
```
The server starts on `http://localhost:5000` (or `PORT`). `GET /` responds with `🚀 MediVault Backend Running`.

### Frontend (`frontend/`)
```bash
# Start Vite dev server (default: http://localhost:5173)
npm run dev

# Build for production
npm run build

# Preview production build & lint
npm run preview
npm run lint
```

---

## Technical Highlights

- **Layered Security Model:** Passwords are salted and hashed with `bcrypt` (10 rounds). Protected API routes compose `protect` (JWT Bearer verification) and `authorize(...roles)` middleware, while `PUT` and `DELETE` record operations additionally enforce `uploadedBy: req.user.id` ownership checks.
- **Schema Design & Lookup Efficiency:** Users are uniquely indexed on `phone` (`User.js`), and `MedicalRecord` documents store `patientPhone` alongside `uploadedBy` (`ObjectId` ref to `User`) and `timestamps`, enabling cross-role lookups sorted newest-first (`createdAt: -1`).
- **Zero-Backend PDF Export:** Report summaries are rendered directly in the browser via `jsPDF` (`RecordsList.jsx`), avoiding server-side PDF rendering overhead.
- **Client-Side Validation & Role Routing:** `Login.jsx` routes authenticated users directly to role-specific dashboards (`patient`, `doctor`, `helper`), while `AddRecord.jsx` enforces 10-digit phone validation and required report attachments before upload.

---

## Future Enhancements

- **Unified Environment Configuration:** Centralize API and attachment URLs under `VITE_API_URL` across `api.js` and dashboard/report components.
- **Cloud Object Storage:** Integrate `cloudinary` (already present in `backend/package.json`) so uploaded reports persist beyond local server disk.
- **Complete Route & Prescription Permissions:** Wrap `/doctor`, `/helper`, and `/record/:id` in role-aware `ProtectedRoute` guards in `App.jsx`, and allow doctors to append prescriptions to patient-created records without triggering an `uploadedBy` ownership mismatch.
- **Automated Testing:** Add integration tests for auth/record endpoints and component tests for role workflows.
