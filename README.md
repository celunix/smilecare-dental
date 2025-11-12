# SmileCare Dental Clinic — Static Website Starter
This is a starter static website built with **HTML, CSS, and JavaScript** for a dental clinic. It is designed to be realistic, responsive and deployable on **GitHub Pages**.

## What is included
- Multi-page static site: index, about, services, team, portfolio, book, faq, contact
- Responsive CSS with variables, accessible markup, simple JS interactions
- `data/cases.json` sample for portfolio case studies
- `.github/workflows/deploy.yml` for auto-deploy to GitHub Pages using actions
- Instructions below to run locally

## Run locally
```
# clone and serve
npx http-server
# open http://localhost:8080
```

## Deploy to GitHub Pages
1. Create a GitHub repository and push this project.
2. Ensure branch is `main` and GitHub Actions will deploy using the included workflow. Edit `publish_dir` in `.github/workflows/deploy.yml` if needed.

## How to edit portfolio
- Update `data/cases.json` with new case objects.
- Add images to `assets/images/cases/` and reference them in the JSON.
