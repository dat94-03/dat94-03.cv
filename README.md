# dat94-03-CV

My curriculum vitae (CV) written using LaTeX. In my CV, you may find my contact information, websites, education, experience, achievements, projects, and skills.

**Live:** https://dat94-03.github.io/dat94-03.cv/

Content is kept in step with my portfolio: https://dat94-03.github.io/portfolio/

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

`index.html` is a one-page wrapper around `david.pdf` — download button, an
embedded viewer on desktop, links out to the portfolio and socials. There is
no build step, so `.github/workflows/deploy.yml` uploads the repository root
to GitHub Pages on every push to `main`.

One-time setup: **Settings → Pages → Source = "GitHub Actions"**. This cannot
be done from the workflow — `configure-pages` has an `enablement: true` option
for it, but the workflow `GITHUB_TOKEN` is not allowed to create a Pages site
("Resource not accessible by integration").

After that, `david.pdf` is served at a stable URL and the page updates whenever
the PDF is rebuilt and committed.
