# tiendatdev94-CV

My curriculum vitae (CV) written using LaTeX. In my CV, you may find my contact information, websites, education, experience, achievements, projects, and skills.

**Live:** https://tiendatdev94.github.io/tiendatdev94.cv/

Content is kept in step with my portfolio: https://tiendatdev94.github.io/portfolio/

`david.tex` is the CV and `david.pdf` is the build output. The layout started
from [Aras Gungore's template](https://github.com/arasgungore/arasgungore-CV) (MIT).

## Building

The document builds with any LaTeX engine. [Tectonic](https://tectonic-typesetting.github.io)
needs no TeX installation and fetches the packages it needs on first run:

```sh
brew install tectonic
tectonic -X compile david.tex
```

With a full TeX distribution instead:

```sh
pdflatex david.tex
```

Either way the output is `david.pdf`.

## Hosting

`index.html` is a deliberately bare wrapper around `david.pdf`: two buttons and
the CV filling the rest of the window.

Small screens get the pages as images instead of the embedded PDF, because
Android Chrome will not render a PDF in an iframe. The workflow renders
`page-1.jpg` / `page-2.jpg` from `david.pdf` with `pdftoppm` at deploy time
rather than committing them, so they cannot fall out of step with the PDF —
which is also why they are in `.gitignore`.

One-time setup: **Settings → Pages → Source = "GitHub Actions"**. This cannot
be done from the workflow — `configure-pages` has an `enablement: true` option
for it, but the workflow `GITHUB_TOKEN` is not allowed to create a Pages site
("Resource not accessible by integration").

After that, `david.pdf` is served at a stable URL and the page updates whenever
the PDF is rebuilt and committed.
