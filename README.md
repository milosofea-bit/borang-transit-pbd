# Borang Transit

Static web app for managing classroom assessment records (PBD), student evidence images, and summary statistics.

## Run locally

Open `index.html` in a modern browser. No build step or external service is required.

## Data and access

- Records and evidence are stored in the browser's local storage on the current device; they are not synchronized or backed up.
- The access code is `507734`. The client-side login is only a display gate and does not protect sensitive information.
- Do not use this static version for confidential student information. A secured backend and real authentication are needed for shared or sensitive records.

## Publish

The GitHub Actions workflow deploys the site to GitHub Pages when changes are pushed to `main`. Once the first deployment succeeds, the site is available at:

https://milosofea-bit.github.io/borang-transit-pbd/
