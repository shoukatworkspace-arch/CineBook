# CineBook – Stage 1: Project Inspection and Planning

Status: **planning only. No application code has been written, no Supabase project has been created, nothing has been deployed.**
Next step: wait for your approval, then Stage 2.

---

## 1. Project assessment (what exists today)

I inspected the current project folder (`CineBook-FullStack`, 27 files, about 800 lines of code, not a Git repository yet).

| Area | What exists | Verdict for the new specification |
|---|---|---|
| Frontend | 6 static pages (`index, movies, movie, booking, payment, confirmation`), one CSS file, vanilla JS (`app.js`, `store.js`, `rules.js`, `data.js`) | Good start; matches the "plain HTML/CSS/JS" rule. Needs splitting into the new modular structure. |
| Backend | Node.js + Express (`server.js`) | **Does not match** the new spec (Supabase). Cannot be hosted on Netlify/Vercel static hosting. |
| Database | A JSON file (`data/bookings.json`) plus fake movie data in `data.js` and `localStorage` fallback | **Not allowed** by the new spec (persistent database only). Free hosts also erase this file. |
| Authentication | None | Must be built (Supabase Auth). |
| Admin | Only a key-protected API route | Must be built (roles + RLS). |
| Payment | Simulation (card / JazzCash / Easypaisa / cash) | Idea is kept, but the simulation must move into the database/server side. |
| Posters | 6 generated fictional posters | Reusable as sample data. |

**Decision proposed:** do not delete anything. Move the working demo to a `legacy-demo/` folder (or a Git branch `demo-v1`) and build the new version beside it in the clean structure from section 3. Reuse: poster images, colour ideas, the seat-map layout idea (8 rows x 10 seats), the 5-minute hold idea and the payment-method screens.

### Important scope check (please read)
Your approved ICT proposal (Movie Ticket Booking Website) describes a **front-end demo with no live database, no real-time booking and no payment processing**. This new specification is a much larger **full-stack system** (login, roles, database, admin dashboard, secure booking). That is a good learning project, but:
- confirm with your instructor/group that the extra scope is acceptable for the ICT submission, and
- decide what the minimum version for the deadline is (suggested: Stages 2 to 6; admin and reports can be a second phase).

---

## 2. Application architecture

```
 Browser (HTML + CSS + vanilla JS ES modules)
        |  uses the public "anon" key + the user's login token (JWT)
        v
 Supabase
   |- Auth (GoTrue)        registration, login, email verification, password reset
   |- PostgREST API        reads: movies, cinemas, shows, own bookings (protected by RLS)
   |- RPC (SQL functions)  writes that must be atomic/secure: create_booking, pay_booking, cancel_booking
   |- PostgreSQL           tables, constraints, indexes, Row Level Security
   |- (later, optional) Edge Functions  real payment webhooks, e-mails
        ^
 Netlify / Vercel (static hosting)  serves the HTML/CSS/JS files only
```

Key design decisions and the reason for each:

1. **Booking logic lives in PostgreSQL functions, not in browser JavaScript.** The browser can only *ask*; the database decides. This also avoids needing Edge Functions (which use Deno/TypeScript) at the start, which keeps to your "no TypeScript" rule.
2. **Double-booking is prevented by the database itself** (a unique rule on show + seat, inside one transaction), so even two simultaneous clicks cannot both succeed.
3. **Users never write directly to `bookings`, `booking_seats` or `payments`.** They only call the functions. No UPDATE/INSERT policy exists for these tables for normal users.
4. **Admin rights come from a `role` column that users cannot change**, checked by the database (RLS + an `is_admin()` function), never by hiding buttons.
5. **The only JavaScript library is `@supabase/supabase-js`**, loaded as a pinned-version ES module from a CDN (no build tools needed). Everything else is native browser APIs.
6. **Configuration:** a static website cannot read `.env` files at run time. `js/config.js` holds the Supabase project URL and the **anon (public) key**. This is safe by design *only because RLS is enabled on every table*. The **service-role key must never appear in any frontend file or Git repository.** `.env.example` documents the values for the Supabase CLI and future functions.

### User roles and permissions

| Action | Visitor (not logged in) | Customer | Admin |
|---|---|---|---|
| View movies, cinemas, shows, seat availability | yes | yes | yes |
| Register / log in | yes | n/a | n/a |
| Edit own profile | no | yes | yes |
| Create booking (hold seats), pay, cancel own booking | no | yes | yes |
| View own bookings, tickets, payments | no | own only | own only |
| View all bookings, payments, reports | no | no | yes |
| Add / edit / delete movies, cinemas, screens, seats, shows | no | no | yes |
| Change a user's role | no | no | no (done manually in the Supabase dashboard) |

---

## 3. Recommended folder and file structure

Your proposed structure is used. Changes and reasons:

```
CineBook/
├── index.html
├── README.md   .gitignore   .env.example
├── pages/                      (as specified)
├── css/  style.css  responsive.css  components.css  pages/
├── js/
│   ├── config.js               public Supabase URL + anon key only
│   ├── supabaseClient.js       NEW: creates the one shared client
│   ├── main.js  auth.js  movies.js  cinemas.js  shows.js  seats.js
│   ├── booking.js  payments.js  profile.js  admin.js  validation.js  utils.js
│   └── components/             NEW: navbar.js, footer.js, movieCard.js (reusable UI pieces)
├── assets/ images/ icons/ posters/
├── supabase/
│   ├── migrations/             numbered SQL files (001_schema.sql, 002_rls.sql, 003_functions.sql ...)
│   ├── functions/              empty until real payments/e-mail are needed
│   ├── seed.sql                sample movies/cinemas/shows
│   └── tests/                  NEW: SQL tests for RLS and double-booking
├── docs/                       the 8 documents you listed
├── tests/                      JS test scripts (e.g. simultaneous booking test)
└── legacy-demo/                NEW: the current Express demo, kept untouched
```
Why the extra items: `supabaseClient.js` avoids creating many clients; `components/` avoids copying the navbar into 10 pages; `supabase/tests` is where security tests belong; `legacy-demo/` follows your rule not to delete working files.

Note: ES modules (`import ...`) do not run from `file://`. During development use VS Code **Live Server** (or `python -m http.server`).

---

## 4. Database schema and relationships

Full details are in `docs/database-design.md`. Summary:

`profiles` (1) ── (many) `bookings` ── (many) `booking_seats` ── (1) `seats`
`cinemas` (1) ── (many) `screens` (1) ── (many) `seats`
`movies` (1) ── (many) `shows` (many) ── (1) `screens`
`bookings` (many) ── (1) `shows`; `bookings` (1) ── (many) `payments`
`seat_categories` (1) ── (many) `seats` (added table: stores Standard / Gold / Premium price multipliers)

Rule that prevents double booking: **unique (show_id, seat_id) among active booking seats**.

---

## 5. Application feature roadmap (modules in build order)

1. Homepage and design system -> 2. Authentication -> 3. Movies and movie details -> 4. Cinemas, screens, shows -> 5. Seat selection -> 6. Booking and checkout -> 7. Payment simulation -> 8. Profile and booking history -> 9. Admin dashboard and reports -> 10. Testing, optimisation, deployment.

---

## 6. Tools and setup instructions (what you need to install/create)

| Tool | Purpose | Notes |
|---|---|---|
| VS Code + **Live Server** extension | Editing and local web server | Free |
| Git + a GitHub account | Version control | Free |
| Supabase account + 1 project | Database, auth | Free plan (limits below) |
| Netlify (or Vercel) account | Hosting | Free plan |
| Modern browser (Chrome/Edge) with DevTools | Testing | |
| Node.js (optional, later) | Supabase CLI and test scripts | Not needed for Stage 2 |

Setup order: install VS Code, Git, Live Server -> create GitHub account and an empty `cinebook` repository -> create Supabase project (choose the region closest to Pakistan that is offered) -> save the database password in a password manager -> copy the **Project URL** and **anon public key** (Settings -> API) only.

### Free-tier limits (checked on supabase.com/pricing and Netlify pages; confirm in your dashboards before relying on them)
- **Supabase Free:** 2 active projects, 500 MB database per project, 50,000 monthly active users, 5 GB egress, 1 GB file storage, **projects are paused after 1 week of inactivity**, no automatic backups on the free plan.
- **Netlify Free:** reported as about 100 GB bandwidth and 300 build minutes per month (Netlify changed to credit-based plans in 2025, so check the current numbers in your account). A site with no build step uses almost no build time.
- Practical risks: (1) the Supabase project pausing before your demo/viva (open the site a few days before and after long breaks; if paused, restore it from the dashboard); (2) no automatic backups, so keep the migration SQL files and `seed.sql` in GitHub; (3) Supabase's built-in e-mail sender is meant for testing and is heavily rate-limited, so for real e-mail verification at scale you must configure your own SMTP service (verify current limits in the Supabase docs).

---

## 7. Security plan

| Threat | Protection |
|---|---|
| Reading other users' bookings | RLS on every table: `user_id = auth.uid()` |
| User makes himself admin | `role` cannot be changed by users (trigger + no update policy); admin set manually in dashboard |
| Browser calls "pay" or edits price directly | No write policies on bookings/payments; price calculated inside the SQL function from the database, never from the browser |
| Double booking / race condition | Unique index on active (show, seat) + one transaction per booking |
| Abandoned holds blocking seats | `hold_expires_at`; the booking function expires old holds first |
| Leaked keys | Only anon key in the frontend; service-role key never in Git; `.gitignore` covers `.env` |
| SQL injection | Only the Supabase client and parameterised SQL functions; no string-built SQL |
| XSS from user text (names, reviews) | Insert with `textContent`, never `innerHTML` with user data; escape helper in `utils.js` |
| Weak passwords / account abuse | Supabase Auth: minimum password length, e-mail verification, rate limits; password reset flow |
| Invalid input | Validation in JS (for usability) **and** in the database (CHECK constraints and function checks) |
| SECURITY DEFINER misuse | Each function sets a fixed `search_path`, checks `auth.uid()` first, grants EXECUTE only to the `authenticated` role |
| Card data | Never stored. Payments are clearly labelled "Simulation". A real provider (e.g. Safepay, PayFast, JazzCash, Easypaisa merchant) is only added after its availability and merchant requirements in Pakistan are verified |
| Hosting | HTTPS (automatic), security headers via `netlify.toml`, no secrets in the repo |

---

## 8. Testing plan

| Type | What is tested | How |
|---|---|---|
| Manual feature tests | Every page and flow (see `docs/test-cases.md`, created in Stage 2 onward) | Checklist per stage |
| RLS tests | User A cannot read/modify user B's data; customer cannot call admin actions; visitor cannot book | SQL tests in `supabase/tests/` and manual checks with two accounts |
| Concurrency test | Two users book the same seat at the same moment: exactly one succeeds | Script firing parallel calls to the booking function (`tests/`) |
| Validation tests | Bad e-mail, short password, no seats, past show, 9+ seats | Browser and database level |
| Payment tests | Success, failure, timeout/expiry, repeated payment click | Simulation scenarios |
| Responsive tests | 360 px phone, 768 px tablet, 1280 px desktop | DevTools device mode + a real phone |
| Accessibility | Keyboard-only use, labels, contrast, alt text | Lighthouse + manual |
| Performance | Image sizes, caching, page weight | Lighthouse (target 90+ performance/accessibility) |
| Live tests | The deployed site end-to-end | After Stage 9 |

I will only report a test as passed when I have actually run it and seen the result.

---

## 9. Stage-by-stage implementation schedule

Estimates are in working sessions (one session = about 2 to 3 hours with me). They depend on your pace and on questions that come up.

| Stage | Main output | Approval gate | Estimate |
|---|---|---|---|
| 2 UI/UX + frontend foundation | Homepage, design system, navbar/footer, responsive layout, sample data | You review the design | 2 sessions |
| 3 Database + authentication | Supabase project, migrations, RLS, signup/login/reset | RLS tests pass | 2 to 3 sessions |
| 4 Movies, cinemas, shows | Real data from the database, search/filter, movie details, showtimes | | 2 sessions |
| 5 Seat selection + booking | Seat map, atomic booking function, double-booking test | Concurrency test passes | 2 to 3 sessions |
| 6 Payment + user dashboard | Payment simulation, history, tickets, cancellation | | 2 sessions |
| 7 Admin dashboard | Role-protected admin pages, CRUD, reports | | 2 to 3 sessions |
| 8 Testing + optimisation | Full test run, fixes, accessibility, speed, security review | | 1 to 2 sessions |
| 9 Deployment | GitHub, Netlify, production Supabase settings, live test, docs | | 1 session |

Suggested minimum for a course deadline: Stages 2 to 6 plus deployment. Admin dashboard and reports can follow.

---

## 10. Decisions I need from you before Stage 2

1. **Scope:** confirm the larger scope is acceptable for the ICT project (see section 1).
2. **Architecture:** approve Supabase + SQL functions (no Edge Functions at first, no Express server).
3. **Legacy demo:** approve moving the current Express demo into `legacy-demo/`.
4. **Business rules (my proposals):** seat hold time 10 minutes; maximum 8 seats per booking; cancellation allowed up to 2 hours before the show; currency PKR; seat categories Standard / Gold / Premium; show times chosen by the admin.
5. **Accounts:** you create the GitHub, Supabase and Netlify accounts yourself (I cannot create accounts or enter your passwords). In this chat I can write all files and run local tests, but I cannot push to your GitHub or deploy to your hosting.
6. **Poster images:** real film posters are copyrighted. Proposal: keep fictional movies and generated posters for the project, and only add real ones if you have permission or use a provider with proper licence/attribution.

Reply "Approved, start Stage 2" (with any changes) to continue.
