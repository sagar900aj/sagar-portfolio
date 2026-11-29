# Sagar Maity Portfolio

A static Astro portfolio for Sagar Maity. It uses no paid services, external image dependencies, database, or contact-form backend.

## Run locally

1. Install Node.js 24 LTS or newer supported LTS and npm.
2. In this folder, run `npm install`.
3. Run `npm run dev` and open the local address printed in the terminal.
4. Run `npm run build` to create the production site in `dist/`.

## Before publishing

- Check the email address and all resume facts in `src/data/site.ts`.
- Add the Scientific Calculator repository URL and real screenshots if available.
- Review whether you want your email public. The site does not include the full street address or phone number.
- The resume download button is omitted until a public-safe PDF is added.
- MoodTune is labelled as a planned project; update its status only after implementation.

## GitHub Pages deployment

The workflow in `.github/workflows/deploy.yml` builds and deploys the site after a push to `main`.

1. Create a public GitHub repository named `sagar-portfolio` under `sagar900aj` and push these files to its `main` branch.
2. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**.
3. Wait for the Actions workflow to finish. The project site will be available at `https://sagar900aj.github.io/sagar-portfolio/`.

`astro.config.mjs` sets `base: '/sagar-portfolio'` for that repository name. If you choose another repository name, update `base` to match. For the account-level `sagar900aj.github.io` repository, use `base: '/'`.

## Project details to add later

- Scientific Calculator repository link, screenshots, specific implementation decisions, and challenges.
- MoodTune implementation details after development begins.
- A reviewed PDF resume if you want a download link.
- Any verified open-source contributions, articles, or additional projects.
