# Surplus Funds Claims App

**For:** Family Legacy Recovery LLC, my surplus-funds recovery business
**Role:** Product owner, designer and builder (built with Claude Code)
**Stack:** Next.js 16 (App Router), React 19, Tailwind CSS 4, shadcn/ui, Supabase (Postgres, Auth, row-level security), Vercel
**Status:** In daily use; under active development since November 2024

## The problem

When a property is sold at a tax sale for more than was owed, the extra money (the "surplus") belongs to the former owner, but many never claim it. Recovering it means working through public county lists, finding the right person, and filing the correct paperwork under each state's rules. Spreadsheets couldn't track who was working which claim, what step it was on, or the deadlines.

## What I built

An internal case-management app that:

- **Imports county excess-funds lists** and keeps one master list of possible claims.
- **Tracks each claim through the work:** find address → lien search → skip trace the previous owner → call the claimant → send documentation → file paperwork → get paid → close.
- **Keeps each state's rules as data**, with a source for every rule, and won't generate claim documents until the rules are recorded and confirmed current. A person always checks before anything legal is filed.
- **Shows a Claims board** for the pipeline, plus contacts, calls, a do-not-call list, to-dos and money tracking.

## Security and privacy decisions

These are the parts most relevant to a security role:

- **Access control lives in the database, not the screen.** Postgres row-level security (RLS) is the security boundary. Members can work claims, only admins can delete claims or change state rules, and anonymous users can't read any table.
- **No self-signup.** An admin creates each account and adds it to the team; an account without a team record sees nothing.
- **Tamper-resistant audit trail.** Every claim has a timeline that is append-only and written by database triggers. Times come from the server's clock, so a user can mark a step done but can never choose when it happened.
- **Least exposure by default.** Before a team member commits to a claim, the app shows only the amount, county and deadline, not the previous owner or address. The queries don't even fetch those fields.
- **Automatic sign-out after 15 minutes without activity, on every device**, tracked by the database with the server's clock. A stale session can't be revived on another device.
- **Session cookies are httpOnly**, and there is no browser-side database client.
- **Tested:** unit tests plus pgTAP database tests that check the schema, the triggers and the row-level security rules.

## Screenshots

<!-- To finish: upload each image to screenshots/ with exactly the file name used below. Screenshots are kept in the `screenshots/` folder, using **test data only** (no real owner names, addresses or claim amounts). Remove this comment when all images show. -->

**The Claims board showing claims by stage**

![The Claims board showing claims by stage](screenshots/01-claims-board.png)

**The "Work this claim?" gate, which hides personal details**

![The "Work this claim?" gate, which hides personal details](screenshots/02-work-this-claim.png)

**A claim's step-by-step timeline**

![A claim's step-by-step timeline](screenshots/03-claim-timeline.png)

**A state's rules with their sources**

![A state's rules with their sources](screenshots/04-state-rules.png)
