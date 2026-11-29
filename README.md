# Carrie Magalski — Author Website (GitHub Pages)

A free, single-file author website for Carrie Magalski, built from her book
*Heaven's Angels* and her upcoming *Inspirit* stories. Host it free on
GitHub Pages — no monthly fees.

## What's in this folder

- `index.html` — the whole website in one self-contained file. All four
  pictures are baked into it, so this one file is everything GitHub Pages
  needs. (Tailwind CSS via CDN, Google Fonts.)
- `images/` — the original picture files, all artwork by Dona Gelsinger
  from *Heaven's Angels*, kept here in case you ever want them separately:
  - `candle-angel-hero.png` — hero image and candle angel
  - `book-title-page.png` — book title page (featured book + grid card)
  - `cherubim.png` — Inside the Book gallery
  - `archangels.png` — Inside the Book gallery

## What is real, and what is a placeholder

Real and ready:
- The *Heaven's Angels* buy button goes to the IngramSpark shop ($19.10, was
  $33.00) — the only retailer link confirmed.
- The book trailer (YouTube), the angel choir quiz link, the Facebook Pages,
  and the contact email (immersionenterprises@gmail.com) are all live links.
- The reader quote is from Sarah Scheele's real 5-star review
  (sarahscheele.com); the Goodreads 5.00 rating is shown as a rating, not a quote.
- The newsletter form has no backend: it opens the visitor's mail app with a
  pre-addressed email to Carrie. Swap in MailerLite or Substack later if you want.

Placeholders to fill in when ready (each is marked with an HTML comment in
`index.html`):
- Your author photo — the About section shows your initials in a gold circle
  until you choose a photo. Only you should pick that picture.
- Amazon / Bookshop.org / Tertulia / Apple Books buy buttons — add links only
  once you have confirmed the book's page on each store.
- A downloadable press kit — add the file and link it in the Media & Press box.

## Publish it on GitHub Pages (free)

### Option A — your own address (easiest)

1. On GitHub, create a new repository named exactly
   `<your-github-username>.github.io` (public).
2. Upload `index.html` to the top of the repository (the `images` folder is
   optional — the pictures are already inside the file).
3. Wait a minute or two. Your site is live at
   `https://<your-github-username>.github.io`.

### Option B — any repository name

1. On GitHub, create a new repository with any name (public), e.g.
   `carrie-magalski-author-site`, and upload `index.html` to the top of it.
2. Go to Settings → Pages → Build and deployment → Source: **Deploy from a
   branch** → Branch: **main** → Folder: **/(root)** → Save.
3. Your site is live at
   `https://<your-github-username>.github.io/<repository-name>/`.

## Updating the site later

The easiest way to change anything on the page is to ask Harbor: the page
lives in Muse as well, so Harbor can edit it and give you a fresh
`index.html` to upload. You can also edit `index.html` directly in any text
editor and re-upload it — GitHub Pages rebuilds in about a minute.

## Notes

- The site is a static page: no database, no tracking, nothing to maintain.
- The November 30 Christmas order note on the featured book is time-sensitive
  — update or remove it after that date passes.
