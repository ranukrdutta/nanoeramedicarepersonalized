# NanoEra Medicare — Precision Medicine Edition

This is the updated NanoEra Medicare React + Vite website. The homepage now presents the organisation's research and innovation focus across:

- Personalized and precision medicine
- Genomics and multi-omics
- AI-enabled health intelligence
- Predictive digital twins
- Precision oncology and pharmacogenomics
- Personalized nanomedicine and targeted drug delivery

It retains the existing About, Expertise, Products, Services, Medical Knowledge Directory, Skilling, Join Us and Contact pages, along with the existing assets, founder profile image, Google verification file and GitHub Pages deployment workflow.

## Run locally

Requirements: Node.js 20 or later.

```bash
npm ci
npm run dev
```

## Build

```bash
npm ci
npm run build
```

The production site is generated in `dist/`.

## Deploy to GitHub Pages

The existing GitHub Actions workflow in `.github/workflows/deploy.yml` builds and deploys the site when changes are pushed to the `main` branch. The Vite base path is configured for the repository `nanoeramedicareprivatelimited`.

1. Extract this ZIP.
2. Upload/replace the repository files with the extracted project files (including hidden `.github` folder).
3. Commit the changes to the `main` branch.
4. In GitHub, open **Settings → Pages** and confirm **GitHub Actions** is selected as the build and deployment source.
5. Open the Actions tab and wait for the Pages deployment workflow to complete.

## Important scientific and clinical wording

The website describes research interests, technology themes and potential collaboration areas. It does not claim that NanoEra Medicare currently provides clinical diagnosis, treatment, genetic testing or validated patient-specific digital-twin services. Any clinical application requires suitable evidence, regulatory compliance and qualified healthcare professionals.

## Contact

Website: https://nanoeramedicare.com/
Email: info@nanoeramedicare.com
