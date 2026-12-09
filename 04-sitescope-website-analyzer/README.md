# SiteScope: Website Health, Accessibility and AI Readiness Analyzer

**Role:** Designer and builder (built with Claude Code)
**Stack:** Next.js, TypeScript, Tailwind CSS; Stripe and Upstash Redis for the paid tier
**Status:** Working prototype

## The problem

Small businesses lose customers, and sometimes face ADA demand letters, because of website problems they can't see: missing alt text, unlabeled forms, weak security headers, content that AI assistants can't read.

## What I built

Paste a website address and get a report scored in six areas:

| Area | Examples of what it checks |
| --- | --- |
| Accessibility (ADA / WCAG) | Missing alt text, unlabeled forms, empty links and buttons, heading structure, tab order, duplicate IDs |
| Performance and best practices | **HTTPS, security headers**, page weight, render-blocking scripts, layout shift |
| SEO | Title and description, single H1, canonical link, Open Graph tags |
| AI readiness | Whether AI crawlers are blocked, structured data, JavaScript-only content, `llms.txt` |
| Content and conversion | Contact paths, calls to action, trust signals |
| Overlooked facts | Detected tech stack, hosting and CDN, last-updated date |

## Free and paid reports

The free report shows the scores, issue counts and the ADA risk level. The full report ($29) shows every finding with its business impact and the steps to fix it.

## Security decisions

- **Payment is verified on the server.** The full report stays on the server until Stripe confirms payment, so it can't be unlocked by changing anything in the browser.
- **Secrets come from environment variables**, never from code.
- Shareable report links expire after 30 days.

## Screenshots

<!-- To finish: upload each image to screenshots/ with exactly the file name used below. Screenshots are kept in the `screenshots/` folder. Remove this comment when all images show. -->

**The starting screen**

![The starting screen](screenshots/01-enter-url.png)

**A report's scores for each area**

![A report's scores for each area](screenshots/02-scores.png)

**Security header and HTTPS findings**

![Security header and HTTPS findings](screenshots/03-security-findings.png)
