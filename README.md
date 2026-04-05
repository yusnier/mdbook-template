# mdbook-template

A template repository for building an [mdBook](https://rust-lang.github.io/mdBook/) and deploying it to GitHub Pages with GitHub Actions.

## What this template includes

- A starter `mdBook` structure in `src/`
- GitHub Actions workflow at `.github/workflows/deploy.yml`
- GitHub Pages deployment on every push to `main`

## Prerequisites (local development)

Install `mdbook` locally:

```bash
cargo install mdbook
```

## Quick start

1. Create a new repo from this template.
2. Update `book.toml`:
   - Set your book title and authors.
   - Set `[output.html].site-url` to your repository path:
     - Example: `site-url = "/my-repo-name/"`
3. Edit content in `src/` and update `src/SUMMARY.md`.
4. Preview locally:

```bash
mdbook serve --open
```

5. Build static files:

```bash
mdbook build
```

Generated output is written to `book/`.

## Deployment (GitHub Pages)

- The workflow runs on pushes to `main` and manual dispatch.
- It builds the book and deploys `book/` to GitHub Pages.
- It installs the latest `mdbook` release during CI and logs the resolved `tag` and download `url`.

## Required GitHub settings

In your repository settings:

1. Go to `Settings -> Pages`.
2. Set `Source` to `GitHub Actions`.

Important:
Use only `GitHub Actions` as the Pages source.
Do not use `Deploy from a branch`; it can run a parallel Pages deployment and cause inconsistent results (random success/failure or overwritten artifacts).

## Common issues

- 404 or broken asset paths on Pages:
  - Verify `book.toml` has the correct `site-url` for your repository name.
- Workflow succeeds but no published site:
  - Confirm Pages is configured to use `GitHub Actions`.
- Inconsistent deploy results:
  - Verify Pages `Source` is `GitHub Actions` (not `Deploy from a branch`).
