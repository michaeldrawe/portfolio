# SiteScope: Website Health, Accessibility and AI Readiness Analyzer

**Role:** Designer and builder (built with Claude Code)
**Stack:** Next.js, TypeScript, Tailwind CSS; Stripe and Upstash Redis for an optional paid tier
**Status:** Working prototype

## The problem

Small businesses lose customers, and sometimes face ADA demand letters, because of website problems they can't see: missing alt text, unlabeled forms, weak security headers, content that AI assistants can't read.

## What I built

Paste a website address and get a report that scores six areas and lists facts most owners never check:

| Area | Examples of what it checks |
| --- | --- |
| Accessibility (ADA / WCAG) | Missing alt text, unlabeled forms, empty links and buttons, heading structure, tab order, duplicate IDs |
| Performance and best practices | Page weight, render-blocking scripts, number of scripts, images without sizes (layout shift) |
| Security | **HTTPS, HSTS, Content-Security-Policy, clickjacking protection** and other security headers, cookie flags, mixed content, insecure forms, software versions shown in headers |
| SEO | Title and description, single H1, canonical link, Open Graph tags |
| AI readiness | Whether AI crawlers are blocked, structured data, JavaScript-only content, `llms.txt` |
| Content and conversion | Contact paths, calls to action, trust signals |
| Overlooked facts | Detected tech stack, hosting and CDN, last-updated date |

## The report is free

Every report is free and complete: the scores, the ADA risk level, and every finding with its business impact and the steps to fix it. It also gives a fix brief to hand to an AI coding tool.

A paid version is built but switched off. Adding Stripe and Upstash keys turns on a $29 unlock and shareable report links.

## Security decisions

- **Secrets come from environment variables**, never from code.
- **If payments are switched on, payment is checked on the server.** The full report stays on the server until Stripe confirms payment, so it can't be unlocked by changing anything in the browser.
- Shareable report links (paid version) expire after 30 days.

## Screenshots

**The starting screen**

![The starting screen](screenshots/01-enter-url.png)

**The top of a report: the overall score, the facts found, and the first area's findings with their fixes**

![The overall score, the facts found, and the first area's findings with their fixes](screenshots/02-scores.png)

**Security header and HTTPS findings**

![Security header and HTTPS findings](screenshots/03-security-findings.png)
