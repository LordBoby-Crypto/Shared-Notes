# Shared Notes

Private shared notes and checklists for Zach and Shanon. This is an installable iPhone-first PWA using Supabase Auth, Postgres, Row Level Security, and Realtime.

## Environment variables

Create `.env.local` locally or configure these in Vercel:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_PUBLISHABLE_KEY`

Both values are public client configuration. Never add a Supabase service-role key to this project.

## Run

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```
