# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Source of the static site https://www.learnwebservices.com, which documents a free, public sample SOAP web service (Hello). Everything that is published lives in `docs/`.

Related repositories (their code is not here):

- SOAP server (Spring Boot): https://github.com/vicziani/learnwebservices-server/
- Client examples linked from the site: https://github.com/vicziani/learnwebservices-clients/

## Commands

The site is built with Jekyll. There is no Gemfile, package manager, linter or test suite. On the maintainer's Windows machine, Jekyll is installed only in WSL. Run from `docs/`:

```shell
jekyll build    # output to docs/_site (git-ignored)
jekyll serve    # http://localhost:4000
```

- `jekyll serve` replaces `site.url` with the local address, so local CSS and JS are used. The output of `jekyll build` refers to the production URL for these assets, so do not use it to check CSS or JS changes.
- Under WSL, Jekyll warns that watching files on `/mnt/c` may not work; restart `serve` if a change does not appear.
- The playground and the server status badge call the live server (`api_url` in `_config.yml`) even when the site is served locally.

Deployment: GitHub Pages builds the `/docs` folder of `master`, so pushing to `master` publishes the site.

## Architecture

### Two languages, kept in parallel

The whole site is one long page per language, and each content change has to be made in both:

| | English | Hungarian |
|---|---|---|
| Content | `docs/index.md` | `docs/index-hu.md` |
| Layout | `_layouts/default.html` | `_layouts/default-hu.html` |
| Includes | `_includes/*.html` | `_includes/hu/*.html` (header, nav, footer, playground, quiz) |

`head.html`, `lang.html`, `scripts.html`, `structured-data.html` and `media-modal.html` are shared; language-specific text is passed to them as include parameters.

Hungarian headings have explicit, unaccented ids (`# Részletek {#reszletek}`), while English ones use the generated ids. The nav and the quiz feedback link to these ids, so renaming a heading means updating the links.

`docs/llms.txt` repeats the service URLs and the sample request and response, so update it when those change.

### JavaScript

`docs/assets/js/learnwebservices.js` is plain JavaScript without a build step, and both languages use it. Bootstrap 5 and Clipboard.js come from a CDN; there is no jQuery. Each feature has a `register…` function called from `window.onload`, which should return early if its element is missing, because the 404 page uses the same script.

User-visible texts of the quiz and the playground are not in the script: they come from `data-*` attributes in the language-specific includes.

Couplings between the script and the markup:

- **WSDL explorer**: the script finds the sections and draws the reference arrows by searching the text of the rendered WSDL code block. The `data-wsdl-part` values in the diagram (`parent/child` for nested tags, parents first) must match tag names in that block, and an opening tag must have the attributes used in `WSDL_REFERENCES` on the same line as the tag name.
- **Client tabs**: every client in `#implementations-tab` needs a tab link whose `href` is the id of its `tab-pane`. The URL hash selects the tab. Markdown inside the panes works only with `markdown="1"`.
- **Playground**: the response is highlighted with Rouge's class names, so it shares `syntax.css` with the static code blocks. The server accepts only the `text/xml` Content-Type, and answers others with HTTP 415.
- **Quiz**: the right answer is the `data-correct` attribute of each `.quiz-question`.

Colors and the navbar height are CSS variables at the top of `docs/assets/css/learnwebservices.css`.

## Git

Always commit directly to `master`; do not create feature branches. A push publishes the site, so push only when asked.

## Releases

A release adds a dated section to `CHANGELOG.md` and sets the same version in `site_version` in `docs/_config.yml`, which is displayed on both pages. This version is independent of the server application's version.
