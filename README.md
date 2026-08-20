# Kato &amp; Siosaia — Save the Date

**Live site: https://sfonua10.github.io/kato-saia-save-the-date/**

A single-page save-the-date for the wedding of Kato Haupeakui and Siosaia Fonua.

**Saturday, September 26, 2026** · Springville Art Museum, 126 E 400 S, Springville, UT 84663

- 5:00 PM — Ring Ceremony
- 6:00 PM — Reception

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The entire site — markup, inline styles, and the countdown component. This is the only file you need to edit for content changes. |
| `support.js` | Generated runtime that powers the countdown component. **Do not edit by hand** — it's built from `dc-runtime/`. |
| `assets/` | Photography, `favicon.svg`, and `og-image.jpg` (the link-preview image). |
| `og/og-card.html` | Render source for `assets/og-image.jpg`. Not served as part of the site — see the comment at the top of the file for the headless-Chrome command to regenerate the image if the date, venue, or photo change. |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is instead of running them through Jekyll. |

## Editing

Content lives in plain HTML in `index.html`. The schedule, venue, and date sit in the `When` / `Where` section; the countdown target date is set in the script at the bottom of the file.

To preview locally, open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# → http://localhost:8000
```

## Deploying

GitHub Pages serves the `main` branch from the repository root. **Pushing to `main` publishes immediately** — there is no build step and no staging environment.

```sh
git add index.html
git commit -m "Update the schedule"
git push
```

Changes usually appear within a minute. If you change the date, venue, or the couple's names, update the `og:` and `twitter:` meta tags in the `<head>` of `index.html` as well, so link previews stay correct.
