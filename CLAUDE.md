# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A web-based reading log built with plain HTML, CSS, and JavaScript (no framework).

## Development

Open `index.html` directly in a browser, or use a local dev server:

```bash
python3 -m http.server 8080
# or
npx serve .
```

No build step — everything is inline in `index.html`.

## Architecture

Single-file app (`index.html`) with all CSS and JS embedded. No dependencies.

**Data model** — each book entry stored in `localStorage` under key `reading-log-books`:
```json
{ "id": 1700000000000, "title": "...", "author": "...", "rating": 4, "notes": "...", "date": "2024-01-01T00:00:00.000Z" }
```

**Key functions:**
- `render()` — re-renders stats, toolbar, and book list from the `books` array; called after every mutation
- `save()` — serializes `books` to `localStorage`
- `deleteBook(id)` — filters book out and re-renders

State lives in the `books` array (loaded from localStorage on page load) and `selectedRating` for the form.
