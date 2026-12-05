# TripSplit – setup (about 20 minutes)
1. Create a free project at supabase.com. In **SQL Editor**, run these files one at a time, in order:
   `supabase/schema.sql`, `002_payments_hardening.sql`, `003_invites.sql`.
2. In Supabase: **Project Settings → API**. Copy the Project URL and the anon public key.
3. Copy `.env.example` to `.env` and paste those two values in.
4. Install Node.js (nodejs.org, LTS). In this folder run `npm install`, then `npm run dev`, and open the address it prints.
5. In Supabase **Authentication → URL Configuration**, add `http://localhost:5173` (and later your Vercel address).
6. Deploy: push the folder to GitHub, import it at vercel.com, and add the same two values under Environment Variables.
