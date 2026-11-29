# Sagar Maity — Developer Portfolio

A responsive, static portfolio built with [Astro](https://astro.build/) to share my projects, technical interests, education, and contact details. It has no database or paid service dependency and is deployed with GitHub Pages.

**Live site:** [sagar900aj.github.io/sagar-portfolio](https://sagar900aj.github.io/sagar-portfolio/)
**GitHub profile:** [github.com/sagar900aj](https://github.com/sagar900aj)

## Featured work

| Project | Summary | Repository |
| --- | --- | --- |
| [EduTrack Pro](https://github.com/sagar900aj/EduTrack-Pro) | Offline-first student academic management app using HTML, CSS, JavaScript, LocalStorage, and Chart.js. | [Source](https://github.com/sagar900aj/EduTrack-Pro) |
| [Scientific Calculator](https://github.com/sagar900aj/ScientificCalculator) | Python and Tkinter desktop calculator with basic and scientific functions. | [Source](https://github.com/sagar900aj/ScientificCalculator) |
| [Computer Science & Technology study resources](https://github.com/sagar900aj/Computer-science-and-technology) | Diploma syllabus, notes, practice code, and study resources. | [Repository](https://github.com/sagar900aj/Computer-science-and-technology) |

**MoodTune** is shown on the site as a planned concept. It is not presented as a completed or deployed project.

## Built with

- Astro and TypeScript data modules
- Semantic HTML and responsive CSS
- Small client-side scripts for mobile navigation
- GitHub Actions and GitHub Pages

## Run locally

Requirements: Node.js 24 or a current supported LTS release, with npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Astro. Create a production build with:

```bash
npm run build
```

The generated static site is written to `dist/`.

## Customize

- Update profile, skills, projects, education, certificates, and repository links in `src/data/site.ts`.
- Edit homepage sections in `src/pages/index.astro`.
- Project case studies are Astro routes under `src/pages/projects/`.
- Shared project cards and navigation live in `src/components/`.
- Global layout and responsive styles are in `src/styles/global.css`.
- Add a public-safe resume PDF under `public/` before adding a download link.

Only include confirmed experience, project status, metrics, and contact information. The portfolio intentionally does not invent employment history or project outcome numbers.

## Deploy to GitHub Pages

The workflow at `.github/workflows/deploy.yml` installs dependencies, builds Astro, and publishes `dist/` when changes are pushed to `main`.

1. Set the repository's **Settings → Pages → Build and deployment → Source** to **GitHub Actions**.
2. Push a commit to `main` or manually start **Deploy portfolio to GitHub Pages** from the Actions tab.
3. After the run succeeds, open [the portfolio site](https://sagar900aj.github.io/sagar-portfolio/).

`astro.config.mjs` sets the project path to `/sagar-portfolio`. If the repository name changes, update `base` to match. For an account-level `sagar900aj.github.io` repository, set `base: '/'`.

## Notes

- All links are plain GitHub repository links unless a verified live demo is added.
- The contact CTA uses email; there is no backend contact form.
- The portfolio does not include the resume's full street address or phone number.
