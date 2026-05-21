# Project 52 🟢
### Transforming 64 kg → 52 kg

A personal fat-loss and habit tracking app with **Supabase cloud storage** + **Vercel deployment**.

---

## ✅ Features
- Dashboard with progress ring, streak counter, heatmap
- Daily habit tracker (11 habits, toggle on/off)
- Weight tracker with chart + BMI + ETA prediction
- Food journal with mood tracking
- Workout planner (plan tomorrow, complete today)
- Analytics with monthly breakdown + milestones
- Confetti on perfect habit days 🎉
- Works offline (localStorage fallback)
- Syncs to cloud on every save

---

## 🚀 Deploy to Vercel (5 minutes)

### Step 1 — Push to GitHub
1. Create a new repo at github.com (e.g. `project52`)
2. Upload both files: `index.html` and `vercel.json`
   - Click "Add file" → "Upload files"
   - Drag both files in → Commit

### Step 2 — Deploy on Vercel
1. Go to [vercel.com](https://vercel.com) → Sign up free with GitHub
2. Click **"Add New Project"**
3. Import your `project52` GitHub repo
4. Click **Deploy** (no settings needed — zero config)
5. Your app is live at `https://project52-xxx.vercel.app`

That's it. No build step, no environment variables needed.

---

## 🗄️ Supabase Setup (already done if you used the SQL below)

Run this SQL in your Supabase project → SQL Editor:

```sql
create table habits (
  id uuid default gen_random_uuid() primary key,
  date date unique not null,
  data jsonb not null default '{}',
  created_at timestamptz default now()
);

create table weights (
  id uuid default gen_random_uuid() primary key,
  date date unique not null,
  weight numeric not null,
  waist numeric,
  note text,
  created_at timestamptz default now()
);

create table cheat_days (
  id uuid default gen_random_uuid() primary key,
  month text unique not null,
  count integer default 0
);

create table food_logs (
  id uuid default gen_random_uuid() primary key,
  date date not null,
  meal_type text not null,
  content text not null,
  mood text,
  notes text,
  created_at timestamptz default now()
);

create table workouts (
  id uuid default gen_random_uuid() primary key,
  date date unique not null,
  title text not null,
  duration integer default 30,
  exercises jsonb default '[]',
  done boolean default false,
  skipped boolean default false,
  created_at timestamptz default now()
);

alter table habits enable row level security;
alter table weights enable row level security;
alter table cheat_days enable row level security;
alter table food_logs enable row level security;
alter table workouts enable row level security;

create policy "Allow all" on habits for all using (true) with check (true);
create policy "Allow all" on weights for all using (true) with check (true);
create policy "Allow all" on cheat_days for all using (true) with check (true);
create policy "Allow all" on food_logs for all using (true) with check (true);
create policy "Allow all" on workouts for all using (true) with check (true);
```

---

## 📱 Install as Mobile App (PWA)
- Open your Vercel URL in Safari (iPhone) or Chrome (Android)
- Tap "Share" → "Add to Home Screen"
- App icon appears on your home screen

---

## 🔧 Customization
- **Height for BMI**: search `HEIGHT_M` in index.html → change `1.68` to your height in metres
- **Start date for heatmap**: auto-calculates 5 months back from today
- **Goal weight**: currently `52 kg` — search `52` to change

---

## 💚 All Free
- Vercel: free static hosting, unlimited bandwidth
- Supabase: free tier = 500MB database, no credit card needed
