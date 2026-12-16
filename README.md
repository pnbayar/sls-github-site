# Sustainability Literacy Scale (SA-SLS)

A 41-statement online survey with a scored report (domain raw scores, Mean Domain,
transformed 0–100 scores and literacy categories), hosted on GitHub Pages.

## Saving responses to Google Sheets

GitHub Pages only serves static files, so responses are sent to a Google Apps Script
web app that writes them to a Google Sheet.

1. Deploy the Apps Script project (Code.gs) as a web app:
   Execute as **Me**, Who has access **Anyone**. Copy the `/exec` URL.
2. In `index.html`, find `const API_URL='';` and paste the URL between the quotes.
3. Commit and push. Finished surveys are now saved to the "SLS Responses" sheet.

If `API_URL` is empty the survey still works and shows the report, but nothing is saved.

## Publishing on GitHub Pages

Repository → Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)**.
The site appears at `https://<your-username>.github.io/<repository-name>/`.
