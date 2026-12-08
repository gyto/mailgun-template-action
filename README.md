# Mailgun Template Action

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

A GitHub Action that keeps your Mailgun email templates in sync with your repository.
Build your HTML email in CI, and the action uploads it to Mailgun as a new template
version, so the templates your app sends always match the code that was merged.

## What it does

On each run the action reads an HTML file and:

1. **Creates the template** in your Mailgun domain if it doesn't exist yet.
2. **Adds a new version** if the template already exists, and makes it the active one.
   Each version is tagged with the commit SHA and notes the repository it came from,
   so you can trace any email back to the commit that produced it.
3. **Frees up space** when Mailgun's version limit is reached: it removes old inactive
   versions and then adds the new one.

The step fails with a clear message if the file is missing or Mailgun rejects the request.

## Usage

```yaml
name: Deploy email templates

on:
  push:
    branches: [master]

jobs:
  templates:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # build your emails here, e.g. with MJML or React Email

      - name: Upload password reset template
        uses: gyto/mailgun-template-action@v3.2
        with:
          html-file: ./build/password-reset.html
          mailgun-api-key: ${{ secrets.MAILGUN_API_KEY }}
          mailgun-domain: mg.example.com
          mailgun-template: password-reset
```

Add one step per template. Keep the API key in a repository secret.

## Inputs

| Input              | Required | Description                                   |
|--------------------|----------|-----------------------------------------------|
| `html-file`        | Yes      | Path to the HTML file with the email          |
| `mailgun-api-key`  | Yes      | Mailgun private API key                       |
| `mailgun-domain`   | Yes      | Mailgun sending domain that owns the template |
| `mailgun-template` | Yes      | Template name in Mailgun                      |

## Development

Written in TypeScript with the official `mailgun.js` client and bundled with `@vercel/ncc`.

```bash
yarn install
yarn build   # writes dist/index.js
```

The `test` workflow runs the action against a real Mailgun domain on every push
and pull request to `master`, using `test.html`.

## License

[MIT](LICENSE)
