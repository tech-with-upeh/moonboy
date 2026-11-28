# Moonboy Newsletter

A personal blog built with Next.js (App Router) and TypeScript, with a public
reading experience and a database-backed admin dashboard.

The site uses periwinkle "day sky" styling, a script wordmark, and a hand-drawn
masthead mark. Content, likes, comments, views, and reusable drafts are stored
in PostgreSQL via Prisma. Images are uploaded to Backblaze B2 and served through
a Cloudflare Worker cache.

## Stack

- **Framework:** Next.js 14 (App Router), React 18, TypeScript
- **Styling:** Tailwind CSS, CSS variables for the palette
- **Fonts:** `@fontsource` WindSong (script), Lora (body), Libre Baskerville (UI)
- **Database:** PostgreSQL with Prisma
- **Editor:** Tiptap 2
- **Auth:** custom HMAC-signed admin session cookie + bcrypt password hashes
- **Storage:** Backblaze B2 (S3-compatible) + Cloudflare Worker image cache

## Features

### Public site

- Homepage with the featured block and the latest posts
- Post pages with rich-text content, cover art, likes, comments, and sharing
- Category pages: `musings`, `thoughts`, `poetry`, `stories`, `playlists`
- About and privacy pages
- Light/dark CSS palette (see the theme note below)
- Per-visitor likes backed by a cookie, not `localStorage`
- Persisted comments with spam checks and moderation
- View/read analytics recorded per post

### Admin dashboard

Available under `/admin` after signing in at `/login`:

- `/admin` — overview, totals, engagement, recent posts/comments
- `/admin/posts` — list, filter, hide/show, edit, and delete posts
- `/admin/posts/new` — create a post
- `/admin/posts/edit?id=...` — edit a post
- `/admin/editor` — reusable drafts/content, optionally sent into a new post
- `/admin/featured` — edit the homepage featured block
- `/admin/analytics` — totals, engagement split, top posts
- `/admin/comments` — approve, reject, or delete comments
- `/admin/settings` — change the admin password

## Project structure

```
app/
  layout.tsx                     root layout, fonts, global theme script
  globals.css                    palette, article styles, homepage section styles
  (site)/
    layout.tsx                   public shell (Header)
    page.tsx                     homepage: featured block + latest posts
    [slug]/page.tsx              post page
    category/[category]/page.tsx category listing
    about-me/page.tsx
    privacy-policy/page.tsx
    login/page.tsx               admin sign-in
    not-found.tsx
    bg/[n]/page.tsx              background preview route for the homepage block
  admin/
    layout.tsx                   authenticated dashboard shell
    page.tsx ...                 dashboard pages
  api/
    admin/                       auth, posts, editor, images, comments, settings
    social/                      likes, comments, views, read events
components/
  Header.tsx, Footer.tsx, ArticleCard.tsx, Cover.tsx
  FeaturedPost.tsx               homepage featured block (localStorage-backed)
  PostEditor.tsx, RichTextEditor.tsx
  LikeButton.tsx, Comments.tsx, PostAnalytics.tsx, ShareButtons.tsx
  admin/                         Sidebar, StatCard, Donut, BarList, etc.
lib/
  db.ts                          Prisma client singleton
  auth.ts                        session signing/verification
  admin.ts                       post/comment/total queries for pages and admin
  posts.ts                       post types, categories, row mapping
  b2.ts                          B2 client and URL helpers
  visitor.ts                     visitor cookie helper
  social.ts                      legacy seed fallback for initial comment/like counts
  featuredPost.ts                featured block type, defaults, storage key
prisma/
  schema.prisma                  database schema
  migrations/                    SQL migrations
  seed.js                        initial admin + sample posts
cloudflare/
  images-worker.js               B2 image proxy/cache running on Cloudflare
public/
  ...                            masthead, footer landscape, cover backgrounds
middleware.ts                    protects /login and /admin/*
```

## Getting started

### 1. Install dependencies

```bash
npm install
```

`postinstall` runs `prisma generate`.

### 2. Configure the environment

Copy the example file and fill it in:

```bash
cp .env.example .env
```

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `ADMIN_SESSION_SECRET` | Yes | Secret used to sign admin session cookies |
| `ADMIN_EMAIL` | For seeding | Initial admin email |
| `ADMIN_PASSWORD` | For seeding | Initial admin password |
| `ADMIN_NAME` | No | Initial admin display name (defaults to `Moonboy`) |
| `NEXT_PUBLIC_SITE_URL` | No | Base URL used by share links (falls back to `https://moonboynewsletter.com`) |
| `NEXT_PUBLIC_IMAGE_HOST` | For uploads | Public CDN hostname for B2 images; also used by `next/image` |
| `B2_KEY_ID` | For uploads | Backblaze B2 key ID |
| `B2_APP_KEY` | For uploads | Backblaze B2 application key |
| `B2_BUCKET` | For uploads | B2 bucket name |
| `B2_REGION` | For uploads | B2 region, e.g. `us-west-004` |
| `B2_ENDPOINT` | For uploads | B2 S3 endpoint |
| `B2_PUBLIC_BASE_URL` | For the Worker | Public B2 origin the Cloudflare Worker proxies |

`.env` is gitignored.

### 3. Set up the database

```bash
npm run db:migrate
npm run db:seed
```

The seed is idempotent: it upserts the admin account and sample posts. Re-running
it updates the admin password to the current `ADMIN_PASSWORD`.

### 4. Run the app

```bash
npm run dev
```

Open <http://localhost:3000>. The admin sign-in is at
<http://localhost:3000/login>.

## Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the Next.js dev server |
| `npm run build` | Apply migrations (`prisma migrate deploy`) then build |
| `npm run start` | Start the production server |
| `npm run lint` | Run Next.js lint |
| `npm run db:generate` | Generate the Prisma client |
| `npm run db:migrate` | Create/apply a dev migration |
| `npm run db:seed` | Seed the admin account and sample posts |

## Authentication

- Admin credentials live in the `Admin` table; passwords are hashed with bcrypt.
- Signing in sets an HTTP-only `moonboy_admin_session` cookie.
- The cookie contains a signed payload (`adminId`, expiry) and is valid for 7 days.
- `middleware.ts` protects `/login` and `/admin/*`.
- `app/admin/layout.tsx` also verifies the session server-side.
- Password changes happen at `/admin/settings`.

## Posts and the editor

- Post content is stored as HTML produced by Tiptap and rendered with
  `dangerouslySetInnerHTML`. Only authenticated admins can author it.
- A post has a category, optional excerpt, cover style or uploaded cover image,
  publish date, read time, favorite flag, and published flag.
- Cover art can be one of the built-in SVG variants (`botanical`,
  `handwritten`, `moonlight`, `polaroid`, `vinyl`, `linen`, `wildflower`,
  `dusk`) or an uploaded image.
- Cover images picked in the editor are held locally and uploaded only when the
  post is saved, so abandoned edits do not leave orphaned files.
- Deleting a post, swapping a cover, or removing an image from the body cleans
  up B2 objects that are no longer referenced by any post.
- Reusable drafts and finished writing are stored in `SavedContent` and can be
  opened at `/admin/editor` or sent into `/admin/posts/new?contentId=...`.

## Comments, likes, and analytics

- Likes are one row per `(postId, visitorId)` and are toggled from the post page.
- Comments are limited to 3 per visitor/IP per 10 minutes, capped at 80-character
  names and 2,000-character bodies, checked for repeated text/link spam, and
  marked `PENDING` when suspected spam.
- Approved comments are public; pending/rejected comments appear only in the
  admin moderation list.
- `PostView` and `PostEvent` rows record views, likes, unlikes, comments, and
  read start/complete events. The current dashboard surfaces likes and comments
  only; the event tables are available for richer analytics later.
- The client sends `view` on mount, `read_start` after 1 second, and
  `read_complete` after 30 seconds.

## Images and the CDN

- Admin uploads accept JPEG, PNG, WebP, and GIF up to 10 MB.
- Objects are stored under `posts/<year>/<uuid>.<ext>` in the B2 bucket.
- Public URLs are built as `https://<NEXT_PUBLIC_IMAGE_HOST>/<key>`.
- `cloudflare/images-worker.js` proxies requests to `B2_PUBLIC_BASE_URL`, caches
  successful `GET`/`HEAD` responses, and sets a one-year immutable cache header.
- `NEXT_PUBLIC_IMAGE_HOST` must be set before building so `next.config.js` can
  allow the host in `next/image` `remotePatterns`.

## Deployment notes

- Use a managed PostgreSQL instance and run the build command, which applies
  pending migrations before compiling Next.js.
- Set all required environment variables in the hosting environment, including
  the B2 and CDN values.
- Deploy the Cloudflare Worker separately and point `NEXT_PUBLIC_IMAGE_HOST` at
  its hostname (or at another B2 public origin).
- The app currently renders most public pages dynamically (`force-dynamic`).

## Current limitations

These are known gaps in the current implementation rather than intended design:

- The root layout removes the `dark` class and `moonboy-theme` from storage on
  every load, so the dark palette is not currently reachable.
- The Header's "Search directory" input is presentational only.
- The homepage featured block is stored in each browser's `localStorage`
  (`moonboy-featured-post`), so edits at `/admin/featured` are not shared across
  visitors or devices. The admin save also silently ignores `localStorage`
  quota errors.
- The admin dashboard's analytics use likes/comments; `PostView` and `PostEvent`
  data is recorded but not yet displayed.
- Some author display text is hardcoded (`Jaylynne` in `PostMeta`, `Moonboy` in
  the admin shell) rather than read from the database.
- `/bg/[n]` is a preview route for the four homepage background images. The
  `/bg/3` route points at `/box3.jpg`, while the checked-in file is
  `box3.JPG`, which will fail on case-sensitive hosting.
- Footer rendering is inconsistent: some pages include it explicitly, others do
  not, and the decorative left/right images are currently hidden.
