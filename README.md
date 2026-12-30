# Syllabify

A free learning platform for Nigerian university students and fresh graduates.
Students find their courses by university, department, level and semester, read
the notes in the browser, and see how far they have got.

Live site: <https://syllabify-lac.vercel.app>

## What it does

**Students**

- Sign up with email, a magic link, Google or GitHub
- Browse courses by university, department, level (100 to 600) and semester
- Read each module online. PDFs are shown page by page as watermarked images,
  so there is no download or print button
- Pick up digital skills courses, and trainee brochures for graduates
- Track progress on a dashboard: opening a material marks it as complete

**Admin**

- Create, publish, hide and delete courses
- Add PDFs, videos and written notes to a course, and drag them into order
- Manage universities and departments

Only the address in `ADMIN_EMAIL` can open `/admin`.

## Built with

- [Next.js 16](https://nextjs.org) (App Router), React 19, TypeScript
- [Supabase](https://supabase.com) for the database and sign-in
- [Cloudinary](https://cloudinary.com) for PDFs, videos and thumbnails
- Tailwind CSS v4 and shadcn/ui
- Hosted on [Vercel](https://vercel.com)

## Run it locally

You need Node.js 20.9 or newer.

1. Install the packages:

   ```bash
   npm install
   ```

2. Create a file called `.env.local` in the project folder and fill in the
   variables listed [below](#environment-variables).

3. Start the app and open <http://localhost:3000>:

   ```bash
   npm run dev
   ```

To look at the pages without a backend, set `NEXT_PUBLIC_SUPABASE_URL` to an
address containing the word `placeholder`, such as
`https://placeholder.supabase.co`. The app then skips sign-in checks and shows
empty lists. Never deploy with a placeholder value.

For the real thing, follow [SETUP.md](SETUP.md). It covers Supabase,
Cloudinary, sign-in providers and deployment.

## Environment variables

These go in `.env.local`. Git ignores that file; keep it that way, because it
holds secret keys.

| Variable | Used for |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase in the browser and on the server |
| `SUPABASE_SERVICE_ROLE_KEY` | Admin writes. Server only |
| `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` | Showing files |
| `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Signing uploads. Server only |
| `ADMIN_EMAIL` | The one account allowed into `/admin` |
| `NEXT_PUBLIC_APP_URL` | The address of the deployed site |
| `NEXT_PUBLIC_ADSENSE_*` | Optional, for ads |

## Database

Run the files in `supabase/migrations` in the Supabase SQL editor, in order:

| File | What it adds |
|---|---|
| `0001_init.sql` | Tables, access rules and the new-user trigger |
| `0002_universities.sql` | Universities and departments, with 101 universities filled in |
| `0003_tracks_and_kinds.sql` | Student and graduate tracks, and the kinds of course |
| `0004_levels_semesters.sql` | Level, semester and general (GST) courses |
| `0005_harden_profiles.sql` | Stops users from changing their own role. Do not skip it |

`supabase/seed.sql` adds a few demo courses and is optional.

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build for production |
| `npm start` | Run the production build |
| `npm run lint` | Check the code with ESLint |
| `npm run outlines` | Rebuild the course outlines from the NUC PDFs |

## Where things are

```
app/          Pages: landing, sign-in, student area, admin, upload API
components/   Interface parts, grouped by area
lib/          Data queries, server actions, Supabase and Cloudinary helpers
supabase/     Migrations and demo data
docs/         NUC curriculum notes and course outlines
scripts/      The script behind `npm run outlines`
types/        Database types
proxy.ts      Sign-in and admin checks before a page loads
```

## Course content

Courses follow the NUC Core Curriculum and Minimum Academic Standards (CCMAS),
which sets 70% of every degree programme in Nigeria. Each university adds its
own 30% and may use its own course codes.
[`docs/course-outlines`](docs/course-outlines/README.md) holds one outline per
department, 101 in all.

How a course is filed decides who sees it:

- **General courses** (GST, ENT) are marked as general and have no department.
- **Department courses** belong to one university and one department.
- Every university course has a level and a semester.
- Each module is its own PDF inside the course.

New courses can be saved as drafts and published later.

## Security

- Every table has row level security.
- Course and material changes go through server actions that check the admin
  email first. The service role key never reaches the browser.
- Cloudinary uploads are signed on the server.
- Sign-in, sign-up and magic links are rate limited.
- The reader removes the usual ways to save a file. It cannot stop screenshots.
