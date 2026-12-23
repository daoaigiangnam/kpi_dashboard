# Email Signature Studio

Static Email Signature Builder inside `email-signature-studio/`.

## Features
- User template gallery with enabled/disabled filtering and category filters.
- Signature generator with live preview and HTML download/copy.
- Admin template registry editor, create/edit/enable/disable, JSON import/export.
- Local visual component editor with basic text/size/color controls.
- No application backend or database; employee form data stays in the browser.

## Publish with GitHub Pages
1. Merge this feature branch into `main` after review.
2. In repository Settings → Pages, select **Deploy from a branch**.
3. Select `main` and folder `/ (root)` only if the repository root has a Pages entry point. For this nested app, add a small root redirect or configure a workflow to deploy the `email-signature-studio` folder as the Pages artifact.
4. The app will be available at `https://<owner>.github.io/<repository>/email-signature-studio/`.

## Template workflow
- Admin imports/edits registry in the browser and downloads `templates.json`.
- Commit the updated file to `email-signature-studio/data/templates.json`.
- For custom editor output, the current Studio stores drafts in browser memory; commit the registry JSON to publish changes across users.
- Use public HTTPS image URLs. Avoid embedding GitHub credentials or personal access tokens in frontend code.

## Important
This first implementation is a working static MVP. It intentionally does not pretend to provide server-side admin authentication or direct repository writes. The editor has a component-based visual canvas and template JSON workflow; production email compatibility should be validated in Gmail, Outlook desktop/web, and mobile clients before organization-wide rollout.
