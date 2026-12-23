# Yukta Soman | Project Management Portfolio

Live site: https://yuktasoman.com

A static portfolio served by GitHub Pages from the `main` branch. There is no build step.

## Editing the site (admin panel)

The site's text, images and PDFs are managed with [Pages CMS](https://pagescms.org), a free hosted admin panel.

1. Go to https://app.pagescms.org and **Sign in with GitHub** using the `yuktasoman` account.
2. The first time, approve access to the `yuktasoman.github.io` repository when GitHub asks.
3. Open the repository. The left menu lists every editable section:
   - **Profile, CV & contact**: name, job title, portrait, CV and evidence-portfolio PDFs, status pill, tagline, rotating words, badges, email, LinkedIn, contact text, browser title
   - **Track record numbers**, **Approach**, **Experience timeline**, **Case studies**, **Moments gallery**
   - **Skills & tools**, **Education & certifications**, **Ask the portfolio (Q&A)**, **Section headings**
4. Make changes and click **Save**. Each save is committed to `main`, and GitHub Pages republishes the site in about a minute. Refresh the site (or use a private window) to see it.

### Uploading a new CV

Open **Profile, CV & contact**, then **CV (PDF)**. Upload the new PDF and select it, then click **Save**. Every "Download CV" button on the site switches to the new file.

### Tips

- Dates on the experience timeline use the format `YYYY-MM` (for example `2024-10`). Leave **End month** empty for a current role.
- In **Skills & tools**, the "Used at" entries must match the column names exactly to show a tick.
- Images go into `assets/img/` and PDFs into `assets/docs/`. Keep images under 5 MB.

## Files

- `index.html`: layout, styles, animations and the code that displays the content
- `content/*.json`: all site content (edited through the admin panel)
- `.pages.yml`: admin panel configuration (which fields can be edited)
- `assets/img/`: images
- `assets/docs/`: CV and evidence-portfolio PDFs
- `CNAME`: custom domain (`yuktasoman.com`), managed in Settings → Pages
- The PDFs in the repository root are kept so that older links keep working.
