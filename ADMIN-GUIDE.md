# GolfTracker Admin & Operations Guide

This guide covers everything you need to manage the GolfTracker app. It is written for someone who is not a developer but needs to perform admin tasks. Where SQL commands are shown, they are meant to be run in the **Supabase Dashboard SQL Editor**. Where terminal commands are shown, they are meant to be run from the project folder on your PC (`C:\Users\lukem\ClaudeAppDev\GOLF`).

**Live site:** https://mrmidniteowl.github.io/Golfing/

**Supabase Dashboard:** https://supabase.com/dashboard (sign in, then select your project)

---

## Table of Contents

1. [User Management](#1-user-management)
2. [Database Management](#2-database-management)
3. [Course Management](#3-course-management)
4. [App Deployment](#4-app-deployment)
5. [Troubleshooting](#5-troubleshooting)
6. [Backup & Restore](#6-backup--restore)
7. [Supabase Dashboard Quick Reference](#7-supabase-dashboard-quick-reference)
8. [Local Development](#8-local-development)
9. [Environment Setup Reference](#9-environment-setup-reference)

---

## 1. User Management

### View All Users

**Supabase Dashboard UI:**
1. Go to **Authentication** in the left sidebar.
2. Click **Users**. You will see a list of every account (email, last sign-in, created date).

**SQL (run in Supabase Dashboard > SQL Editor):**
```sql
-- List all users with their profile info
SELECT p.id, p.email, p.full_name, p.role, p.created_at
FROM public.profiles p
ORDER BY p.created_at DESC;
```

---

### Add a User Manually

**Supabase Dashboard UI:**
1. Go to **Authentication > Users**.
2. Click **Add user** (top right).
3. Choose **Create new user**.
4. Enter their email and a temporary password.
5. Optionally check "Auto Confirm" so they do not need to click a confirmation email.
6. Click **Create user**.

A profile row is automatically created by the database trigger. The new user will have the role "player" by default.

**SQL (if the trigger did not fire or you need to create the profile manually):**
```sql
-- After creating the auth user in the dashboard, find their user ID
-- in Authentication > Users, then insert their profile:
INSERT INTO public.profiles (id, email, full_name, role)
VALUES (
  'paste-user-uuid-here',
  'player@example.com',
  'John Smith',
  'player'
);
```

---

### Change a User's Display Name

**Supabase Dashboard UI:**
1. Go to **Table Editor** in the left sidebar.
2. Select the **profiles** table.
3. Find the user's row and click the **full_name** cell.
4. Edit the name and press Enter. The change is saved immediately.

**SQL:**
```sql
-- Change display name by email
UPDATE public.profiles
SET full_name = 'New Display Name'
WHERE email = 'player@example.com';
```

---

### Change a User's Role

Roles in this app are: `player`, `commissioner`, `admin`.

- **player** -- standard user, can enter their own rounds
- **commissioner** -- can edit/delete any round, manage leagues
- **admin** -- full access

**Supabase Dashboard UI:**
1. Go to **Table Editor > profiles**.
2. Find the user's row and click the **role** cell.
3. Type the new role (`player`, `commissioner`, or `admin`) and press Enter.

**SQL:**
```sql
-- Promote a user to commissioner
UPDATE public.profiles
SET role = 'commissioner'
WHERE email = 'player@example.com';

-- Promote a user to admin
UPDATE public.profiles
SET role = 'admin'
WHERE email = 'player@example.com';

-- Demote back to player
UPDATE public.profiles
SET role = 'player'
WHERE email = 'player@example.com';
```

---

### Reset a User's Password

**Supabase Dashboard UI:**
1. Go to **Authentication > Users**.
2. Find the user.
3. Click the three-dot menu on the right side of their row.
4. Select **Send password recovery** to email them a reset link.

**SQL (force-set a new password directly):**
```sql
-- This requires using the Supabase Management API or Dashboard.
-- There is no direct SQL command to change an auth password.
-- Use the Dashboard method above, or call the Admin API:
-- supabase.auth.admin.updateUserById(userId, { password: 'newpassword' })
```

If the user cannot receive email, you can delete their account and re-create it with a new password (see below).

---

### Delete a User

**Important:** Deleting a user from auth.users will cascade-delete their profile and all their rounds/scores (because of the `ON DELETE CASCADE` rules in the database).

**Supabase Dashboard UI:**
1. Go to **Authentication > Users**.
2. Find the user.
3. Click the three-dot menu on their row.
4. Select **Delete user**.
5. Confirm the deletion.

**SQL (delete just the profile but keep the auth account):**
```sql
-- Delete the profile only (their auth login still works but they will
-- appear as a new user next time they sign in and the trigger re-creates
-- their profile)
DELETE FROM public.profiles
WHERE email = 'player@example.com';
```

**SQL (delete everything -- must be done from Authentication UI or Admin API):**
The auth.users table is managed by Supabase Auth and cannot be deleted via normal SQL. Use the Dashboard UI method above.

---

## 2. Database Management

All SQL commands below are run in **Supabase Dashboard > SQL Editor**.

### View All Rounds

```sql
SELECT r.id, p.full_name, c.name AS course, r.date, r.total_score,
       r.total_putts, r.fairways_hit, r.greens_in_regulation, r.is_locked
FROM public.rounds r
JOIN public.profiles p ON r.user_id = p.id
JOIN public.courses c ON r.course_id = c.id
ORDER BY r.date DESC;
```

### Delete a Specific Round

First find the round ID using the query above, then:

```sql
-- This also deletes all hole_scores for that round (cascade)
DELETE FROM public.rounds
WHERE id = 'paste-round-uuid-here';
```

### Delete All Rounds for a Specific User

```sql
DELETE FROM public.rounds
WHERE user_id = (
  SELECT id FROM public.profiles WHERE email = 'player@example.com'
);
```

### Delete All Rounds for a Specific Course

```sql
DELETE FROM public.rounds
WHERE course_id = (
  SELECT id FROM public.courses WHERE name = 'The Patriot Golf Club'
);
```

### Clear ALL Rounds (Keep Users and Courses)

```sql
-- WARNING: This deletes every round and every hole score in the system.
-- Users, courses, and leagues are kept.
TRUNCATE public.hole_scores CASCADE;
TRUNCATE public.rounds CASCADE;
```

### Clear ALL Data (Full Reset)

```sql
-- WARNING: This wipes everything except auth accounts.
-- Run these in order.
TRUNCATE public.hole_scores CASCADE;
TRUNCATE public.rounds CASCADE;
TRUNCATE public.league_members CASCADE;
TRUNCATE public.leagues CASCADE;
TRUNCATE public.courses CASCADE;
TRUNCATE public.profiles CASCADE;
```

After a full reset, existing auth users will get a fresh profile created automatically the next time they sign in (thanks to the database trigger).

### Unlock a Locked Round

```sql
UPDATE public.rounds
SET is_locked = false
WHERE id = 'paste-round-uuid-here';
```

### Lock All Rounds Before a Date

```sql
UPDATE public.rounds
SET is_locked = true
WHERE date < '2026-01-01';
```

---

## 3. Course Management

### View All Courses

**Supabase Dashboard UI:**
1. Go to **Table Editor > courses**.
2. All courses are listed with their par, city, state, and hole pars.

**SQL:**
```sql
SELECT id, name, city, state, par, hole_pars
FROM public.courses
ORDER BY name;
```

### Add a New Course

**Supabase Dashboard UI:**
1. Go to **Table Editor > courses**.
2. Click **Insert row** (top left).
3. Fill in the fields. Leave **id** blank (it auto-generates).
4. For **hole_pars**, enter an array like: `{4,3,5,4,4,3,4,5,4,4,3,4,5,4,4,3,5,4}`
5. The **par** field should equal the sum of hole_pars.
6. Click **Save**.

**SQL:**
```sql
INSERT INTO public.courses (name, city, state, par, hole_pars, lat, lng)
VALUES (
  'Pine Valley Golf Club',
  'Pine Valley',
  'NJ',
  70,
  '{4,3,4,4,3,4,4,5,4,4,3,4,5,3,4,4,4,5}',
  39.7886,
  -74.9682
);
```

### Edit a Course's Par / Hole Pars

**SQL:**
```sql
-- Update the hole pars and total par for a course
UPDATE public.courses
SET hole_pars = '{4,3,5,4,4,3,4,5,4,4,3,4,5,4,4,3,5,4}',
    par = 72
WHERE name = 'The Patriot Golf Club';
```

### Edit a Course's Name or Location

```sql
UPDATE public.courses
SET name = 'Patriot Golf Club',
    city = 'Abrams',
    state = 'WI'
WHERE name = 'The Patriot Golf Club';
```

### Delete a Course

**Warning:** Deleting a course will also delete all rounds played at that course (cascade).

```sql
DELETE FROM public.courses
WHERE name = 'Pine Valley Golf Club';
```

---

## 4. App Deployment

### Deploy an Update to the Live Site

Every time you make a code change and want it live, run this from the project folder in your terminal:

```bash
npm run deploy
```

This command does two things automatically:
1. Builds the app (`npm run build`)
2. Pushes the built files to the `gh-pages` branch of your GitHub repo

The live site at `https://mrmidniteowl.github.io/Golfing/` updates within 1-2 minutes.

### First-Time Deploy Setup

If `npm run deploy` has never been run, make sure the GitHub repo exists and your local git is configured:

```bash
git remote -v
```

You should see `origin` pointing to `https://github.com/mrmidniteowl/Golfing.git`. If not:

```bash
git remote add origin https://github.com/mrmidniteowl/Golfing.git
```

### Change the Repository Name

If you rename the GitHub repo (for example, from "Golfing" to "GolfTracker"):

1. Rename the repo on GitHub: go to **Settings > General** on the repo page and change the name.
2. Update the `base` path in `vite.config.ts`:
   ```
   const GITHUB_REPO_NAME = '/GolfTracker/'
   ```
3. Update your local git remote:
   ```bash
   git remote set-url origin https://github.com/mrmidniteowl/GolfTracker.git
   ```
4. Redeploy:
   ```bash
   npm run deploy
   ```

### Set Up a Custom Domain (e.g., golf.yourdomain.com)

1. In your GitHub repo, go to **Settings > Pages**.
2. Under **Custom domain**, type your domain (e.g., `golf.yourdomain.com`) and click **Save**.
3. At your domain registrar (GoDaddy, Namecheap, Cloudflare, etc.), add a **CNAME** record:
   - **Name/Host:** `golf` (or whatever subdomain you chose)
   - **Value/Target:** `mrmidniteowl.github.io`
4. Wait 10-30 minutes for DNS to propagate.
5. Back in GitHub Pages settings, check **Enforce HTTPS** once the certificate is ready.
6. Update `vite.config.ts` -- change the base to `'/'` since you are no longer using a subfolder:
   ```
   const GITHUB_REPO_NAME = '/'
   ```
7. Redeploy: `npm run deploy`

### Enable/Disable GitHub Pages

1. Go to your repo on GitHub: `https://github.com/mrmidniteowl/Golfing`
2. Click **Settings > Pages**.
3. Under **Source**, select the branch `gh-pages` and folder `/ (root)`.
4. Click **Save**.

---

## 5. Troubleshooting

### 404 Error When Visiting the Site

**Cause:** GitHub Pages is not set up, or the `gh-pages` branch does not exist.

**Fix:**
1. Make sure you have run `npm run deploy` at least once from the project folder.
2. Go to GitHub repo **Settings > Pages** and confirm the source is set to the `gh-pages` branch.
3. Make sure the URL matches: `https://mrmidniteowl.github.io/Golfing/` (note the trailing slash).

### 404 Error When Refreshing a Page (e.g., /Golfing/dashboard)

**Cause:** GitHub Pages does not know about client-side routes. It looks for a real file at that path.

**Fix:** The app should include a `404.html` in the `public/` folder that redirects to `index.html`. Check if `public/404.html` exists. If not, create it with content that redirects to the base path. This is a known GitHub Pages + SPA limitation.

### Blank White Page

**Cause:** Usually a build error, or the `base` path in `vite.config.ts` does not match the repo name.

**Fix:**
1. Open the browser console (F12 > Console tab) and look for errors.
2. Check that `vite.config.ts` has `base: '/Golfing/'` (must match your repo name exactly, with slashes).
3. Rebuild and redeploy: `npm run deploy`

### Login Not Working

**Cause 1: Supabase credentials not set.**
- Check that the `.env` file exists in the project root and contains the correct `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
- After changing `.env`, you must rebuild and redeploy.

**Cause 2: Email confirmation required but not arriving.**
- Go to Supabase Dashboard > **Authentication > Providers**.
- Under **Email**, you can disable "Confirm email" to let users sign in immediately.
- Or check **Authentication > Users** to see if the user is listed as "Waiting for verification." Click the three-dot menu and select **Confirm user** to manually confirm them.

**Cause 3: Redirect URL not configured.**
- Go to Supabase Dashboard > **Authentication > URL Configuration**.
- Make sure `https://mrmidniteowl.github.io/Golfing/` is listed under **Redirect URLs**.
- Also set the **Site URL** to `https://mrmidniteowl.github.io/Golfing/`.

### Data Not Showing Up

**Cause 1: Row Level Security (RLS) blocking access.**
- All tables have RLS enabled. The policies allow everyone to read data. If data is missing, the issue is likely that it was never inserted.
- Check the Table Editor in Supabase to see if the data is actually in the table.

**Cause 2: User profile missing.**
- If a user signed up but their profile was not created (trigger failed), they will not see data.
- Check the `profiles` table for their row. If missing, add it manually (see User Management above).

### Email Confirmation Not Arriving

1. Go to Supabase Dashboard > **Authentication > Providers > Email**.
2. Check the **SMTP Settings** section. If you are on the free plan, Supabase sends up to 4 emails per hour. If the limit is hit, emails will be delayed.
3. To bypass: go to **Authentication > Users**, find the user, click the three-dot menu, and select **Confirm user**.
4. Alternatively, disable email confirmation entirely under **Authentication > Providers > Email** by turning off "Confirm email."

### Deploy Fails with Permission Error

**Cause:** Git is not authenticated or the remote is wrong.

**Fix:**
1. Check the remote: `git remote -v`
2. Make sure you are logged into GitHub CLI or have a credential helper configured.
3. Try: `git push origin gh-pages` to test access.

---

## 6. Backup & Restore

### Export a Single Table (CSV)

**Supabase Dashboard UI:**
1. Go to **Table Editor**.
2. Select the table (e.g., `rounds`).
3. Click the **Export** button (top right, looks like a download icon).
4. Choose **CSV** and save the file.

### Export All Data via SQL

Run each of these in the **SQL Editor** and copy the results:

```sql
-- Export all profiles
SELECT * FROM public.profiles;

-- Export all courses
SELECT * FROM public.courses;

-- Export all rounds
SELECT * FROM public.rounds;

-- Export all hole scores
SELECT * FROM public.hole_scores;

-- Export all leagues
SELECT * FROM public.leagues;

-- Export all league members
SELECT * FROM public.league_members;
```

Click the **Download CSV** button in the SQL Editor results pane to save each result.

### Full Database Backup (pg_dump)

If you have the Supabase CLI installed or direct database access:

```bash
# Find your database connection string in Supabase Dashboard > Settings > Database
# Under "Connection string" > "URI", copy it, then run:
pg_dump "postgresql://postgres:[YOUR-PASSWORD]@db.[YOUR-PROJECT-REF].supabase.co:5432/postgres" > backup.sql
```

This creates a complete SQL backup file.

### Restore from Backup

**Restore from CSV (one table at a time):**
1. Go to **Table Editor** in Supabase Dashboard.
2. Select the target table.
3. Click **Import data** (or **Insert row** > **Import from CSV**).
4. Upload the CSV file.

**Restore from SQL dump:**
1. Go to **SQL Editor** in Supabase Dashboard.
2. Paste the contents of your backup file (or relevant portions).
3. Click **Run**.

**Important:** If restoring to a table that already has data, you may want to truncate it first to avoid duplicates:
```sql
TRUNCATE public.rounds CASCADE;
-- Then import
```

### Scheduled Backup Reminder

There is no built-in scheduled backup on the Supabase free plan. Set a calendar reminder to export your data monthly using the CSV method above.

---

## 7. Supabase Dashboard Quick Reference

After logging in at https://supabase.com/dashboard, select your GolfTracker project. Here is where to find things:

| What You Need | Where to Find It |
|---|---|
| **Table Editor** (view/edit data) | Left sidebar > **Table Editor** |
| **SQL Editor** (run SQL commands) | Left sidebar > **SQL Editor** |
| **Auth Users** (manage accounts) | Left sidebar > **Authentication** > **Users** |
| **Auth Settings** (email config, providers) | Left sidebar > **Authentication** > **Providers** |
| **URL Configuration** (redirect URLs) | Left sidebar > **Authentication** > **URL Configuration** |
| **API Keys** (anon key, service key) | Left sidebar > **Settings** > **API** |
| **Database Settings** (connection string) | Left sidebar > **Settings** > **Database** |
| **Edge Functions** | Left sidebar > **Edge Functions** |
| **Logs** (API, auth, database) | Left sidebar > **Logs** |
| **Storage** (file uploads) | Left sidebar > **Storage** |
| **Project Settings** | Left sidebar > **Settings** > **General** |

### Finding Your API Keys

1. Go to **Settings > API** in the left sidebar.
2. **Project URL** -- this is your `VITE_SUPABASE_URL`.
3. **anon public key** -- this is your `VITE_SUPABASE_ANON_KEY`. Safe to expose in frontend code.
4. **service_role key** -- this is a secret admin key. Never put this in frontend code or commit it to git.

---

## 8. Local Development

### Prerequisites

- **Node.js** (version 18 or higher) installed on your PC
- **npm** comes with Node.js
- A terminal (Git Bash, PowerShell, or Windows Terminal)

### Running the App Locally

Open a terminal and navigate to the project folder:

```bash
cd C:/Users/lukem/ClaudeAppDev/GOLF
```

Install dependencies (only needed the first time or after adding new packages):

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The app will be available at `http://localhost:5173/Golfing/`. The terminal will show the exact URL. Changes to source code will update automatically in the browser (hot reload).

To stop the server, press `Ctrl + C` in the terminal.

### Making Code Changes

1. Open the project folder in your code editor (VS Code recommended).
2. Source code is in the `src/` folder:
   - `src/pages/` -- each page of the app
   - `src/components/` -- reusable UI pieces
   - `src/contexts/` -- auth and app state
   - `src/lib/` -- Supabase client configuration
   - `src/types/` -- TypeScript type definitions
3. Save your changes. The browser updates automatically if the dev server is running.
4. When ready to go live, deploy with `npm run deploy`.

### Testing Before Deploying

```bash
# Build the app (same as what deploy does)
npm run build

# Preview the built version locally
npm run preview
```

This lets you test the exact build that will be deployed before pushing it live.

### Running the Linter (Code Quality Check)

```bash
npm run lint
```

This checks for common code issues. Fix any errors before deploying.

---

## 9. Environment Setup Reference

### The `.env` File (Project Root)

This file lives at `C:\Users\lukem\ClaudeAppDev\GOLF\.env` and contains secrets that are baked into the app at build time. It is NOT committed to git.

**Required contents:**
```
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

**Where to get these values:**
1. Go to Supabase Dashboard > **Settings > API**.
2. Copy the **Project URL** into `VITE_SUPABASE_URL`.
3. Copy the **anon public** key into `VITE_SUPABASE_ANON_KEY`.

**Important:** After changing `.env`, you must restart the dev server (`Ctrl+C` then `npm run dev`) or rebuild and redeploy (`npm run deploy`) for changes to take effect.

### Supabase Settings to Configure

| Setting | Location | What to Set |
|---|---|---|
| **Site URL** | Authentication > URL Configuration | `https://mrmidniteowl.github.io/Golfing/` |
| **Redirect URLs** | Authentication > URL Configuration | Add `https://mrmidniteowl.github.io/Golfing/` and `http://localhost:5173/Golfing/` (for local dev) |
| **Email Confirmation** | Authentication > Providers > Email | Enable or disable "Confirm email" based on preference |
| **SMTP** (optional) | Authentication > Providers > Email > SMTP | Configure a custom email provider for higher send limits |

### GitHub Repository Settings

| Setting | Location | What to Set |
|---|---|---|
| **GitHub Pages source** | Repo > Settings > Pages | Branch: `gh-pages`, folder: `/ (root)` |
| **Custom domain** (optional) | Repo > Settings > Pages | Your custom domain |
| **Visibility** | Repo > Settings > General | Public (required for free GitHub Pages) |

### Vite Config (`vite.config.ts`)

The `base` path must match your GitHub repo name:

```ts
const GITHUB_REPO_NAME = '/Golfing/'
```

If you set up a custom domain, change this to `'/'`.

---

## Quick Command Cheat Sheet

| Task | Command / Location |
|---|---|
| Run locally | `npm run dev` (from project folder) |
| Deploy to live site | `npm run deploy` (from project folder) |
| Build without deploying | `npm run build` (from project folder) |
| Preview built app | `npm run preview` (from project folder) |
| Run SQL commands | Supabase Dashboard > SQL Editor |
| Manage users | Supabase Dashboard > Authentication > Users |
| View/edit data | Supabase Dashboard > Table Editor |
| Check API keys | Supabase Dashboard > Settings > API |
| Check deploy status | GitHub repo > Actions tab |
