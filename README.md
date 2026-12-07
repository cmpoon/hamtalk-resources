# Hamtalk resources

Mobile-friendly landing page for the QR codes on the back of the X-Talk QSL cards.

**Production:** https://my-1st-contact.poon.cm

The site is static HTML and CSS. It has no build dependencies, JavaScript, cookies, analytics or third-party assets.

## Edit

- Page content and links: `docs/index.html`
- Styling: `docs/style.css`
- Logo: `docs/hack2026logo.webp`
- Talk slides: `docs/x-talk-slides.pdf` and `docs/x-talk-slides.odp`
- Custom domain: `docs/CNAME`

Open `docs/index.html` in a browser to preview a change.

## Deploy

GitHub Pages serves `docs/` from the `master` branch. Pushes to `master` trigger a Pages deployment. The repository is public so card recipients do not need a GitHub account.

The custom domain is `my-1st-contact.poon.cm`. Its DNS record is:

| Type | Name | Target |
| --- | --- | --- |
| `CNAME` | `my-1st-contact` | `cmpoon.github.io` |

Keep `docs/CNAME` in the repository. Removing it also removes the custom domain from GitHub Pages. Enable HTTPS enforcement after GitHub has provisioned the certificate.

Use the production URL above when generating the QR code. Keep it unchanged after printing the cards.

## Rollback

Revert the unwanted commit on `master` and push it. The next successful Pages deployment replaces the live site:

```sh
git revert <commit-sha>
git push origin master
```

Check the production URL after the Pages deployment finishes.
