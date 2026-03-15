# Folder Version 3

Single-page portfolio website for Javier Ferrales.

## Overview

This project is a static site built with:

- HTML
- Tailwind CSS (CDN)
- Vanilla JavaScript
- Formspree (contact form endpoint)

## Project Structure

- `index.html`: Main single-page site
- `AI-Practitioner.webp`, `aws.webp`, `jf.jpeg`, `wp_ico.svg`, `foro.svg`: Local image assets
- `robots.txt`: Search crawler rules and sitemap location
- `sitemap.xml`: Sitemap for indexing

## Run Locally

No build step is required.

Options:

1. Open `index.html` directly in your browser.
2. Use a local server (recommended), for example:

```bash
python3 -m http.server 8080
```

Then visit:

`http://localhost:8080`

## Deployment

Deploy the repository files to your web root (for example, `/var/www/...`).

After deployment, verify:

- Main page loads: `/`
- Robots file loads: `/robots.txt`
- Sitemap loads: `/sitemap.xml`

## Contact Form

The contact form posts to Formspree using the action URL in `index.html`.

Before production use, verify:

- Formspree form is active
- Domain is allowed in Formspree settings
- Submission and email delivery work from the live domain

## Maintenance Checklist

When updating the portfolio:

- Keep project links current
- Keep copyright year current
- Keep `sitemap.xml` aligned with important URLs
- Keep `robots.txt` sitemap URL correct
- Test responsive layout on mobile and desktop
