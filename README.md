# Michael Drawe: Portfolio

I'm working toward a **business systems analyst** role. I map how work actually gets done, write down what people need, then build, test and fix the tools that do it. I build with AI coding tools (mainly Claude and Claude Code), n8n, Google Apps Script and cloud databases.

U.S. Army veteran (Operation Iraqi Freedom). B.S. in Software Engineering, Weber State University. Nearly eight years at Henry Schein supporting standard and enterprise dental offices with their practice software, promoted three times.

## Systems analysis

### DeliveryBoard, a delivery barcode board

**The problem:** the pharmacy kept every delivery barcode in one long Google Doc of images. Drivers scrolled through it on a computer or printed it out, with no way to search by facility, so finding each barcode meant looking by eye. New drivers were slowest, both at bagging and at finding the places they delivered to. I saw it from the driver's seat.

**Who needed what:** drivers needed to type a facility's code and see only its barcodes, ready for their handheld scanner, whatever order they bagged in: as medications arrived, biggest batch first, or all at the end. New drivers also needed a quick way to get their stops into maps. 12 delivery drivers used it in 2026.

**What I built:** one board with every delivery barcode and one search box. A driver types the short codes of the facilities they're bagging for, and only those barcodes show, so nobody has to scroll or look by eye. A route planner opened the driver's stops in Google Maps in the order they chose. A handheld scanner reads the barcode; the board itself doesn't record scans.

**Result (my estimate):** finding one barcode took about 30 seconds in the old Google Doc. With the board it took about 10 seconds by scrolling, and about 2 seconds once a driver types the facility's code.

**How I documented and tested it:** afterward, with AI help, I wrote it up the way an analyst would: a step-by-step map of a delivery run, requirements, user stories with acceptance criteria and a test plan. With made-up stops, the search, barcode-size and stop-order rules passed. Two gaps turned up and are written down: a required stop can't be moved to first, and drivers' feedback messages weren't reaching me.

**What changed over time:** new drivers used the route planner to learn where the facilities were, and once they knew, few needed it, so I took it off the main menu on September 1. I also cut the board down to the barcodes and one search box, removing about 2,900 lines of code.

[Write-up and screenshots](https://github.com/michaeldrawe/portfolio/tree/main/01-pharmacy-route-app)

## Tools I've built

| Tool | What it does | Result |
| --- | --- | --- |
| [Case tracking and compliance app](https://github.com/michaeldrawe/portfolio/tree/main/02-case-tracking-app) | Tracks each case from first lead to close, keeps each state's rules with their sources, and won't produce a document until those rules are confirmed current | In use; pulled 60 emails and 19 attached files from 36 government offices into the app |
| [Mileage tracker](https://github.com/michaeldrawe/portfolio/tree/main/03-mileage-tracker) | Google Apps Script and the Google Maps API turn short address codes into tax-ready trip logs; a newer web app version is in progress | 5,000+ trips logged for 2024 and 2025; about 15 minutes a day saved |
| [Impossible Orders pipeline](https://github.com/michaeldrawe/portfolio/tree/main/05-impossible-orders-pipeline) | 53-node n8n workflow that turns a topic into a narrated documentary video | About $65 to $75 a run; I stopped publishing when the AI invented facts and redesigned it around verified sources |

**Also built:** [SiteScope website analyzer](https://github.com/michaeldrawe/portfolio/tree/main/04-sitescope-website-analyzer), [demand-discovery workflows](https://github.com/michaeldrawe/portfolio/tree/main/06-demand-discovery-workflows), [FreeReads](https://github.com/michaeldrawe/portfolio/tree/main/07-freereads), [BookLens](https://github.com/michaeldrawe/portfolio/tree/main/08-booklens) and [Storybook](https://github.com/michaeldrawe/portfolio/tree/main/09-storybook).

## How I work

1. **Start from a real problem**, usually one I hit myself on the job.
2. **Write down who uses it**, what they need to do, and what must never happen.
3. **Build with AI tools, then check the result**: run the tests, try the edge cases, read what changed.
4. **Ship it to real users and keep fixing** based on what they report.
5. **Build safety in from the start**: access rules enforced in the database and audit trails people can't edit. See my [threat model of the case tracking app](https://github.com/michaeldrawe/threat-model).

> The source code for these projects is private. Each folder describes what the project does, how it works and the decisions behind it, with screenshots. Walkthroughs are available on request.

## Contact

Michael Drawe · Utah · [linkedin.com/in/MichaelDrawe](https://linkedin.com/in/MichaelDrawe) · michaeldrawe@gmail.com
