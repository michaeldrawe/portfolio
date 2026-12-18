# Michael Drawe — Project Portfolio

I build working tools that solve real problems in my own work, using AI coding tools (mainly Claude and Claude Code), n8n, Google Apps Script, and cloud databases. I write the requirements, design how the data and access rules work, test every change, and keep the tools running for the people who use them.

U.S. Army veteran (Operation Iraqi Freedom). B.S. in Software Engineering, Weber State University. Nearly eight years supporting healthcare software at Henry Schein, and hospital software at 3M.

**What I'm working toward:** a business systems or automation analyst role, where I turn slow manual processes into tools people actually use. Several projects below also show the security habits I build in: access control enforced in the database, audit trails that can't be edited, automatic sign-out, and secrets kept out of code.

> The source code for these projects is private. Each folder describes what the project does, how it works, and the decisions behind it, with screenshots. Code samples and walkthroughs are available on request.

## Projects

| Project | What it is | Built with | Security and privacy highlights |
| --- | --- | --- | --- |
| [Pharmacy route app](01-pharmacy-route-app/) | Barcode-scanning and route-planning app for prescription delivery drivers; adopted by the pharmacy | Built with Claude | No patient data shown here |
| [Surplus funds claims app](02-surplus-claims-app/) | Internal case-management app for a surplus-funds recovery business | Next.js, React, Supabase (Postgres), Vercel | Row-level security, append-only audit timeline, 15-minute sign-out on every device, pgTAP database tests |
| [Mileage tracker](03-mileage-tracker/) | Business mileage log with IRS-rate totals and CSV export | React, Vite, Supabase; earlier version in Google Apps Script | Passwordless login, every row scoped to its owner by row-level security |
| [SiteScope website analyzer](04-sitescope-website-analyzer/) | Scores a website on accessibility, security headers, SEO and AI readiness | Next.js, TypeScript | Checks HTTPS and security headers; the optional paid tier is verified on the server |
| [Impossible Orders documentary pipeline](05-impossible-orders-pipeline/) | 53-node n8n workflow that turns a topic into a narrated documentary video | n8n, ElevenLabs, AI image and script tools | Stopped publishing when the AI invented facts; redesigned around verified sources |
| [Demand-discovery workflows](06-demand-discovery-workflows/) | Finds recurring customer problems in Reddit posts and YouTube comments | n8n, AI | Uses only public posts |
| [FreeReads](07-freereads/) | Mac app that finds free Audible titles ranked by your taste | Python, macOS, Claude API | Sign-in kept in the macOS Keychain |
| [BookLens](08-booklens/) | Turns an Audible library into searchable transcripts and summaries | Python, Whisper, ffmpeg, launchd, Flask, Postgres | Local-only service on 127.0.0.1 with a token; secrets never stored in code |
| [Storybook](09-storybook/) | Phone-first daily journal for the "Homework for Life" practice | JavaScript, installable web app (PWA) | Entries stay on the device; user-controlled backup |

## How I work

1. **Start from a real problem**, usually one I hit myself on the job.
2. **Write the spec first**: who uses it, what they need to do, what must never happen.
3. **Build with AI tools, then check the result**: run the tests, try the edge cases, read what changed.
4. **Ship it to real users and keep fixing** based on what they report.

## Contact

Michael Drawe · Utah · [linkedin.com/in/MichaelDrawe](https://linkedin.com/in/MichaelDrawe) · michaeldrawe@gmail.com
