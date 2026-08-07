# staticwebapp-www-tormakristof-eu

Personal site for Kristof Torma, rebuilt with Hugo and Tailwind CSS v4 and deployed to Azure Static Web Apps with GitHub Actions.

## Stack

- Hugo
- Tailwind CSS v4
- GitHub Actions
- Azure Static Web Apps

## Local development

Install the frontend dependency first:

```bash
npm install
```

Generate the stylesheet in one terminal:

```bash
npm run watch:css
```

Run Hugo in another terminal:

```bash
hugo server
```

For a production build:

```bash
npm run build:css
hugo --minify
```

## Deployment

The workflow in `.github/workflows/azure-static-web-apps.yml` installs the latest Hugo release, builds the stylesheet, generates the site into `public/`, and uploads that folder to Azure Static Web Apps.

Expected repository secret:

- `AZURE_STATIC_WEB_APPS_API_TOKEN`