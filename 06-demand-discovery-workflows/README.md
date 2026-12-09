# Demand-Discovery Workflows

**Role:** Designer and builder
**Stack:** n8n, AI
**Status:** Used to decide which tools were worth building

## The problem

Before spending weeks building something, I wanted evidence that people actually have the problem and would pay to solve it.

## What I built

- n8n pipelines that **collect public Reddit posts and YouTube comments** on a topic.
- AI that **groups recurring pain points** and **flags posts with buying signals** (people asking what to buy, or saying what they've already tried and paid for).
- A short list of problems ranked by how often they come up and how strong the buying signals are.

## Why it matters

The same skill applies to security work: sorting a large stream of noisy data down to the few items that need a person's attention.

## Screenshots

<!-- To finish: upload each image to screenshots/ with exactly the file name used below. Screenshots are kept in the `screenshots/` folder. Remove this comment when all images show. -->

**The n8n workflow**

![The n8n workflow](screenshots/01-workflow.png)

**A ranked list of pain points (blur usernames)**

![A ranked list of pain points (blur usernames)](screenshots/02-results.png)
