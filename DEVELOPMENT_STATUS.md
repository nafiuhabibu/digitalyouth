# DI4Y implementation status

The selected workspace did not contain a checkout. Development is in a new Git repository.

## Architecture and phase gates

App Router server components render public content. Supabase Auth owns identities and the server uses cookie-based sessions. PostgreSQL owns publication and permissions. Public listings only expose published records. Privileged access requires a role grant and an MFA-verified session. Forms use server validation and structured responses.

1. [ ] Foundation and public site, authentication, permissions, database and editorial controls
2. [ ] Community engagement
3. [ ] Fundraising and accountability
4. [ ] Academy, certificates and competitions
5. [ ] MEAL, safeguarding, localisation and deployment readiness

## Phase 1 database design

Profiles reference Supabase Auth. Roles and permissions use many-to-many grants. Programme categories contain programme records. Editorial content uses typed records with unique slugs. Contact and newsletter submissions are private and stored through restricted database functions.

## Permission matrix

Anonymous visitors can read public content and submit validated public forms. Members can read their own profile. Content Editors can manage drafts. Administrators can publish and archive. Super Administrators also own role administration through a controlled database bootstrap. Other requested roles start without access until their workflows are implemented.

## Design system

Use DI4Y navy, emerald and gold, editorial serif headlines, legible sans-serif UI, warm neutral sections and Nigerian digital education photography. Use visible keyboard focus, semantic headings, mobile navigation and reduced-motion support.

## Implemented in the initial increment

- Responsive public site, section navigation, programme category listings, published editorial detail pages, SEO metadata, sitemap and robots configuration.
- Supabase Auth integration for registration, confirmation, sign-in, sign-out, password recovery and TOTP. Admin pages check database permissions and require an MFA-verified session.
- Database-backed CMS with plain text and Markdown with draft, publish, archive and restore controls, recent revision history, scheduled publication, editorial search and pagination.
- Programme category management and programme status, dates, location, objectives and eligibility fields.
- Editable homepage headline and introduction, primary and secondary buttons, text branding and main-menu section visibility.
- Contact submission and protected contact inbox. Newsletter consent capture.
- Migration files, role bootstrap, local and deployment instructions, operations and recovery documentation.

## Outstanding scope

- Phase 1 completion includes managed uploads and brand artwork, inline rich-text editing, configurable page visibility, full revisions interface and remaining media workflows.
- Phase 2 includes applications and beneficiary records, volunteer assignments, event registration, opportunity verification and alerts, partnership records and newsletter delivery and unsubscribe.
- Phase 3 includes verified donations, campaigns, donor receipts, reconciliation, finance and approved transparency document workflows.
- Phase 4 includes LMS, assessments, issue and verify certificates and competition operations.
- Phase 5 includes verified MEAL reporting, safeguarding workflows, Hausa language support, privacy rights and retention tooling and a formal production review.

The public preview runs without hosted Supabase credentials. The preview shows no verified impact figures, published testimonials or financial records, and its submission and sign-in actions explain the unavailable service. Hosted production configuration still requires the organisation's project credentials and domain approval.

## Verification

Local integration verification used disposable PostgreSQL, Supabase Auth, PostgREST and mail capture. The full Supabase CLI stack could not start in the Cloud runtime because of its Docker storage footprint. No organisational records or production credentials were used.

- Database tests cover MFA and role enforcement, draft isolation and publication, scheduled publication, profile isolation, contact privacy and rate limits, newsletter consent and idempotency, and website settings permissions.
- Browser tests cover four viewport widths, programme navigation, anonymous admin access and contact submission states.
- The local connected system exercised registration and mail confirmation, authenticator enrollment, MFA-gated admin access, MFA password recovery, drafting and publishing, and private inbox delivery.
- Automated axe checks detected no WCAG A/AA violations on the homepage, programme listing, contact page, sign-in page and anonymous admin gate at desktop width. Full assistive technology and manual accessibility review remain pending.
- Dependency audit reported zero known vulnerabilities at the time of review. An independent security assessment and production bot protection are outstanding.
