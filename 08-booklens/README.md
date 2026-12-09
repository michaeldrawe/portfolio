# BookLens

**Role:** Designer and builder (built with Claude Code)
**Stack:** Python, Bash, macOS launchd, ffmpeg, Whisper speech-to-text, Claude
**Status:** Running on my Mac

## The problem

I listen to a lot of audiobooks, but you can't search, quote or summarize audio. I wanted every book in my library as a readable, searchable transcript with chapter summaries.

## What I built

Two parts that work together:

**1. The books-distilled pipeline** runs on its own every 10 minutes:
download from my own library → split into chapters → transcribe (Whisper) → clean up → one Markdown file per book → send to BookLens. Podcasts follow the same path.

**2. The BookLens engine** is a background service with no window that:
- holds the Audible sign-in and answers questions about the library,
- runs the download queue,
- keeps a **full-text search index** of every transcript,
- runs daily backups.

## Security decisions

- **The service listens only on the Mac itself (127.0.0.1)**, never on the network, and requires a token kept in its data folder.
- **No secrets in the code.** Keys come from the macOS Keychain, environment variables or private config files.
- **The repository uses an allow-list `.gitignore`**, so only code and guides can be committed. Transcripts, audio, logs and keys stay on the Mac.

## Screenshots

<!-- To finish: upload each image to screenshots/ with exactly the file name used below. Screenshots are kept in the `screenshots/` folder. Remove this comment when all images show. -->

**Searching across transcripts**

![Searching across transcripts](screenshots/01-search.png)

**A book's chapter summaries (show summaries, not long passages of the book's text)**

![A book's chapter summaries (show summaries, not long passages of the book's text)](screenshots/02-book.png)
