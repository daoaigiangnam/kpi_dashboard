# Email Signature Studio

Static Email Signature Builder inside `email-signature-studio/`.

## Features
- Employee portal with enabled template gallery and category filters.
- Signature generator with live preview, HTML copy, and HTML download.
- Admin template registry: create, edit, enable/disable, import/export JSON.
- Basic visual component editor for text, size, and color.
- No application server or database; employee form data remains in the browser.

## Publish
The repository includes a GitHub Actions workflow at `.github/workflows/email-signature-studio-pages.yml`.
When changes are pushed to `main`, the workflow enables/configures GitHub Pages and deploys the contents of this folder.
After the first successful deployment, the site is available at:

`https://daoaigiangnam.github.io/kpi_dashboard/`

## Updating shared templates
- Admin edits/imports the template registry in the browser and exports `templates.json`.
- Commit the updated file to `email-signature-studio/data/templates.json` on `main`.
- The workflow automatically republishes the site.
- Use publicly accessible HTTPS image URLs. Never place GitHub credentials or personal access tokens in frontend code.

## Limitations
This is a static MVP. It does not provide server-side admin authentication, shared live editing, or direct browser-to-GitHub writes. Changes made in an admin browser are local until exported and committed to the repository. Validate generated HTML in Gmail, Outlook desktop/web, and mobile clients before organization-wide rollout.


Deployment workflow updated to enable GitHub Pages automatically.

The deployment workflow is configured to enable the Pages site on its first successful run.
