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

Each project folder has a `screenshots/` folder, and its README lists exactly which screenshots to take and what to name them (for example `02-surplus-claims-app/screenshots/01-claims-board.png`). **Section 2a below says how to run each app and which screen gives which file.**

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

## 2a. How to capture each project

**Who does what.** An agent can take the shots marked **Agent**. The ones marked **Michael** need his own logins, his Mac or his phone, so an agent should not try them. Instead, list them for Michael at the end.

| Folder | Who | Why |
| --- | --- | --- |
| 01 Pharmacy route app | **Michael** | The code hasn't been found. Ask Michael where it runs before doing anything. |
| 02 Surplus claims app | **Agent** | Runs locally with fake data. Needs Docker. |
| 03 Mileage tracker | **Agent** | Runs locally with fake data. Needs Docker. |
| 04 SiteScope | **Agent** | Runs locally with no keys. Needs internet to analyze a site. |
| 05 Impossible Orders | **Michael** | It's in his n8n account. A still frame comes from one of his finished videos. |
| 06 Demand-discovery workflows | **Michael** | It's in his n8n account. |
| 07 FreeReads | **Michael** | It's a Mac app signed in to his Audible account. |
| 08 BookLens | **Michael** | It runs on his Mac over his own library. |
| 09 Storybook | **Agent** (or Michael on his phone) | A static web page. Its data stays in the browser. |

### Rules for the agent

- **Work in a throwaway copy of each private repo.** Never commit, push or change anything in the private repos. Any temporary edits stay in the copy and are thrown away afterwards.
- **Never use Michael's real data, keys or accounts.** Use a local database, fake names and public landmark addresses. Leave every optional key in `.env.example` unset. Each app says on screen what it's missing, and that's fine.
- **Take the screenshots with a browser at 1440 × 900**, for example with a short Playwright script, then crop to the app. For each shot, check the picture before saving it: no real names, addresses, emails, keys or local file paths.
- **Save each one with the exact file name** listed below, into that project's `screenshots/` folder in this repo.

### 02 Surplus claims app (`michaeldrawe/family_legacy_recovery-surplus-app`)

Needs Node 20.9+ and Docker.

```bash
npm install
npx supabase start            # local database and sign-in; prints the URL and keys
cp .env.example .env.local    # paste only NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY
npm run dev                   # http://localhost:3000
```

1. **Make a test user.** Sign-ups are turned off. Open Supabase Studio (the `start` command prints its address), go to Authentication → Add user, and use `test@example.com` with "auto-confirm" ticked. Then run this in Studio's SQL editor:
   ```sql
   insert into flr.team_members (user_id, full_name, role)
   select id, 'Test User', 'admin' from auth.users where email = 'test@example.com';
   ```
2. **Add fake claims.** Use the app's own page, **Import a county list** (Claims → Import), with a small CSV of 8–10 made-up rows. Use invented owner names ("Jane Sample") and public addresses (a county courthouse, a library). The page says which columns it expects. Put a few rows in different counties and amounts so the board looks real.
3. **Move claims along.** In the app, start work on two or three claims and take one or two steps on each. That fills the stages and the timeline.

| File | Where to find it in the app |
| --- | --- |
| `01-claims-board.png` | **Claims**, with claims showing in more than one stage |
| `02-work-this-claim.png` | Open an *available* claim. The "Work this claim?" gate shows before any personal details. |
| `03-claim-timeline.png` | Open a claim you've worked. Scroll to its step-by-step timeline. |
| `04-state-rules.png` | **States**: one state's rules with their sources showing |

### 03 Mileage tracker (`michaeldrawe/mileage`)

Needs Node and Docker.

```bash
npm install
npx supabase init             # this repo has SQL files but no local config; this adds one (don't commit it)
npx supabase start
```

1. **Load the tables.** Run these files, in this order, against the local database (`psql postgresql://postgres:postgres@127.0.0.1:54322/postgres -f <file>`): `supabase/schema.sql`, `vehicles.sql`, `add-trip-vehicle.sql`, `add-vehicle-end-odometer.sql`, `add-place-coords.sql`, `fillups.sql`, `off-days.sql`.
   **Do not run `seed-places.sql` or `seed-facilities.sql`.** They hold Michael's real delivery addresses.
2. Create `.env.local` with `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` from the `start` output. Run `npx vite --port 3000`. Port 3000 matches the local sign-in's default return address.
3. **Sign in** with `test@example.com`. The sign-in link arrives in the local mail viewer that `supabase start` prints (Mailpit, usually http://127.0.0.1:54324).
4. **Swap out the real addresses at once.** On first sign-in, the app fills the address book with Michael's real codes from `src/lib/seed-places.ts`. Right after signing in, run this:
   ```sql
   delete from public.places;
   insert into public.places (user_id, code, address)
   select id, v.code, v.address from auth.users, (values
     ('cap',  '350 N State St, Salt Lake City, UT 84103'),
     ('lib',  '210 E 400 S, Salt Lake City, UT 84111'),
     ('zoo',  '2600 Sunnyside Ave, Salt Lake City, UT 84108'),
     ('mall', '50 S Main St, Salt Lake City, UT 84101'),
     ('home', '1 Test Way, Salt Lake City, UT 84101')
   ) as v(code, address) where email = 'test@example.com';
   ```
   Reload the app and check that the **Address book** shows only these.
5. Log a week or so of made-up trips between those codes in **Log**, spread over two quarters.

| File | Where to find it in the app |
| --- | --- |
| `01-trip-log.png` | **History**, opened to a single day's trips |
| `02-quarterly-summary.png` | **History**, with the quarter and year totals at the top |
| `03-address-book.png` | **Address book**, showing the fake codes only |

### 04 SiteScope (`michaeldrawe/Website-analyzer`)

```bash
npm install
npm run dev     # http://localhost:3000, no keys needed
```

With no Stripe or storage keys set, it runs in **demo mode**: the unlock is simulated, so the full report shows without paying. Analyze a public site that belongs to Michael, `https://enroutedaily.com`, or `https://example.com`. Never use a client's site.

| File | Where to find it in the app |
| --- | --- |
| `01-enter-url.png` | The starting page, with the address typed in |
| `02-scores.png` | The report's score for each area |
| `03-security-findings.png` | The security section: headers and HTTPS findings |

### 09 Storybook (`michaeldrawe/Storybook`)

```bash
python3 -m http.server 8000    # then open http://localhost:8000
```

Everything is stored in that browser only, so nothing real is there. Use a phone-sized window, 390 × 844. Write one short sample entry on **Today**, star it as a seed, and take it into the **Workshop**. A sample entry: "Coffee spilled on my only clean shirt five minutes before the interview, and the receptionist handed me hers."

| File | Where to find it in the app |
| --- | --- |
| `01-today.png` | **Today**, with the sample entry and the timer |
| `02-workshop.png` | **Workshop**, one step filled in for the sample seed |

### For Michael: the shots only you can take

| Folder | File names | What to do |
| --- | --- | --- |
| 01 Pharmacy route app | `01-scan.png`, `02-route.png`, `03-done.png` | Use a test route with fake stops, never real patients. On a phone is fine. |
| 05 Impossible Orders | `01-workflow.png`, `02-frame.png` | In n8n, open the workflow, zoom out until the whole flow fits, and check that no credential names show. For the frame, pause one of your published videos. |
| 06 Demand-discovery | `01-workflow.png`, `02-results.png` | The n8n canvas, plus one results sheet or output. Blur Reddit and YouTube usernames. |
| 07 FreeReads | `01-results.png`, `02-taste-note.png` | On the Mac: a Free titles list after a scan, and the taste note. Only titles and scores should show, with no account details. |
| 08 BookLens | `01-search.png`, `02-book.png` | A transcript search for a common word, and one book's chapter summaries. Show summaries only, not long passages from the book. |

On a Mac, **Shift-Cmd-4** then **Space** then a click on the window takes a clean shot of one window. Rename the file to the name above and upload it to that folder. On GitHub that's the folder → **Add file → Upload files**.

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
