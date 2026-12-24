# Backflipped Studios

Public website for **Backflipped Studios LLC** — studio landing page plus per-app support, Privacy Policy, and Terms of Service pages. Hosted on GitHub Pages.

## Structure

```
index.html                       Studio home page (generated, see below)
home.css                         Styles for the home page (generated)
styles.css                       Styles for the support, privacy and terms pages
talk-about-the-day/
  support.html                   App support page
  privacy.html                   Privacy Policy
  terms.html                     Terms of Service
crypto-ta/
  support.html                   App support page
  privacy.html                   Privacy Policy
  terms.html                     Terms of Service
stock-ta/
  support.html                   App support page
  privacy.html                   Privacy Policy
  terms.html                     Terms of Service
plan-my-plate/
  support.html                   App support page
  privacy.html                   Privacy Policy
  terms.html                     Terms of Service
color-by-numbers/
  support.html                   App support page
  privacy.html                   Privacy Policy
  terms.html                     Terms of Service
timer-reminder/
  support.html                   App support page
  privacy.html                   Privacy Policy
  terms.html                     Terms of Service
piano-pals/
  support.html                   App support page
  privacy.html                   Privacy Policy
  terms.html                     Terms of Use
  icon.png                       App icon
mantel/
  support.html                   App support page
  privacy.html                   Privacy Policy
  terms.html                     Terms of Use
  delete-account.html            Account deletion instructions
```

## App websites

Each app folder is also that app's website: `backflippedstudios.com/<app>/` is its home page, with feature
pages, guides and free tools in subfolders. Those files are generated. Do not edit them here: they come from
the `app-landing-pages` project next to this repo (`python3 build.py`, then `python3 deploy.py`), and the next
deploy overwrites them. The pages written by hand in this repo are `support.html`, `privacy.html`, `terms.html`
and `delete-account.html` in each app folder, plus `styles.css`, `sitemap.xml` and `robots.txt` at the top level.

The home page (`index.html` and `home.css`) is generated too: `python3 home.py` in `app-landing-pages`. It is for
customers, so it shows each app and where to get it. Support, privacy and terms links are on each app's own pages.

## Adding a new app

1. Copy an existing app folder (e.g. `plan-my-plate/`) to `new-app/`.
2. Update the content in `support.html`, `privacy.html`, and `terms.html` for the new app.
3. Add the app to `app-landing-pages` (its `content/<slug>.json`, `SITES` in `build.py` and `GROUPS` in `home.py`), then
   run `build.py`, `deploy.py` and `home.py` there. Do not add a card to `index.html` by hand.

## Local preview

Open `index.html` in a browser, or run `python3 -m http.server` from this directory.
