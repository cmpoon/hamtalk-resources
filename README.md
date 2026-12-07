# Hamtalk resources

Mobile-friendly landing page for the QR codes on the back of the X-Talk QSL cards.

**Production:** https://hamtalk-resources-b6cfa5.pages.jazzdev.io

The site is static HTML and CSS. It has no build dependencies, JavaScript, cookies, analytics or third-party assets.

## Edit

- Page content and links: `public/index.html`
- Styling: `public/style.css`
- Logo: `public/hack2026logo.webp`
- Talk slides: `public/x-talk-slides.pdf` and `public/x-talk-slides.odp`

Open `public/index.html` in a browser to preview a change.

## Deploy

Pushes to the default branch run `check-site`, then publish `public/` with the GitLab Pages `pages` job. The Pages site is public so card recipients do not need a GitLab account.

Use the production URL above when generating the QR code. Keep it unchanged after printing the cards.

## Rollback

Revert the unwanted commit on the default branch and push it. The next successful Pages deployment replaces the live site:

```sh
git revert <commit-sha>
git push origin master
```

Check the production URL after the `pages` job finishes.
