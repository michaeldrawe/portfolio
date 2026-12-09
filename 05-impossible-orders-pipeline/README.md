# Impossible Orders: Automated Documentary Pipeline

**Role:** Designer and builder
**Stack:** n8n (53-node workflow), AI script writing, ElevenLabs voice, AI-generated visuals, music, APIs
**Status:** Publishing paused while the script stage is redesigned around verified sources

## The problem

Making a narrated history documentary takes days of research, writing, voice recording and editing. I wanted to see how much of that could run on its own for a military-history YouTube channel.

## What I built

- A **53-node n8n workflow** that takes a topic to a finished narrated video, connecting AI script writing, ElevenLabs narration, AI-generated visuals and music through their APIs.
- **Cost tracking** at about $65–75 per run, which I used to decide which steps stayed automated.

## What I learned: knowing when to stop automating

The AI invented historical details that sounded right but weren't. I **stopped publishing** rather than put out false history, and started redesigning the script stage to **work from verified sources first**. [CONFIRM: say "rebuilt" instead of "redesigning" only if the source-first version is running.]

Checking an automated system's output, and stopping it when it's wrong, is the same habit security work depends on.

## Screenshots

<!-- To finish: upload each image to screenshots/ with exactly the file name used below. Screenshots are kept in the `screenshots/` folder. Remove this comment when all images show. -->

**The n8n workflow canvas (zoomed out so the full flow shows)**

![The n8n workflow canvas (zoomed out so the full flow shows)](screenshots/01-workflow.png)

**A still frame from a finished video**

![A still frame from a finished video](screenshots/02-frame.png)
