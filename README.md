# CineBook — 9-page Movie Ticket Booking Website

A responsive front-end academic project built with **HTML5, CSS3 and vanilla JavaScript**. It demonstrates movie discovery, showtime selection, seat selection, price calculation, customer form validation, booking review and confirmation.

> **Scope note:** This is a browser-only demonstration. It uses `localStorage` and sample movie/showtime data. It does not connect to a cinema, database, server or payment gateway. Do not enter sensitive real-world information.

## Run the project
1. Extract the ZIP.
2. Open the folder in VS Code.
3. Run `index.html` using Live Server, or open it directly in a modern browser.
4. Internet is only needed for Google Fonts and remote poster images; the booking logic itself is local.

## Nine pages and equal member ownership

| Member | Pages | Deliverables |
|---|---|---|
| **Shaheer Faisal (42462)** | `index.html`, `movies.html`, `movie-details.html` | Build and own the HTML structure, page-specific content, page layout decisions, responsive checks, and page-specific interactions for Home, Movie Listings and Movie Details. |
| **Manahil Saifi (42646)** | `showtime.html`, `seats.html`, `booking-details.html` | Build and own the HTML structure, show/date controls, seat map presentation, customer form, responsive styling checks, and interactions for Showtime, Seat Selection and Booking Details. |
| **Shoukat (43034)** | `review.html`, `confirmation.html`, `about.html` | Build and own the HTML structure and interactions for Review, Confirmation and About/Contact. Lead the visual polish of these pages using the same CineBook design system: editorial typography, strong hierarchy, refined gradients, micro-interactions, confirmation success state, and responsive layout. Also coordinate integration and end-to-end testing. |

### Shared files (joint ownership)
- `css/style.css` — shared design tokens, navigation, cards, forms, seat states, responsive breakpoints and animation system. Each member contributes and tests the styles used by their pages; one person should merge changes to avoid conflicts.
- `js/app.js` — shared state, movie data, navigation, booking flow, validation and confirmation. Each member contributes and tests the logic for their three pages. Shoukat coordinates final integration, but all members must understand the shared flow.
- `assets/` — optional locally downloaded images.

## Page-by-page acceptance criteria

1. **Home:** brand/navigation links work, hero CTA opens movies, featured movie cards open correct details.
2. **Movie listings:** search filters title/genre, genre dropdown works, empty state appears, each Details link opens the correct movie.
3. **Movie details:** query-string movie is displayed, metadata and description are visible, Choose Showtime opens page 4.
4. **Showtime:** user can choose one of five dates and one of four times; continue is blocked until a time is selected.
5. **Seat selection:** 8×10 seats display; booked seats cannot be clicked; selection toggles; maximum 8; premium rows A/B cost Rs. 1,200, other rows Rs. 800; total updates instantly.
6. **Booking details:** required name, valid email and phone are checked; invalid form cannot continue.
7. **Review:** all selected movie, date, time, seats, customer details and total are shown; confirm generates booking ID.
8. **Confirmation:** booking ID and booking summary appear; print button opens browser print dialog; empty state appears if no booking exists.
9. **About/Contact:** content is readable and responsive; navigation and email link work.

## Price logic
- Standard seat: Rs. 800 (rows C–H)
- Premium seat: Rs. 1,200 (rows A–B)
- Total = sum of selected seat prices.
- Sample: 3 standard + 2 premium = Rs. 4,800.

## Team workflow and testing
1. Agree on page names, shared header/footer, CSS class naming and data keys before editing.
2. Each member develops their three assigned pages on a separate Git branch.
3. Commit meaningful changes and push; do not overwrite another member's files.
4. Merge page work into the shared branch; resolve conflicts in `style.css` and `app.js` together.
5. Run the complete user journey from Home → Movies → Details → Showtime → Seats → Booking Details → Review → Confirmation.
6. Test on Chrome desktop and mobile viewport; keyboard-tab through links, buttons and forms.
7. Test edge cases: no movie query, no time, zero seats, 9th seat attempt, booked seat click, invalid email, empty fields, refresh during booking, and confirmation opened directly.
8. Each member demonstrates their own three pages and explains their HTML, CSS and JavaScript contributions.

## Suggested Git branches
- `feature/shaheer-pages-1-3`
- `feature/manahil-pages-4-6`
- `feature/shoukat-pages-7-9`
- `main` for reviewed, integrated work.

## Known demo limitations
- `localStorage` is browser/device-specific and is not a secure database.
- Seat availability is sample data and is not synchronized between users.
- No login, live cinema inventory, payment processing, email delivery or backend security is included.
- Remote poster images and fonts require internet access.
