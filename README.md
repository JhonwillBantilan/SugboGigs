# SugboGigs

A mobile app that connects customers who need small jobs done (cleaning, laundry, errands, etc.) with local gig workers in Metro Cebu.

- **App:** React Native + Expo (SDK 58), Expo Router, JavaScript — folder `mobile/`
- **Backend:** Supabase (PostgreSQL, Auth, Row Level Security) — folder `supabase/`
- **Docs:** `docs/`

---

## 1. One-time setup

### A. Install tools (on the laptop that will run the project)
1. **Node.js LTS** – https://nodejs.org (check with `node -v`)
2. **VS Code** (already installed)
3. On every phone used for testing: install **Expo Go** from the Play Store / App Store.

### B. Create the Supabase database
1. Go to https://supabase.com → sign in → **New project**. Pick region **Southeast Asia (Singapore)**. Save the database password somewhere safe.
2. Open **SQL Editor → New query**. Paste the whole contents of `supabase/sugbogigs_setup.sql` and click **Run**. It should say "Success. No rows returned".
3. Do the same with `supabase/add_job_map.sql` (map pins) and `supabase/add_profile_photos.sql` (profile photos).
4. Check **Table Editor**: you should see 10 tables, and `categories` should have 9 rows.
5. Go to **Authentication → Sign In / Providers → Email** and turn **OFF "Confirm email"**.
   (Supabase's built-in email sender only allows a few emails per hour, which would block testing. This is listed as a limitation in the documentation.)

### C. Connect the app to Supabase
1. In Supabase go to **Project Settings → API Keys** (or **Data API**). Copy:
   - the **Project URL**
   - the **publishable** key (or the legacy **anon public** key)
   - ⚠️ Never copy the `service_role` / secret key into the app.
2. In `mobile/`, copy `.env.example` to a new file named `.env` and paste the values:
   ```
   EXPO_PUBLIC_SUPABASE_URL=https://xxxxxxxx.supabase.co
   EXPO_PUBLIC_SUPABASE_ANON_KEY=sb_publishable_xxxxxxxx
   ```

### D. Install and run
```powershell
cd mobile
npm install
npx expo start
```
Scan the QR code with **Expo Go** (Android) or the Camera app (iPhone). The phone and laptop must be on the **same Wi-Fi**.
If the phone can't connect (e.g. school Wi-Fi), use: `npx expo start --tunnel`

---

## 2. Create test accounts

1. In the app, register at least: **2 customers**, **2–3 gig workers**, and **1 extra account** for the admin.
2. Make the admin: in Supabase **SQL Editor** run (change the email):
   ```sql
   update public.profiles set role = 'admin'
   where id = (select id from auth.users where email = 'admin@example.com');
   ```
3. Log out and log in again with that account. You will see the admin tabs.

---

## 3. Full feature walkthrough (use this for testing and screenshots)

| Step | Who | Action |
|---|---|---|
| 1 | Customer | Post a Job → fill the form → Post Job |
| 2 | Worker | Find Jobs → search / filter → open the job → Apply |
| 3 | Customer | Alerts tab shows "New applicant" → My Jobs → job → View Applicants → Accept |
| 4 | Worker | Alerts shows "You got the job!" → My Jobs → Upcoming → the customer's phone number is now visible → Start Job |
| 5 | Customer | Job shows In Progress → Mark as Completed |
| 6 | Both | Rate Your Worker / Rate the Customer → stars + comment |
| 7 | Anyone | Open a user's profile → reviews and average rating are shown |
| 8 | Worker/Customer | Report a job or user |
| 9 | Admin | Dashboard → Reports → resolve; Users → suspend someone; Jobs → Remove Listing |
| 10 | Suspended user | Logs in → sees "Your account is suspended" |

---

## 4. Project structure

```
mobile/
  app/                     Screens (Expo Router: each file is a screen)
    (auth)/                welcome, login, register
    customer/              My Jobs, Post a Job, Alerts, Profile (bottom tabs)
    worker/                Find Jobs, Applications, My Jobs, Alerts, Profile
    admin/                 Dashboard, Users, Jobs, Reports, Profile
    job/[id]/              Job details, applicants, review
    user/[id].js           Public profile + reviews
    profile-edit.js, report.js, report-review/[id].js, suspended.js
  src/
    lib/supabase.js        Supabase connection
    context/AuthContext.js Login state, current user's profile
    services/              ALL database calls (jobs, applications, reviews, ...)
    components/            Reusable UI (Button, TextField, JobCard, StatusBadge, ...)
    hooks/                 useFocusLoader (reload data when a screen opens), useUnreadCount
    constants/             Colors, statuses, cities, options
    utils/                 Validation, formatting, friendly error messages
supabase/
  sugbogigs_setup.sql      Tables, constraints, security policies, functions, triggers, seed data
  add_job_map.sql          Map pins (run after the setup file)
  add_profile_photos.sql   Profile photos (run after the setup file)
```

## 5. Common problems

| Problem | Fix |
|---|---|
| "Missing Supabase settings" | `.env` file is missing or misnamed. Restart with `npx expo start -c` after creating it. |
| Registration fails: "Registration failed. Please check..." | The SQL setup was not run, or a field is invalid. Check Supabase → Logs → Postgres. |
| Lists are empty even though data exists | A security policy is blocking it. Confirm you are logged in as the right role. |
| Phone can't load the app | Same Wi-Fi, or run `npx expo start --tunnel`. |
| Supabase project "paused" | Free projects pause after inactivity. Open the dashboard and click **Restore**. |
