# Tier Lists Hub

Generic multi-tier-list static web app optimized for **mobile touch drag-and-drop** and desktop browsers, ready for instant deployment on **Render** (`runtime: static`).

## Structure & Routes
- `/` — **Tier Lists Hub** ([`index.html`](./index.html)): Landing gallery with search, category filters, live completion badges, and one-tap link sharing.
- `/nolan` — **Christopher Nolan Filmography** ([`nolan/index.html`](./nolan/index.html)): Standalone themed 12-film tier list with embedded posters.
- `/maker` — **Custom Tier List Maker** ([`maker/index.html`](./maker/index.html)): Create custom tier lists using text items or uploaded images.

## Adding a New Curated Tier List
1. Create a new folder `/<slug>/index.html` (for example, `tarantino/index.html`).
2. Add an entry to `CURATED_TIER_LISTS` in [`index.html`](./index.html).
3. Commit and push—Render automatically serves it at `https://<your-site>.onrender.com/<slug>`.

## Deploy on Render
1. Create a new GitHub repository (e.g. `tier-lists`) and push `main`.
2. In the [Render Dashboard](https://dashboard.render.com/), click **New +** → **Static Site**.
3. Connect the repository with **Build Command** blank and **Publish Directory** set to `.`.
