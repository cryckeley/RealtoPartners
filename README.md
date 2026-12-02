# ReAlto Partners website

The website for ReAlto Partners at **https://realtopartners.com**: plain HTML, CSS and JavaScript,
hosted on GoDaddy.

- `realto-partners/` is the website itself. Its `README.md` covers photos, SEO, hosting, DNS and open items.
- Changes merged into `main` go live automatically: `.github/workflows/deploy-realto-partners.yml`
  checks the site and uploads the changed files to GoDaddy over FTPS.
- `CLAUDE.md` explains how to make changes safely, including with Claude Code.

## Requesting a change

Open this repository in Claude Code and describe the change in plain words, for example
"Add a new FAQ about referral fees" or "Replace the team photo on the home page with this one."
Claude makes the change on a branch and opens a pull request. Merging the pull request publishes it.
