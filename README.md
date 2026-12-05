# FitFlow ⚡

A gym management web app with separate portals for **members**, **trainers**, and **admins**. Trainers build personalised workout plans, members log every set live, and the gym tracks attendance and memberships in one place.

**Live demo:** https://fit-flow-app-ej49.vercel.app

---

## Features

### Member portal
- Weekly workout timetable set by their trainer
- Set-by-set workout logger with live workout timer and 90s rest timer
- Timers and workout state survive page refresh and tab switches
- "Last time" column showing previous reps and weight per set
- Do any day's workout on any day (marked "Out of schedule")
- Progress charts: volume lifted, workout duration, strength per exercise, weekly sessions
- Membership page with days remaining and Razorpay checkout UI
- 3-day grace period after expiry, then access locks to the payment page only
- Change password from Settings

### Staff / trainer portal
- Dashboard of assigned members and their plans
- Plan builder: per-day exercises with sets, reps, weight, notes
- Assign plans to individual members with personal notes
- Add members by email, edit plan / expiry / status, remove members
- Attendance check-in with daily log

### Admin
- New staff sign up and wait for admin approval
- Team page to approve, reject, or revoke staff

---

## Tech stack

| Layer | Tech |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS, React Router v6, Recharts, lucide-react |
| Backend / DB | Supabase (PostgreSQL + Auth) |
| Payments | Razorpay (UI integrated, needs live keys) |
| Hosting | Vercel (auto-deploy from GitHub) |

---

## Getting started

### 1. Clone and install
```bash
git clone <your-repo-url>
cd fitflow
npm install
```

### 2. Set up Supabase
1. Create a project at [supabase.com](https://supabase.com)
2. In **SQL Editor**, run `supabase_schema.sql`
3. Then run the extra migrations below (added after the original schema)

```sql
alter table profiles add column if not exists email text;
alter table profiles add column if not exists is_admin boolean default false;
alter table profiles add column if not exists staff_status text;
alter table workout_plans add column if not exists trainer_notes text;
alter table workout_sessions add column if not exists day_name text;
alter table workout_sessions add column if not exists started_at timestamptz;

create or replace function handle_new_user()
returns trigger language plpgsql security definer set search_path = public as $$
begin
  insert into public.profiles (id, full_name, role, email, staff_status)
  values (
    new.id,
    coalesce(new.raw_user_meta_data->>'full_name', split_part(new.email, '@', 1)),
    coalesce(new.raw_user_meta_data->>'role', 'member'),
    new.email,
    new.raw_user_meta_data->>'staff_status'
  );
  return new;
exception when others then
  return new;
end;
$$;
```

### 3. Environment variables
Create `.env.local` in the project root:
```
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_RAZORPAY_KEY_ID=rzp_test_xxxxx   # optional until payments go live
```

### 4. Run
```bash
npm run dev
```
Open http://localhost:5173

### 5. Create the first admin
Sign up through the app as **Staff**, then in Supabase run:
```sql
update profiles
set is_admin = true, staff_status = 'approved'
where email = 'your-email@example.com';
```

---

## Project structure
```
src/
├── context/AuthContext.jsx      # session + profile state
├── lib/supabase.js              # Supabase client
├── pages/
│   ├── LoginPage.jsx            # sign in / sign up (member or staff)
│   ├── PendingApprovalPage.jsx  # shown to unapproved staff
│   ├── SettingsPage.jsx         # change password
│   ├── member/                  # Dashboard, Timetable, Workout, Progress, Membership
│   └── staff/                   # Dashboard, Members, Plans, Attendance, Team
└── App.jsx                      # routes + role guards
```

## Database
`profiles`, `workout_plans`, `plan_exercises`, `plan_assignments`, `workout_sessions`, `set_logs`, `attendance_log`

---

## Deploying to Vercel
1. Make sure `node_modules` and `.env.local` are in `.gitignore`
2. Push to GitHub and import the repo in Vercel (Vite preset)
3. Add the env vars above in Vercel project settings
4. In Supabase → Authentication → URL Configuration, set Site URL to your Vercel URL

---

## Known limitations / roadmap
- [ ] Row Level Security is relaxed on some tables for debugging and needs proper per-role policies before real-user launch
- [ ] Razorpay is in test mode: payment success doesn't yet update `membership_expiry` in the DB
- [ ] Android app packaging (Capacitor) for Play Store
- [ ] Terms of service and privacy policy
- [ ] Supabase free tier pauses after inactivity; upgrade for production

---

- sample logins:
- testmember3@gmail.com(email) - member3 (password)
- teststaff3@gmail.com(email) - staff3 (password)

## Author
Built by Narendra.
