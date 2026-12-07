# CampusCore — College Student Companion Application

A production-ready full-stack College Student Companion Web Application built with **React + Vite + Tailwind CSS**, **Node.js + Express (MVC)**, and **Supabase (PostgreSQL, Storage, Realtime, Row Level Security)**.

## Folder Structure

```
.
├── frontend-college-management/   # React + Vite + Tailwind CSS + Leaflet + jsPDF
│   ├── src/
│   │   ├── components/            # Reusable UI, stat cards, modals, protected routes
│   │   ├── config/                # Public Supabase client (Anon key only)
│   │   ├── context/               # Auth, Theme (Light/Dark), Toast notifications
│   │   ├── layouts/               # Responsive sidebar & topbar shell
│   │   ├── pages/                 # Auth, Student, Faculty, Admin, Driver & shared pages
│   │   └── services/              # Axios REST API client
│   ├── .env.example
│   └── vercel.json
│
├── backend-college-management/    # Node.js + Express REST API (MVC)
│   ├── sql/
│   │   ├── 001_schema.sql         # 40+ tables, FKs, indexes, triggers
│   │   ├── 002_rls_policies.sql   # Row Level Security policies for all tables
│   │   └── 003_storage_realtime_and_seed.sql
│   ├── src/
│   │   ├── config/                # Env & Supabase clients
│   │   ├── controllers/           # Route handlers
│   │   ├── middleware/            # JWT auth, RBAC, Zod validation, Multer upload
│   │   ├── models/                # Profile projection & dynamic attendance engine
│   │   ├── routes/                # REST API routers
│   │   ├── services/              # Email, Notifications, Audit Logs, Storage
│   │   └── utils/                 # Errors, JWT/crypto tokens, responses
│   ├── tests/                     # Automated API & RBAC test suite
│   ├── .env.example
│   └── render.yaml
├── API_DOCUMENTATION.md
└── DEVELOPMENT_STATUS.md
```

## Setup Instructions

### 1. Supabase Database & Storage Setup
1. Create a new Supabase project at [supabase.com](https://supabase.com).
2. Open the **SQL Editor** in Supabase and run the SQL scripts in order:
   - `backend-college-management/sql/001_schema.sql`
   - `backend-college-management/sql/002_rls_policies.sql`
   - `backend-college-management/sql/003_storage_realtime_and_seed.sql`

### 2. Backend Setup (`backend-college-management`)
```bash
cd backend-college-management
cp .env.example .env
# Fill in SUPABASE_URL, SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY, SUPABASE_JWT_SECRET, JWT_SECRET, and optional SMTP credentials
npm install
npm run dev
```

### 3. Frontend Setup (`frontend-college-management`)
```bash
cd frontend-college-management
cp .env.example .env
# Set VITE_API_BASE_URL=http://localhost:5000/api
# Set VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY (NEVER put service role key here!)
npm install
npm run dev
```

### 4. Deployment
- **Frontend (Vercel)**: Import `frontend-college-management/`, set `VITE_API_BASE_URL`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`. `vercel.json` handles SPA rewrites.
- **Backend (Render)**: Deploy `backend-college-management/` using `render.yaml`, setting `FRONTEND_URL`, Supabase keys, and `JWT_SECRET`.

## Running Tests
```bash
cd backend-college-management
npm test
```
