# Smart QR Restaurant (PWA) — Phase 1: Foundation

## Deploy (free tier, beginner steps)
1. **Supabase** (supabase.com, free): New project → save the DB password.
   SQL Editor → paste all of `supabase/schema.sql` → Run.
   Settings → API: copy *Project URL*, *anon key*, *service_role key*.
2. **Create owner login**: Authentication → Users → Add user (email+password).
   Then SQL Editor: `insert into profiles(id,full_name,role) values('<that user id>','Owner','owner');`
3. **GitHub**: create a repo, upload this folder's contents.
4. **Vercel** (vercel.com, free): Add New Project → import repo → Environment Variables: paste values from `.env.example` → Deploy. Vercel gives you an HTTPS URL.
5. Set `NEXT_PUBLIC_SITE_URL` to that URL and redeploy.
6. **Install on Android**: open the URL in Chrome → tap "Install app" (or ⋮ → Install app). Works without Play Store.
7. Replace icons in `public/icons/` (192, 512, maskable 512) with your logo; edit name/colors in `public/manifest.webmanifest`.

Local run: `npm install && cp .env.example .env.local && npm run dev`

## Status
Done: PWA (manifest, service worker, offline page, install button), full single-restaurant DB schema with RLS and realtime.
Next phases: 2 auth+admin menu/tables/QR · 3 customer ordering+tracking · 4 kitchen+staff · 5 Razorpay · 6 reviews/reports/WhatsApp.
