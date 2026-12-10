# Galang Bilal Farchan, portfolio

Personal site of Galang Bilal Farchan, Solutions Architect and Fullstack Developer in Jakarta.

**Live:** https://summerino.github.io/

The site has two views:

- **Works:** selected projects, each with screenshots and a write-up. They cover a network monitoring platform on AWS, a plantation information system on Odoo, Laras ERP, and IT asset management.
  - Laras ERP has live demos of the web app and of Laras Lapangan, its mobile app for salesmen, warehouse staff and customers.
    - Web demo: https://erp-frontend.verano.workers.dev
    - Mobile demo: https://erp-mobile.verano.workers.dev
    - Sources: [erp-api](https://github.com/summerino/erp-api), [erp-frontend](https://github.com/summerino/erp-frontend) and [erp-mobile](https://github.com/summerino/erp-mobile).
- **Story:** a career timeline from 2013 to now, told in chapters.

It has light and dark themes. It follows the visitor's device setting until they pick one with the toggle.

## How it's built

It's one static page with no framework, no build step and no outside requests. All CSS and JavaScript are inline in `index.html`.

```
index.html   the whole page
img/         project screenshots and portrait (WebP; sensitive details blurred)
fonts/       self-hosted Inter, Inter Tight and Newsreader (latin subset, WOFF2)
.nojekyll    tells GitHub Pages to serve files as they are
```

## Preview locally

Open `index.html` in a browser. To serve it the way GitHub Pages does instead, run:

```sh
python -m http.server 8000
```

Then open http://localhost:8000.

## Update the site

Commit to `main` and push. GitHub Pages republishes in a minute or two.

```sh
git add -A
git commit -m "Update portfolio"
git push
```

## Contact

- Email: galangbilal@ymail.com
- LinkedIn: https://www.linkedin.com/in/galang-bilal-farchan

## Credits

Inter, Inter Tight and Newsreader are used under the SIL Open Font License 1.1.
