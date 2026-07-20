# Stacy HQ — Reel Posting Hub

Client-facing calendar that gives Stacy (Stacy Cragg, Keyes Realty) everything she needs to post each reel: video download, thumbnail, captions, tags, and step-by-step posting instructions for YouTube Shorts, Instagram/Facebook Reels, and Stories.

**MAT Digital**

## Links

- Live site: https://stacy-hq.vercel.app/
- Repo: https://github.com/trevor0803/stacy-hq (public)
- Deploys: pushes to `main` auto-deploy via Vercel (project `stacy-hq`, team `trevor-6596s-projects`)

## Structure

Single static file — `index.html` (HTML + CSS + JS, no build step). Reel content lives in the `REELS` array inside the inline script. Posting progress is tracked per-browser in `localStorage` (key `stacyHub.posted.v1`).

## Video assets (Google Drive — MAT Digital drive)

Folders: Stacy Realtor / Clips / Clips 1 (folder ID `1gt36k4GZ4CUdGCFhKV7a7krEFcPkKHwJ`) and Clips 2 (folder ID `1gE4W4klckRWYvqhY3ExNic54FQMDDqlm`).
All files are shared "Anyone with the link – Viewer" so the site's download buttons work without a Google sign-in.

| Reel | Post date | Video (ID) | Thumbnail (ID) |
|------|-----------|------------|----------------|
| 1 — It Just Felt Like Home | 2026-07-02 | `1rGsWu2CLZsY9EO0pwtTRmBqKqpl6Eoqz` (22 MB) | `1Of5h8DbKz-mpHlJzzv4uloHduco7bTYz` |
| 2 — The Pace Just Felt Different | 2026-07-05 | `1WLpItMF3BdjJxYDu63j-YZT1g7hVvE8r` (36 MB) | `1ikmZYrX4N3xv45jWCCmI_Gc70yonoZnL` |
| 3 — Would We Choose Jupiter Again? | 2026-07-08 | `1Id-P-ocNrgoTKnjGDKEY1jqHSWA6slMw` (19 MB) | `1VwKy80L_3OjOqNOHYl3czd3XgDzYBlK8` |
| 4 — The People Use Where They Live | 2026-07-11 | `1vwGx_zo3LiywhVga5mHbp3jOh8qVwgPZ` (36 MB) | `1KMaAlqVWYiqSP5BneQ8tfhL21MfGVQIS` |
| 5 — Moving to Jupiter | 2026-07-21 | `1aD1NMUu72B1LpRiiktKCEyi_XJB8wKjM` (39 MB) | `148bT3uEZy16lRPOigFFVuPcCkxR8Gi39` |
| 6 — Never Bored in Jupiter | 2026-07-23 | `1gI7BJx-n7mWumJvi8H6SM0NPeTk1ltz-` (67 MB) | `1fDZ87qMjAw1aorjpqOV-btwiiDwrxyJB` |
| 7 — Jupiter Is Worth It | 2026-07-28 | `11x2PaYg3O18DF-jnGUdITvhk-lpnCB_v` (32 MB) | `1-FKV5IuRQiKeU-qmRfxySRPi8FnDTdZg` |

URL patterns (see `DRIVE`, `THUMB`, `VIEW` constants in `index.html`):

- Download: `https://drive.usercontent.google.com/download?id=<ID>&export=download&confirm=t` (skips the virus-scan page)
- Thumbnail preview: `https://drive.google.com/thumbnail?id=<ID>&sz=w400`
- View in Drive: `https://drive.google.com/file/d/<ID>/view`

## Adding a new reel

1. Upload the video + thumbnail to the Drive folder above and set sharing to "Anyone with the link".
2. Copy each file's ID (from its Drive URL).
3. Add an entry to the `REELS` array in `index.html` (date, name, tagline, reelId, thumbId, ytTitle, desc, tags, story).
4. Commit and push to `main` — Vercel deploys automatically.

## Notes

- YouTube has no separate "Short" upload option: a vertical video under 3 minutes automatically becomes a Short (this is spelled out in the site's posting steps).
- If a Drive download unexpectedly asks for a Google sign-in, that browser has a stale Google session — sign out of it or complete the verification once. Anonymous visitors download fine.
