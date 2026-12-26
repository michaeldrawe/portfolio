# Case Tracking and Compliance App

**For:** My own small business, which works cases with government offices
**Role:** Product owner, designer and builder (built with Claude Code)
**Stack:** Next.js 16 (App Router), React 19, Tailwind CSS 4, shadcn/ui, Supabase (Postgres, Auth, row-level security), Vercel
**Status:** In use; under active development

## The problem

My business works cases that each move through the same steps, with deadlines and rules that differ by state. Spreadsheets couldn't track who was working which case, what step it was on, or the deadlines.

## What I built

An internal case-management app that:

- **Imports public lists from government offices** and keeps one master list of possible cases.
- **Tracks each case through the work:** find the address → search public records → find and contact the person → send documents → file paperwork → get paid → close.
- **Keeps each state's rules as data**, with a source for every rule, and won't generate case documents until the rules are recorded and confirmed current. A person always checks before anything legal is filed.
- **Shows a case board** for the pipeline, plus contacts, calls, a do-not-call list, to-dos and money tracking.

## Security and privacy decisions

These choices protect the people named in the records:

- **Access control lives in the database, not the screen.** Postgres row-level security (RLS) is the security boundary. Members can work cases, only admins can delete cases or change state rules, and anonymous users can't read any table.
- **No self-signup.** An admin creates each account and adds it to the team; an account without a team record sees nothing.
- **Tamper-resistant audit trail.** Every case has a timeline that is append-only and written by database triggers. Times come from the server's clock, so a user can mark a step done but can never choose when it happened.
- **Least exposure by default.** Before a team member commits to a case, the app shows only the amount, location and deadline, not the person's name or address. The queries don't even fetch those fields.
- **Automatic sign-out after 15 minutes without activity, on every device**, tracked by the database with the server's clock. A stale session can't be revived on another device.
- **Session cookies are httpOnly**, and there is no browser-side database client.
- **Tested:** unit tests plus pgTAP database tests that check the schema, the triggers and the row-level security rules.

## Screenshots

**The case board, showing cases by stage**

![The case board, showing cases by stage](screenshots/01-claims-board.png)

**The gate that hides personal details until someone takes the case**

![The gate that hides personal details until someone takes the case](screenshots/02-work-this-claim.png)

**A case's step-by-step timeline**

![A case's step-by-step timeline](screenshots/03-claim-timeline.png)
