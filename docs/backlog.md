# Backlog

Open work for the next slices, most important first.

## Contact form (postponed)

Postponed: for simplicity, the owner's email is now shown on `/about`, and `/gallery` and `/memorial` point there. Revisit the form later, and remove the address from the site when it ships. The idea: add a small, simple contact form instead, used for questions, corrections, photo submissions and memorial tributes.

- Pages: `/about`, plus links to it from `/memorial` (tributes) and `/gallery` (photos). When the form ships, update the pointer sentences on `/gallery` and `/memorial` ("write via the About page", linking to `/about/#contact-heading`) and remove `contactEmail` from `src/features/shared/config/site.ts`.
- Fields: name, email (for the reply), message. Optionally an attachment or link for photos.
- The site is static, so it needs a form backend. Choose one when the hosting is decided:
  - a hosted form service (no server code)
  - the host's built-in forms
  - an Astro server endpoint with an adapter that sends email
- Spam protection: a honeypot field at minimum; add a privacy-friendly captcha if spam appears.
- Accessibility: real labels, error messages tied to their fields, a success state that keeps focus.
- Privacy: say what happens to the data, and keep submissions only as long as needed.

## Email in git history

The owner's email is in the history of `5d75f4d` (`docs/copy-changes.md`, row 16), which is pushed on `feat/foundation-discography`. Commit `b1fc4ef` removed it from the current files; it is shown again on `/about` only (see "Contact form"). The owner chose to leave the history as it is for now. Removing it later means rewriting that commit and force-pushing.

## Content the owner needs to supply or check

- Photo captions: who is who in `03.jpg`, `Ophoi+concert10.jpg`, and the Tau Ceti and Klaus Wiese photos (`src/content/photos/*.json`).
- Memorial: tributes and messages for the placeholder section.
- "The Dreams Of Shells" or "The Dreaming Of Shells": which title is correct. Databloem sells it as "The Dreaming Of Shells".
- Featured releases on the home page (`src/features/home/featured-releases.ts`).
- Review the copy rewrites in `docs/copy-changes.md`.

## Release enrichment follow-ups

`pnpm enrich` built `docs/enrichment-report.md` from Discogs, Bandcamp and Databloem. `--apply` filled the empty fields and replaced the 90px covers. What is left:

- Conflicts: resolved. 15 formats now follow Discogs (11 `CDr, Album` and 4 with added qualifiers). The site values stay for potala, time-fragments-the-complete-series and calm-dream (Discogs adds noise such as bitrates). The tracklists of lightnoise, world-of-shadows and calm-dream also stay: Bandcamp and Databloem only list the compilation Whispers from the Noisy Void, and the calm-dream tracks already live in `mare-imbrium.json`.
- Notes: done. 90 cleaned or hand-written notes were added (81 automated, 8 hand-written and time-fragments-the-complete-series). Skipped on purpose: packaging-only boilerplate, the 22 Discogs-ID duplicate-edition slugs (for example `canyon-387738`), and whispers-from-the-noisy-void, whose note was only dangling Discogs links.
- Time Fragments Vol. 1 tracklist: a Discogs contributor note says tracks A3 and A4 are misspelled and should read "A Gathering Of Pygmy Gods". Check the tracklist of `time-fragments-vol-1` on the site.
- Lost recording dates: the © lines were dropped from the notes, so the mare-* albums lost their recording month and year ("Composed and recorded in the Kiva"). Restore the dates if wanted.
- EP Collection covers (vol. 1–5, 7, 9): the only Discogs images are about 200px, so they still use the legacy thumbnails. Find better scans.
- Missing releases: Penumbra Recollected 1–4, Signals From The Great Beyond 2 and 3, Celestial Geometries 2, The Dreaming Waters and The November Earth are on Bandcamp or Databloem but not on the site.
- Ambiguous matches: Signals From The Great Beyond (vol. 1), and Time Fragments vol. 1 and vol. 3 on Databloem, whose subtitles differ.
- Production domain: `oophoi.com`, set through `SITE_URL` in the deploy workflow and `public/CNAME`. Before the first deploy, enable Pages (Settings → Pages → Source: GitHub Actions), set the custom domain and point its DNS at GitHub Pages.
