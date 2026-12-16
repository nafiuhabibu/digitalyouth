# Digital Inclusion for Youth Initiative

DI4Y is an English-first Next.js and Supabase application for digital inclusion in Nigeria. This repository contains the initial public site and editorial foundation. [Development status](DEVELOPMENT_STATUS.md) records the working features and outstanding modules.

## Local setup on Windows, macOS or Linux

Install Node.js 24 LTS, Git and Docker Desktop or a compatible Docker engine. Run these commands in PowerShell or a terminal from the repository.

```sh
npm ci
npx supabase start
npm run dev
```

Before starting Next.js with data enabled, copy `.env.example` to `.env.local`. Set `NEXT_PUBLIC_SITE_URL=http://localhost:3000` and copy the local API URL and publishable key shown by `npx supabase status`. Open `http://localhost:3000`. Supabase shows the local mail viewer URL. The public website can run with only Node.js if you leave both Supabase values blank.

`npx supabase start` applies migrations automatically on first run. Use `npx supabase migration up --local` to apply pending migrations to an existing database. Use `npx supabase db reset` only when you intend to erase a disposable local database and reapply its migrations and seed.

## Accounts and first super administrator

Visitors can use **Create account** in the navigation and confirm their email. Each new account starts as a Registered Member.

1. Register at `/account?mode=register` and verify the email address. Open the confirmation link in the same browser used for registration so the PKCE verifier is available.
2. From the Supabase SQL editor as the project owner, look up the verified Auth user by email. Confirm the UUID with the intended administrator.
3. Grant the role with the SQL below, using the confirmed UUID. Only the Supabase project owner should run this bootstrap.
4. Sign in, enrol an authenticator from the account page, verify the code and go to `/admin`.

```sql
insert into public.user_roles(user_id,role_name)
select id, 'super_administrator'
from auth.users
where id = 'REPLACE-WITH-VERIFIED-USER-UUID'::uuid and email_confirmed_at is not null
on conflict do nothing;
```

Open **Account access** under `/admin` to find a verified member by email and grant or revoke editorial access. Super administrator grants remain managed by the Supabase project owner through the SQL interface. The application uses a publishable key and the signed-in user session. Keep database credentials and Supabase secret keys out of Next.js.

## Content workflow

Editors can save and update drafts. Administrators can publish, archive and restore content and manage programme categories, site name, text brand, homepage button links and main-menu visibility. The website reads published content only. Plain-text bodies render through React escaping. Markdown supports headings, lists, links and emphasis while dropping inline HTML and embedded images. Published entries can be held until a specified date in Lagos time. Use the page slug `homepage-hero` to update the homepage headline and introduction. Use a slug such as `about-our-story` to update an existing section page. For now the homepage image and calls to action are part of the source.

The homepage hero and community gallery use three supplied photographs, preserved in their original aspect ratios and encoded as WebP. The programme category descriptions come from the project brief. Supabase starts without testimonials, verified impact metrics, partner records, donation records or programme achievements.

## Verification

```sh
npm run lint
npm run typecheck
npm test
npx playwright install chromium
npm run test:e2e
npm run build
npm audit
```

Run the Playwright suite with the database disconnected for read-only public preview checks, or against a disposable local database. In database mode the contact test writes to the local inbox. Never point automated tests at production.

## Source layout

| Directory | Contents |
| --- | --- |
| `app/` | App Router pages, authentication, admin and server actions |
| `components/` | Site layout, cards and shared forms |
| `lib/` | Supabase client, publication queries, validation and content metadata |
| `supabase/` | Local configuration, PostgreSQL migrations and seed |
| `tests/` | Database validation and browser tests |
| `docs/` | Architecture, access controls, API, deployment and recovery |

[Architecture and operations](docs/OPERATIONS.md)
