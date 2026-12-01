# Warszawski

Catalog website and admin panel for Warszawski, a wholesale eyeglass-frame distributor in Argentina. There is no online checkout: visitors browse the collection and contact the business through WhatsApp.

## Features

- Product catalog with collection pages by category (prescription and sunglasses), featured products on the home page and product pages with a color picker that switches the gallery to that color's images.
- Wholesale landing page and an editorial section (blog posts) managed from the admin.
- WhatsApp contact buttons with prefilled messages, tracked as Google Ads conversions through GA4 and Google Ads tags (loaded only when their IDs are set).
- Admin panel on a separate subdomain (host-based rewrite in `proxy.ts`): create, edit, reorder and delete products, upload images with drag-and-drop ordering, write editorial posts and edit page texts, images and store locations.
- Google Ads report dashboard in the admin, also shared with the client through a private token link (`/r/<token>`, not indexed).
- SEO: per-page metadata, sitemap, robots.txt, Open Graph image and JSON-LD (Organization, OpticalStore, WebSite).

## Tech stack

- Next.js 16 (App Router), React 19, TypeScript
- PostgreSQL with Drizzle ORM
- better-auth for admin authentication
- S3-compatible object storage for product images
- Tailwind CSS 4, shadcn/ui, dnd-kit, React Hook Form, Zod
- Vitest

## Getting started

Requires pnpm and Node 22 (drizzle-kit and the scripts load `.env.local` with Node's built-in env file support).

```bash
pnpm install
cp .env.example .env.local          # then fill in the values
pnpm db:push                        # apply lib/schema.ts to the database
pnpm create-admin <email> <password>
pnpm dev
```

Environment variables (see `.env.example`):

- Database: `DATABASE_URL`, `DATABASE_URL_SESSION` (used only by drizzle-kit), optional `DATABASE_SSL_CA`
- Auth: `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`
- Storage: `S3_ENDPOINT`, `S3_REGION`, `S3_BUCKET`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_PUBLIC_BASE_URL`
- Site: `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_WHATSAPP_NUMBER`
- Tracking: `NEXT_PUBLIC_GA_ID`, `NEXT_PUBLIC_GOOGLE_ADS_ID`, `NEXT_PUBLIC_GOOGLE_ADS_WHATSAPP_LABEL`
- Reports: `REPORTS_TOKEN`

Other scripts: `pnpm test` (Vitest), `pnpm build`.

## Project structure

```
app/(public)/   public pages: home, collection, product, wholesale, editorial, about
app/admin/      admin panel: products, editorial, content, reports
actions/        server actions for the admin
lib/            database schema and queries, auth, storage, SEO, analytics
scripts/        admin user creation and data migration scripts
tests/          Vitest suites
```
