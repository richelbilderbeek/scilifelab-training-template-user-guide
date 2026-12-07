# SciLifeLab Training Webpage Template User Guide

This repository contains the User Guide for the
**[SciLifeLab Training Webpage Template](https://richelbilderbeek.github.io/simpler-scilifelab-training-template/)**:
a ready-made, SciLifeLab-branded website for your training, built with
Quarto and published with GitHub Pages. With the template, you create,
publish and maintain a FAIR website for your training: findable,
citable and easy to reuse.

> [!NOTE]
> **This is a derived work.** This repository is a fork of the
> [SciLifeLab Training Webpage Template User Guide](https://github.com/SciLifeLab-Training/scilifelab-training-template-user-guide)
> by **Ineke Luijten** of the SciLifeLab Training Hub, who wrote the
> guide, its structure, examples and screenshots. **By far the most work
> in this repository is hers.**
>
> This fork, by Richèl Bilderbeek with the help of Claude (an AI
> assistant by Anthropic), only rewrites the parts about publishing
> training instances, to match a fork of the template that has no
> `release-YYMM` branches and no separate landing page: the current
> training instance on `main` is the website. See the commit history for
> the exact changes. Please cite the original User Guide.

## Read the User Guide

The published User Guide is available at:

**[SciLifeLab Training Webpage Template User Guide](https://richelbilderbeek.github.io/simpler-scilifelab-training-template-user-guide/)**

The guide explains, step by step, how to:

- set up your own copy of the template, and publish it as a website;
- make changes, preview them and publish them;
- understand how the repository is organised;
- set up the training instance, and start the next one when you give
  the training again;
- fill in the website, and add your training materials and instructor
  notes;
- make your training FAIR, and optionally publish it on Zenodo.

No experience with Git, Python or Quarto is needed.

## The template

The template itself is maintained in a separate repository:

**[SciLifeLab Training Webpage Template](https://github.com/richelbilderbeek/simpler-scilifelab-training-template)**

If you want to use the template, start with the published User Guide.

## Working on the User Guide locally

The User Guide is a [Quarto](https://quarto.org/) book.

After cloning this repository, open its folder, and preview the guide
with:

```bash
quarto preview
```

To render the complete guide without starting a preview, run:

```bash
quarto render
```

The rendered website is created on your computer: don't edit it
directly. Make your changes in the `.qmd` files instead.

## Publishing

The User Guide is published with GitHub Pages.

Changes pushed to the `main` branch are rendered and published
automatically by the GitHub Actions workflow in:

```text
.github/workflows/publish.yml
```

The published website is kept on the `gh-pages` branch. Don't edit the
`gh-pages` branch directly.

## Contributing

Found a problem, or have an idea for an improvement? Open an issue in
the repository it's about:

- **The User Guide**, for example a step that is unclear, a screenshot
  that is out of date, or a broken link:
  [issues of the User Guide](https://github.com/richelbilderbeek/simpler-scilifelab-training-template-user-guide/issues).
- **The template itself**, for example a page that doesn't build, or a
  feature you'd like:
  [issues of the template](https://github.com/richelbilderbeek/simpler-scilifelab-training-template/issues).

Not sure which one? Either is fine, or email us at
[training@scilifelab.se](mailto:training@scilifelab.se).

To make a change yourself, see [CONTRIBUTING.md](CONTRIBUTING.md). It also
describes how the User Guide is written, so that new text fits in with the
rest.

## Citation

If you reuse the SciLifeLab Training Webpage Template User Guide, please
cite it as:

> Luijten, I. (2026). *SciLifeLab Training Webpage Template User Guide*
> (v1.0.0-alpha). Zenodo. https://doi.org/XX.XXXX/zenodo.XXXXX

The citation information is also in [CITATION.cff](CITATION.cff). `CITATION.cff` and `.zenodo.json` are edited by hand.

## Licence

Unless otherwise stated, the SciLifeLab Training Webpage Template User
Guide is licensed under the
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
licence. See [LICENSE.md](LICENSE.md).
