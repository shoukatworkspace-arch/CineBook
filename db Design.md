# CineBook – Database Design (draft for approval)

PostgreSQL on Supabase. Naming: lowercase snake_case, plural table names, `id` uuid primary keys (except where noted), `created_at timestamptz default now()` on all tables.
This is the **design**; the SQL migration files are created in Stage 3.

## 1. Entity relationship diagram

```mermaid
erDiagram
  profiles ||--o{ bookings : "makes"
  movies ||--o{ shows : "is scheduled as"
  cinemas ||--o{ screens : "has"
  screens ||--o{ seats : "contains"
  screens ||--o{ shows : "hosts"
  seat_categories ||--o{ seats : "classifies"
  shows ||--o{ bookings : "is booked in"
  bookings ||--o{ booking_seats : "reserves"
  seats ||--o{ booking_seats : "is reserved as"
  shows ||--o{ booking_seats : "for"
  bookings ||--o{ payments : "is paid by"
```

## 2. Tables

### profiles (one row per Supabase auth user)
| Column | Type | Rules |
|---|---|---|
| id | uuid PK | FK -> auth.users(id) on delete cascade |
| full_name | text | required, 2 to 80 chars |
| phone | text | optional, format check |
| role | text | `customer` (default) or `admin`; **cannot be changed by the user** |
| created_at | timestamptz | |
A trigger creates the profile automatically when a user registers.

### movies
id, title, slug (unique), description, genres (text[]), duration_minutes (>0), language, rating_label (G/PG/PG-13...), release_date, status (`now_showing`, `coming_soon`, `archived`), poster_url, banner_url, trailer_url, cast_members (text[]), is_featured (bool), created_at.

### cinemas
id, name (unique per city), city, address, phone, created_at.

### screens
id, cinema_id FK, name (e.g. "Screen 1"), screen_type (`standard`, `imax`, `3d`...), unique(cinema_id, name).

### seat_categories (added table)
id, name (`standard`, `gold`, `premium`), price_multiplier numeric (1.0 / 1.25 / 1.6).

### seats
id, screen_id FK, row_label (A..), seat_number (int), category_id FK, is_active (bool), unique(screen_id, row_label, seat_number).

### shows
id, movie_id FK, screen_id FK, starts_at timestamptz, base_price numeric(10,2) >= 0, status (`scheduled`, `cancelled`, `completed`), created_at.
Constraints: no two shows overlapping on the same screen (exclusion constraint or function check); index on (movie_id, starts_at) and (screen_id, starts_at).

### bookings
id, reference (unique, e.g. `CB-7F3K9Q`), user_id FK -> profiles, show_id FK, status (`pending`, `confirmed`, `cancelled`, `expired`), total_amount numeric(10,2), hold_expires_at timestamptz, created_at, confirmed_at, cancelled_at.
Index on (user_id, created_at desc) and (show_id, status).

### booking_seats
id, booking_id FK (on delete cascade), show_id FK, seat_id FK, price numeric(10,2), **is_active boolean** (true while the booking is pending or confirmed).
**Key rule:** `CREATE UNIQUE INDEX ... ON booking_seats (show_id, seat_id) WHERE is_active` -> the same seat cannot be active twice for the same show. When a booking is cancelled or expires, `is_active` becomes false and the seat is free again.
`show_id` is stored here (it duplicates bookings.show_id) so that the unique rule can be enforced by one index; a check keeps both values consistent.

### payments
id, booking_id FK, amount numeric(10,2), method (`card`, `jazzcash`, `easypaisa`, `cash`), status (`pending`, `succeeded`, `failed`, `refunded`), provider (`simulation` for now), provider_reference, failure_reason, created_at.
Never stores card numbers, CVV or OTP.

## 3. Status lifecycles
- **booking:** `pending` -> `confirmed` (payment succeeded) | `expired` (hold time passed) | `cancelled` (user/admin).
- **payment:** `pending` -> `succeeded` | `failed`; a cancelled paid booking creates a simulated `refunded` status.
- **show:** `scheduled` -> `completed` | `cancelled`.

## 4. Database functions (the only way to write booking data)
| Function | Who may call | What it does |
|---|---|---|
| `get_show_seats(show_id)` | everyone | Returns every seat of the show with `available` / `booked` and its price. Does not reveal who booked. |
| `create_booking(show_id, seat_ids[])` | logged-in users | In one transaction: expires old holds, validates show and seats (max 8, show in the future, seats belong to the screen), inserts the booking and seats (unique index stops duplicates), calculates the total **from database prices**, returns the booking. |
| `pay_booking(booking_id, method, simulated_outcome)` | owner | Checks owner and hold time, creates a payment row, marks booking `confirmed` or leaves it `pending` on failure. Clearly marked as simulation. |
| `cancel_booking(booking_id)` | owner | Allowed only if confirmed/pending and the show is more than 2 hours away; frees the seats; simulated refund. |
| `is_admin()` | internal | Returns true if the current user's profile role is `admin`. |
| `admin_report_*()` | admin | Revenue per day/movie, bookings per movie, occupancy. |
All functions: `SECURITY DEFINER`, fixed `search_path`, check `auth.uid()` first, `GRANT EXECUTE` only to `authenticated` (except `get_show_seats`).

## 5. Row Level Security summary (RLS enabled on every table)
| Table | Visitor | Customer | Admin |
|---|---|---|---|
| movies, cinemas, screens, seat_categories, seats, shows | read | read | full |
| profiles | none | read/update own row (not `role`) | read all |
| bookings, booking_seats, payments | none | read own only; **no direct insert/update/delete** | read all, update status |

## 6. Indexes (performance)
movies(status), movies(is_featured), shows(movie_id, starts_at), shows(screen_id, starts_at), bookings(user_id, created_at), bookings(show_id, status), booking_seats unique(show_id, seat_id) where is_active, seats(screen_id).

## 7. Seed data (Stage 3/4)
2 cinemas, 3 screens, generated seat layouts (8 rows x 10, three categories), 6 movies, shows for the next 7 days. Seed data is only for development; the real data lives in the database and is managed by the admin.
