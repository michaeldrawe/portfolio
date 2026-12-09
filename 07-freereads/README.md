# FreeReads

**Role:** Designer and builder (built with Claude Code)
**Stack:** Python, native macOS app, Audible data, Claude API (Anthropic)
**Status:** In personal use; its background parts now run inside BookLens

## The problem

Audible has thousands of titles you can get without paying (included with a membership, or priced at $0.00), but they're scattered across the catalog and hard to find.

## What I built

A small Mac app that:

1. **Reads your library** to learn your categories, authors, narrators and series. You can mark books as favorites or "not for me."
2. **Has Claude write a short note describing your taste**, which you can edit to steer the results.
3. **Gathers candidates** from your wishlist, best-sellers in your top categories, your favorite authors, and new authors and search phrases Claude suggests.
4. **Keeps only the free titles**, using Audible's own price and plan data. This step is plain code, not AI.
5. **Scores each title 0–100** with a one-line reason, and learns from what you add or skip.
6. **Adds your picks in one go.** It never spends a credit, and every $0.00 order is checked.

## Security and privacy decisions

- The Audible sign-in is stored in the **macOS Keychain**, not in a file.
- Claude scoring can be turned off, falling back to a no-cost ranking.

## Screenshots

<!-- To finish: upload each image to screenshots/ with exactly the file name used below. Screenshots are kept in the `screenshots/` folder. Remove this comment when all images show. -->

**Ranked free titles with their scores and reasons**

![Ranked free titles with their scores and reasons](screenshots/01-results.png)

**The editable taste note**

![The editable taste note](screenshots/02-taste-note.png)
