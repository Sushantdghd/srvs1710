# CA Office Manager — Production Deployment Guide

This is the production-ready build of your CA Office Manager app. Upload this folder to your Hostinger Node.js server (or any Node.js host) to make it live.

> **Latest version includes:**
> - Task **priority** (High / Medium / Low)
> - **Verification system** (GSTR-1 style) — admin or employees with `tasks → verify` permission can mark a submitted task as Correct or Wrong
> - Rejected tasks return to the assignee with a red popup showing the reason (rework count tracked)
>
> Run **`npm run migrate`** after uploading the new build — it adds the new columns automatically. (Existing data is safe.)

---

## What's inside

```
ca-office-deploy/
├── dist/              ← The compiled backend server
├── public/            ← The compiled frontend (HTML/CSS/JS)
├── migrations/        ← SQL file to create database tables
├── scripts/migrate.mjs← Runs the migrations for you
├── package.json       ← Defines the start/setup commands
├── .env.example       ← Template for your secrets (rename to .env)
└── README.md          ← This file
```

---

## Step 1 — Get a PostgreSQL database

You need a PostgreSQL database. Two options:

**Option A (recommended, free):** [neon.tech](https://neon.tech)
1. Sign up
2. Create a project → choose a region close to India (Singapore works)
3. Copy the **Connection String** — looks like `postgres://user:password@host/dbname`

**Option B (Hostinger):** Use Hostinger's PostgreSQL add-on if your plan includes it.

---

## Step 2 — Upload to Hostinger

1. Log into Hostinger → **hPanel** → **Websites** → your site → **Files** → **File Manager**
   *(Or use FTP/SFTP if you prefer.)*
2. Upload **all the contents** of this folder (not the folder itself) to your Node.js app's root directory (often `~/domains/yourdomain.com/`)
3. In Hostinger Node.js app settings, set the **App startup file** to: `dist/index.mjs`

---

## Step 3 — Configure environment variables

1. In the uploaded files, copy `.env.example` and rename the copy to `.env`
2. Open `.env` and fill in:
   - `DATABASE_URL` — paste your Postgres connection string from Step 1
   - `SESSION_SECRET` — paste a long random string (any 40+ random characters)
   - `PORT` — leave as 3000 OR use whatever port Hostinger assigns
   - `COOKIE_SECURE` — set to `true` once your site has HTTPS, `false` for first test
3. Save the file

---

## Step 4 — Install dependencies & set up the database

In Hostinger's Node.js app management screen, open the **Terminal** (or SSH in) and run:

```bash
npm install
npm run setup
```

This will:
1. Install the small set of runtime dependencies (~5 MB)
2. Create all database tables
3. Seed the initial admin and 3 sample employees

**Default login credentials (change these immediately after first login!):**
- Admin → username: `admin`, password: `admin123`
- Employees → `priya` / `rahul` / `sneha` (password: `emp123`)

---

## Step 5 — Start the app

In Hostinger's Node.js app screen, click **Start** (or **Restart**).
Hostinger will run `npm start` automatically.

Verify by visiting your domain:
- `https://yourdomain.com` → login screen should appear

---

## Step 6 — Connect your custom domain

If your domain isn't already pointing to your Node.js app:

1. In Hostinger → **Domains** → **DNS / Nameservers** → **Manage DNS records**
2. Make sure the A record for your domain (or the subdomain you want, e.g. `office`) points to your Hostinger server's IP — Hostinger usually does this automatically when you add a domain
3. Wait 10–30 minutes for DNS to propagate
4. Hostinger usually auto-issues a free SSL certificate (Let's Encrypt) — verify HTTPS works

---

## Updating the app later

When I send you a new build:
1. Replace `dist/` and `public/` folders with the new ones
2. If `migrations/` has new files: run `npm run migrate`
3. Restart the Node.js app in Hostinger

Your data in the database stays untouched.

---

## Troubleshooting

**App won't start**
- Check Hostinger's app logs
- Verify `DATABASE_URL` in `.env` is correct (try connecting to it from your laptop with `psql` first)
- Make sure you ran `npm install` and `npm run setup`

**Login doesn't work / "Cannot connect to server"**
- Open browser console — check for network errors
- If you see CORS errors, your domain isn't matching the app's URL — try clearing cookies
- Check that your Hostinger Node.js app is actually running

**"DATABASE_URL is not set"**
- Hostinger may not be loading `.env` automatically. Try setting the env vars in Hostinger's app **Environment Variables** UI instead.

**Can't see the website (only API works)**
- The frontend files in `public/` weren't uploaded correctly. Re-upload that folder.

**"Set-Cookie blocked" / sessions don't persist**
- Set `COOKIE_SECURE=false` in `.env` if you don't have HTTPS yet
- Once HTTPS is working, change it back to `true`

---

## Tech stack (for reference)

- **Backend:** Node.js + Express + Drizzle ORM
- **Frontend:** React + Vite + Tailwind (already built into static files)
- **Database:** PostgreSQL
- **Sessions:** in-memory (logins reset when server restarts — for a small office this is fine)

---

## Need to backup your data?

Use any Postgres backup tool against your `DATABASE_URL`:

```bash
pg_dump "your-database-url" > backup.sql
```

Restore later with:

```bash
psql "your-database-url" < backup.sql
```

---

That's it. If you get stuck on any step, take a screenshot of the error and ask for help.
