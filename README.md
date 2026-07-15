# Moriah Employee Onboarding System

Full-stack delivery: the existing React frontend (`/frontend`) plus a new Laravel 11
REST API backend + MySQL schema (`/backend`) built to match it, per the
"Employee Onboarding Project" PDF spec.

## What's inside

```
frontend/   React + Vite app (UI, unchanged screens, now with src/api.js client added)
backend/    Laravel 11 API: auth (4 roles), 13 modules, migrations, models,
            controllers, routes, seeders — see backend/README.md
```

## Quick start

**1. Backend**
```bash
cd backend
composer install
cp .env.example .env       # already copied as .env, edit DB credentials
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
php artisan serve          # http://localhost:8000
```

**2. Frontend**
```bash
cd frontend
npm install
cp .env.example .env       # set VITE_API_URL=http://localhost:8000/api
npm run dev                # http://localhost:5173
```

## Seeded logins (password: `password` for all)
- Admin: `admin@moriah.com`
- Interviewers: `amit.sharma@moriah.com`, `sneha.joshi@moriah.com`, `sanjana.sen@moriah.com`
- IT Manager: `manish.pathak@moriah.com`
- Candidates: `rahul@email.com`, `priya@email.com`, `arjun@email.com`, `neha@email.com`, `vivek@email.com`

## Status / what to know before you run it
- The backend was **hand-written file-by-file** in a sandbox with no internet access
  (couldn't run `composer create-project` or hit packagist), so it has **not been booted
  against a live PHP/MySQL server**. I ran static verification instead: every one of the
  66 API routes resolves to a real controller method, every model's fillable fields match
  real migration columns, and every foreign key references a table created earlier in the
  migration order — but a live `php artisan serve` + real HTTP requests may still surface
  a typo I couldn't catch without a PHP interpreter on hand. Try it locally; if something
  breaks, it's most likely small and easy to point out to me.
- The frontend's screens still run on the original `localStorage` mock data so the app
  keeps working standalone. I added `frontend/src/api.js` — a REST client whose function
  names mirror the mock data functions — so each screen can be switched over to the live
  API incrementally. Full rewiring of all 13+ components to call the API directly wasn't
  completed; that's the next step if you want it.
- Document/resume uploads, offer letter PDF generation, and email sending are wired as
  real endpoints but use placeholders for actual file/PDF storage and SMTP — production use
  would want `barryvdh/laravel-dompdf` for PDFs and a configured mail driver.

See `backend/README.md` for the full route map and module-by-module notes.
