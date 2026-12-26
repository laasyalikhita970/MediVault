# MediVault (MediLocker)

A full-stack medical record management application (**MediVault**, branded in the web interface as **MediLocker**) built with Node.js, Express, MongoDB, and React. It enables patients to securely store, search, organize, and export their medical records and reports while allowing doctors and helpers to look up patient records by phone number.

---

## Project Overview

Managing physical prescriptions, lab reports, and imaging files across clinic visits is error-prone and fragmented. **MediVault** centralizes a patient's medical history into a role-based digital vault:

- **Patients** can upload medical documents (prescriptions, blood tests, X-rays, MRIs, vaccinations), search and filter their records, inspect a chronological medical timeline, and export structured PDF summaries.
- **Doctors** can look up a patient's records by phone number, inspect attached reports, and add prescription details (department, medicines, and clinical notes).
- **Helpers** can search and view patient records and uploaded medical reports by phone number.

---

## Features

- **Phone-Based Authentication & JWT Security**
  - Register and log in using a phone number and password (`bcrypt` hashing and 7-day JWT tokens).
  - Profile management to update user name, age, and password.
- **Role-Based Access Control (RBAC)**
  - Supports three roles: `patient`, `doctor`, and `helper`.
  - Backend route protection via JWT verification (`protect`) and role authorization (`authorize`) middleware.
  - Protected frontend routes (`/dashboard`, `/profile`) using `ProtectedRoute`.
- **Patient Dashboard (`/dashboard`)**
  - Overview cards displaying total records, uploaded reports, prescriptions, tests (`Blood Test` and `X-Ray`), and the logged-in user.
  - Live title-based search filtering.
  - Create and edit medical records with 10-digit phone validation, record categories (`Prescription`, `Blood Test`, `X-Ray`, `MRI`, `Vaccination`), diagnosis entry, and file upload.
  - Delete records (patient role) with confirmation prompt.
  - Client-side PDF report generation (`Download PDF`) using `jspdf`.
  - Recent Activity list and a chronological **Medical History Timeline**.
- **Doctor Dashboard (`/doctor`)**
  - Search patient records by phone number.
  - View attached report files and add prescriptions (`doctorName`, `department`, comma-separated `medicines`, and `notes`) to existing records.
- **Helper Dashboard (`/helper`)**
  - Search patient records by phone number and view record summaries and uploaded reports.
- **Record Details View (`/record/:id`)**
  - Dedicated page displaying full metadata for an individual medical record.
- **File Uploads**
  - Multipart file uploads handled by Multer, stored in `backend/uploads/` and served statically under `/uploads`.

---

## Tech Stack

### Frontend
- **Framework & Build Tool:** React 19, Vite 8
- **Routing:** React Router DOM v7
- **Styling:** Tailwind CSS v4 (`@tailwindcss/vite`)
- **HTTP Client:** Axios
- **PDF Generation:** jsPDF
- **Linting:** ESLint 10

### Backend
- **Runtime & Framework:** Node.js (CommonJS), Express 5
- **Database & ODM:** MongoDB, Mongoose 9
- **Authentication & Security:** JSON Web Token (`jsonwebtoken`), `bcrypt`, `cors`
- **File Handling:** Multer
- **Configuration & Dev Tools:** `dotenv`, `nodemon`

---

## Project Structure

```text
MediVault/
├── backend/
│   ├── config/
│   │   └── db.js                   # MongoDB connection setup via Mongoose
│   ├── controllers/
│   │   ├── authController.js       # Register, login, profile update, password change
│   │   └── medicalRecordController.js # CRUD operations for medical records
│   ├── middleware/
│   │   ├── authMiddleware.js       # JWT Bearer token verification
│   │   ├── roleMiddleware.js       # Role-based route authorization
│   │   └── uploadMiddleware.js     # Multer disk storage configuration
│   ├── models/
│   │   ├── User.js                 # User schema (name, phone, password, age, role)
│   │   └── MedicalRecord.js        # Medical record schema and references
│   ├── routes/
│   │   ├── authRoutes.js           # /api/auth endpoints
│   │   └── medicalRecordRoutes.js  # /api/records endpoints
│   ├── uploads/                    # Uploaded medical report files
│   ├── package.json
│   └── server.js                   # Express app entry point and middleware setup
└── frontend/
    ├── public/                     # Static assets (medilocker-bg.png, favicon.svg, icons.svg)
    ├── src/
    │   ├── components/
    │   │   ├── AddRecord.jsx       # Create/edit medical record form
    │   │   ├── MedicalTimeline.jsx # Chronological medical history view
    │   │   ├── ProtectedRoute.jsx  # Auth guard for protected pages
    │   │   └── RecordsList.jsx     # Record cards, PDF export, edit/delete actions
    │   ├── pages/
    │   │   ├── Dashboard.jsx       # Patient dashboard
    │   │   ├── DoctorDashboard.jsx # Doctor search and prescription workflow
    │   │   ├── HelperDashboard.jsx # Helper patient record lookup
    │   │   ├── Login.jsx           # User login page
    │   │   ├── Profile.jsx         # Profile and password management
    │   │   ├── RecordDetails.jsx   # Single record detail view
    │   │   └── Register.jsx        # User registration page
    │   ├── services/
    │   │   └── api.js              # Axios instance configuration
    │   ├── App.jsx                 # Client-side route definitions
    │   ├── index.css               # Tailwind CSS entry point
    │   └── main.jsx                # React root mount
    ├── eslint.config.js
    ├── index.html
    ├── package.json
    └── vite.config.js
```

---

## Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended) and npm
- [MongoDB](https://www.mongodb.com/) (local instance or MongoDB Atlas cluster)
- [Git](https://git-scm.com/)

---

## Installation and Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/laasyalikhita970/MediVault.git
   cd MediVault
   ```

2. **Install backend dependencies:**
   ```bash
   cd backend
   npm install
   ```

3. **Configure backend environment variables:**
   Create a `.env` file inside the `backend/` directory (see [Environment Variables](#environment-variables)).

4. **Install frontend dependencies:**
   ```bash
   cd ../frontend
   npm install
   ```

5. **API Base URL Note:**
   `frontend/src/services/api.js` is currently configured with a deployed backend URL (`https://medivault-xorl.onrender.com/api`). If you want the frontend to communicate with your local backend server, update `baseURL` in `frontend/src/services/api.js` to `http://localhost:5000/api` (and ensure any report links match your backend host).

---

## Environment Variables

Create a `backend/.env` file with the following variables:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
```

| Variable | Description | Required | Default |
| --- | --- | --- | --- |
| `PORT` | Port for the Express backend server | No | `5000` |
| `MONGO_URI` | MongoDB connection URI used by Mongoose | Yes | — |
| `JWT_SECRET` | Secret key used to sign and verify JWT tokens | Yes | — |

> **Note:** Never commit `.env` files or real credentials to version control. `backend/.gitignore` excludes `.env` and `node_modules`.

---

## Running the Project

### 1. Start the Backend Server

From the `backend/` directory:

```bash
# Development mode (with Nodemon auto-reload)
npm run dev

# Or production mode
npm start
```

The backend runs on `http://localhost:5000` (or the configured `PORT`). Visiting `/` returns `🚀 MediVault Backend Running`.

### 2. Start the Frontend Development Server

From the `frontend/` directory:

```bash
npm run dev
```

Vite will print the local development URL (typically `http://localhost:5173`).

### Additional Frontend Scripts

From the `frontend/` directory:

```bash
# Build for production
npm run build

# Preview production build
npm run preview

# Run ESLint
npm run lint
```

---

## Usage

1. **Register an Account (`/register`):**
   Enter your full name, phone number, age, password, and select a role (`Patient`, `Doctor`, or `Helper`).
2. **Log In (`/`):**
   Sign in with your phone number and password. You are redirected based on your role:
   - `patient` → `/dashboard`
   - `doctor` → `/doctor`
   - `helper` → `/helper`
3. **Patient Workflow (`/dashboard`):**
   - Fill out the **Add Medical Record** form with a 10-digit patient phone number, patient name, title, category, diagnosis, and medical report file.
   - Use the search bar to filter records by title, click **Edit** to update a record, **Delete** to remove it, **View Details** to open `/record/:id`, **View Report** to open the uploaded file, or **Download PDF** to generate a PDF summary.
   - Manage your name, age, or password from `/profile`.
4. **Doctor Workflow (`/doctor`):**
   - Enter a patient's phone number and click **Search** to view their records.
   - Click **Add Prescription** on any record to save the department, comma-separated medicines, and clinical notes.
5. **Helper Workflow (`/helper`):**
   - Enter a patient's phone number and click **Search** to view their records and attached report files.

### API Endpoints Reference

#### Authentication & Profile (`/api/auth` & `/api/profile`)
- `POST /api/auth/register` – Register a new user
- `POST /api/auth/login` – Authenticate user and return JWT + user details
- `PUT /api/auth/profile` – Update logged-in user's name and age (Protected)
- `PUT /api/auth/change-password` – Update logged-in user's password (Protected)
- `GET /api/profile` – Verify token and return decoded user payload (Protected)

#### Medical Records (`/api/records`)
- `POST /api/records` – Create a record with optional file upload (`patient`, `helper`)
- `GET /api/records/:phone` – Fetch records by patient phone number (`patient`, `helper`, `doctor`)
- `GET /api/records/details/:id` – Fetch a single record by ID (`patient`, `helper`, `doctor`)
- `PUT /api/records/:id` – Update a record or add prescription details (`patient`, `helper`, `doctor`; restricted to record uploader)
- `DELETE /api/records/:id` – Delete a record (`patient`; restricted to record uploader)

---

## Screenshots

> Screenshots are not yet included in this repository. Add captured application screenshots below once available.

- **Login & Registration:** `<!-- Add screenshot path/link here -->`
- **Patient Dashboard & Timeline:** `<!-- Add screenshot path/link here -->`
- **Doctor Dashboard:** `<!-- Add screenshot path/link here -->`
- **Record Details & PDF Export:** `<!-- Add screenshot path/link here -->`

---

## Future Improvements

The following enhancements are not currently implemented and represent potential next steps:

- **Environment-Driven Frontend API URLs:** Move the API base URL and uploaded file URLs in `frontend/src/services/api.js`, `AddRecord.jsx`, `RecordsList.jsx`, `DoctorDashboard.jsx`, and `HelperDashboard.jsx` to `VITE_API_URL` environment variables for seamless switching between local and deployed backends.
- **Cloud File Storage:** Integrate Cloudinary (already listed as a dependency in `backend/package.json`) or another object store for persistent medical report storage instead of local disk uploads.
- **Granular Frontend Route & Role Guards:** Wrap `/doctor`, `/helper`, and `/record/:id` routes with `ProtectedRoute` and role checks, and handle doctor-added prescriptions without requiring `uploadedBy` ownership mismatch.
- **Automated Testing:** Add unit and integration tests for backend API endpoints and frontend components.

---

## Contributing

Contributions are welcome. To contribute:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature-name`).
3. Commit your changes with clear messages.
4. Push to your fork and open a Pull Request describing the changes.
