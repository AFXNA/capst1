# Disclosure of AI usage
To develop this project, Claude CLI (Anthropic) was used to debug, suggest, and design the project. All AI output was reviewed by the team and all application code was tested by the team before making changes.

# Item Inventory Management System
This is a Capstone 1 project repository.

A React + Vite app for tracking IT equipment inventory (add/edit/delete items, search, status stats). Equipment data is stored in PostgreSQL. Only admin users have the privilige to change what is in the inventory (add/edit/delete items, search, status). Non-admin users are only granted to search equipments and see the current status of the available equipments. 

# Item Inventory Management System

Capstone 1 project by team **Honorable C Code**. Repository: https://github.com/AFXNA/capst1

A React + Vite web app for tracking IT equipment inventory, such as in a small business IT department or a computer lab. Data is stored in PostgreSQL through Supabase.

- **Admin users** can add, edit, delete and CSV-import items.
- **Viewer (non-admin) users** can search items and see their status.
- Every user sees the status stats, CSV export, and a warning when an item has 5 or fewer units.

## Disclosure of AI usage

Claude (Anthropic) was used to help debug, suggest and design parts of this project. The team reviewed all AI output and tested all application code before making changes.

## Requirements

- Node.js 20.19+ or 22.12+ (Vite 8 needs one of these) and npm
- A free Supabase project (https://supabase.com) for the database

## 1. Set up the database (Supabase)

In your Supabase project, open the **SQL Editor** and run this script. It creates the two tables the app uses, plus one admin account you can use for the demo.

```sql
create table public."Items" (
  id          bigint generated always as identity primary key,
  "itemName"  text not null,
  category    text,
  serial      text,
  status      text default 'Available',   -- Available | Assigned | In Repair
  assignee    text,
  quantity    integer default 1,
  "dateAdded" timestamptz default now()
);

create table public.users (
  username        text primary key,
  password        text not null,
  adminprivilige  integer default 0       -- 1 = admin, 0 = viewer
);

-- Demo admin account (change the password if you like)
insert into public.users (username, password, adminprivilige)
values ('admin', 'admin123', 1);

-- The app talks to the database with the public (publishable) key, so allow it
-- to read and write these tables. This is for demo and grading only.
alter table public."Items" enable row level security;
alter table public.users   enable row level security;
create policy "demo all access" on public."Items" for all using (true) with check (true);
create policy "demo all access" on public.users   for all using (true) with check (true);
```

Column names are case-sensitive (`"Items"`, `"itemName"`, `"dateAdded"`), so keep the quotes.

## 2. Configure environment variables

Fill in your values from Supabase (**Project Settings → API**):

```
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_publishable_or_anon_key
```

## 3. Install and run

```bash
npm install --force
npm run dev
```

`--force` is needed because `@vitejs/plugin-react` 4.x lists Vite 4–7 as peers and this project uses Vite 8. A plain `npm install` stops with an `ERESOLVE` error, but with `--force` the app installs and builds fine.

## Production build

```bash
npm run build     # outputs to dist/
npm run preview   # serves the built app locally
```

## Project structure

```
index.html              page shell
vite.config.js          Vite + React plugin
src/main.jsx            React entry point
src/App.jsx             main layout, search, admin/viewer logic
src/supabaseClient.js   Supabase client (reads the .env values)
src/useAuth.js          sign up / log in / session
src/useItems.js         load, add, update, delete, import items
src/csv.js              CSV import/export helpers
src/components/         Auth, ItemForm, ItemsTable, Stats, ImportExport
src/styles.css          styles
```

## Known limitations

Passwords are stored and checked as plain text in the `users` table, and the demo policies above give the public key full access.
