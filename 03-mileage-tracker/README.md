# Mileage Tracker

**For:** My own delivery business, as an independent contractor who needs tax-ready mileage records
**Role:** Designer and builder (built with Claude)
**Stack:** React 19, Vite, TypeScript, Tailwind CSS 4, Supabase (Postgres and Auth), Vercel. The first version was Google Apps Script with the Google Maps API.
**Status:** Version 1 (Google Apps Script) used for 2024 and 2025; the new web app is in development

## The problem

Delivery drivers can deduct business mileage, but only with a detailed log: every trip's date, start, end, miles and purpose. Logging dozens of stops a day by hand is slow and error-prone.

## Version 1: Google Apps Script

- Expands **short address codes** into full addresses.
- Uses the **Google Maps API** to calculate the distance of each trip.
- **Batch-processes 5,000+ trip rows**, with monthly recalculation.
- Produced tax-ready driving logs for 2024 and 2025.

## Version 2: web app

- **Daily trip log** with quarterly and annual totals at the IRS standard mileage rate. The rate is applied by trip date, so mid-year rate changes are handled.
- **Address book of short codes** and **route memory**, which pre-fills the miles last logged for the same trip.
- **CSV export** for each quarter or the full year.
- **Cloud sync** across devices.

## Security decisions

- **Passwordless sign-in** with an email magic link, so there's no password to steal or reuse.
- **Row-level security**: every trip and place belongs to the signed-in user, enforced by the database. The public browser key can't read anyone else's data.

## Screenshots

<!-- To finish: upload each image to screenshots/ with exactly the file name used below. Screenshots are kept in the `screenshots/` folder (use sample trips, not your real addresses). Remove this comment when all images show. -->

**A day's trips**

![A day's trips](screenshots/01-trip-log.png)

**Quarterly and annual totals**

![Quarterly and annual totals](screenshots/02-quarterly-summary.png)

**Short codes and the addresses they expand to**

![Short codes and the addresses they expand to](screenshots/03-address-book.png)
