# FUTURE_UX_02 — PawCare: Pet Grooming & Vet Appointment Booking App

Future Interns UI/UX Design Task 2 — Mobile App UI for Appointment Booking.

## Project Overview
PawCare is a mobile app UI for booking pet grooming, spa and veterinary appointments. The prototype is presented in a 390px phone frame and covers the complete booking journey: onboarding, OTP login, service selection, specialist choice, date/time slots, review, confirmation and a My Bookings list.

## Screens
1. **Welcome / Onboarding** — Value proposition with Get Started and guest browsing.
2. **Login** — Mobile number entry with validation.
3. **OTP Verification** — 4-box code input with auto-advance (demo OTP: `1234`).
4. **Home** — Pet profile card (Bruno), search bar, category filter chips (All / Grooming / Vet / Spa) and service list with prices.
5. **Specialist Selection** — Verified groomers/vets with experience, ratings and speciality tags; progress indicator (step 1 of 3).
6. **Date & Time** — Day picker and time slots with already-booked slots disabled (step 2 of 3).
7. **Review & Confirm** — Booking summary, total price, payment choice, free-cancellation note (step 3 of 3).
8. **Confirmation** — Success state with booking details and reminder note.
9. **My Bookings** — Confirmed appointments list, updated live after each booking.

## Design Decisions / UX Rationale
- **Pet-first home screen:** The pet's card (name, breed, vaccine due date) makes the app feel personal and surfaces useful care reminders.
- **One decision per screen:** Service → specialist → date/time → review keeps each step simple, with a 3-step progress bar so users always know where they are.
- **Trust cues at selection:** Ratings, years of experience and tags like "Gentle with anxious pets" help owners choose confidently.
- **Honest availability:** Booked time slots are visibly disabled instead of failing at checkout.
- **Large tap targets & clear states:** Cards, chips and slots are generously sized; Continue buttons stay disabled until a choice is made, preventing dead ends.
- **Reassurance before payment:** Free-cancellation policy and pay-at-studio option reduce booking anxiety.

## Colour Palette
- Violet `#7c3aed` → pink `#ec4899` gradient — primary actions
- Ink `#2d1b4e`, muted `#6d6390`, background `#f5f0ff`
- Success green `#059669`

## How to Run
Open `index.html` in any browser. Single self-contained file (inline CSS/JS, no dependencies). Demo login: any 10-digit mobile number, OTP `1234`. Complete a booking to see it appear under My Bookings.

## Notes
Demo prototype for a UI/UX portfolio. Names, prices and ratings are illustrative.

---
**Author:** Thanusri — Future Interns UI/UX Design Internship
