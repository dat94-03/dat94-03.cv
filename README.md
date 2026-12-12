# dat94-03-CV

My curriculum vitae (CV) written using LaTeX. In my CV, you may find my contact information, websites, education, experience, achievements, projects, and skills.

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
