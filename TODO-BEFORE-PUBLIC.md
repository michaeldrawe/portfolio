# To do before this repo goes public

This file is for Michael, or an AI agent helping him, to finish the portfolio. **Delete this file and `CLAUDE.md` as the last step, just before making the repo public.**

## Ground rules (read first)

1. **No private data, ever.** No patient names, addresses, medications or other health information (the pharmacy route app). No property owners, claimants, addresses or claim amounts (the surplus claims app). Use test or sample data in every screenshot, or blur it.
2. **No secrets.** No API keys, tokens, passwords, `.env` values, Supabase URLs with keys, n8n credentials, or Audible activation bytes. Search every new file for them before committing.
3. **No source code from the private repos** beyond a short snippet Michael approves. This repo describes the projects; the code stays private.
4. **Don't describe removing Audible DRM**, and don't add the books-distilled pipeline diagram. Keep the BookLens write-up as it is on that point.
5. **Write plainly and honestly.** Michael builds with AI coding tools (Claude, Claude Code) and designs, tests and maintains what he builds. Don't overstate.
6. Keep the existing folder names and screenshot file names, so the links work.

## 1. Fill in the bracketed spots

Search the repo for `[CONFIRM` and `[FILL`. Ask Michael for each answer; don't guess.

| File | What to fill in | Where the answer comes from |
| --- | --- | --- |
| `01-pharmacy-route-app/README.md` | `[CONFIRM ...]` how drivers loaded and ordered deliveries before the app | Michael |
| `01-pharmacy-route-app/README.md` | `[FILL ...]` number of drivers using it, and load-out time before and after | Michael, or a rough estimate from the pharmacy manager |
| `05-impossible-orders-pipeline/README.md` | `[CONFIRM ...]` whether the source-first script stage is running ("rebuilt") or still being designed ("redesigning") | Michael |

Delete the bracket text once it's answered.

## 2. Add screenshots

Each project folder has a `screenshots/` folder, and its README lists exactly which screenshots to take and what to name them (for example `02-surplus-claims-app/screenshots/01-claims-board.png`).

- Save PNG files, about 1200–1600 pixels wide. Crop browser tabs and personal bookmarks out of the shot.
- **Test data only** for the route app (01) and the claims app (02).
- Phone screenshots are fine for Storybook (09).
- For the n8n projects (05 and 06), screenshot the workflow canvas. Make sure no credential names or API keys are visible.
- Where to find each project:

| Folder | Source |
| --- | --- |
| 01 Pharmacy route app | Not on GitHub as far as we know; ask Michael where it runs |
| 02 Surplus claims app | Private repo `michaeldrawe/family_legacy_recovery-surplus-app` (run locally with test data; see its README) |
| 03 Mileage tracker | Private repo `michaeldrawe/mileage` (new web app); the Google Apps Script version lives in Google Sheets |
| 04 SiteScope | Private repo `michaeldrawe/Website-analyzer`; analyze a public test site, not a client's |
| 05 Impossible Orders | Michael's n8n instance |
| 06 Demand-discovery workflows | Michael's n8n instance; blur Reddit and YouTube usernames |
| 07 FreeReads | Private repo `michaeldrawe/look-for-free-reads` (Mac app) |
| 08 BookLens | Private repos `michaeldrawe/booklens-engine` and `michaeldrawe/books-distilled-pipeline`; show summaries and search, not long passages of book text |
| 09 Storybook | Private repo `michaeldrawe/Storybook` (web app; use a sample entry) |

**The images are already placed in each README.** Every README's "Screenshots" section already shows each image with a caption, pointing to a file name such as `screenshots/01-claims-board.png`. Until that file exists, the image shows as broken. So:

- Upload each screenshot with **exactly** the file name its README uses (same spelling, lowercase, `.png`). It then appears on the page automatically, with no README edits needed.
- If a screenshot can't be made, delete its caption and image line from the README rather than leaving a broken image.
- When all of a project's images show, delete the `<!-- To finish ... -->` comment at the top of its Screenshots section and the `screenshots/.gitkeep` file in that folder.

## 3. Optional improvements

- **Link the public `michaeldrawe/threat-model` repo** from the main README. Security work is directly relevant to Michael's SOC analyst goal. Read it first and describe it in one line.
- **Add a short code sample** to the claims app folder (for example, one row-level security policy, with table names generalized) if Michael approves. Security reviewers like seeing a real policy.
- **Pin this repo** on Michael's GitHub profile once it's public.

## 4. Final check, then go public

1. Search the whole repo for `[CONFIRM`, `[FILL`, `To finish`, `TODO` and `.gitkeep`; none should be left except in this file. Check that every image line points to a file that exists.
2. Search for secrets: `key`, `token`, `password`, `secret`, `supabase.co`, `sk-`.
3. Open every README on GitHub and check that the images show and the links work.
4. Delete `TODO-BEFORE-PUBLIC.md` and `CLAUDE.md`, then commit.
5. On GitHub: **Settings → Change visibility → Public** (Michael does this himself).
