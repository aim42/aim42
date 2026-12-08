# [![aim42](./aim42-logo-180x81.png)](https://aim42.org/) Architecture Improvement Method

> **This repository and [aim42/aim42.org-site](https://github.com/aim42/aim42.org-site) will be merged.**
> The website moves into this repository, which becomes the single home of aim42 again. The plan is in [#270](https://github.com/aim42/aim42/issues/270).
>
> Until the merge is done:
>
> * **Read** the method at [aim42.org](https://aim42.org); the patterns are at [aim42.org/patterns](https://aim42.org/patterns/).
> * **Contribute and report issues** in [aim42/aim42.org-site](https://github.com/aim42/aim42.org-site). See [how to add a pattern](https://aim42.org/reference/how-to-add-a-pattern/).


## Software Evolution, Maintenance and Improvement - Done Right!

[aim42](https://aim42.org) is a collection of practices and patterns to support the evolution, maintenance and improvement of software systems.

aim42 divides change activities into three distinct phases:

* **analyze** issues, risks, problems, symptoms and technical debt within software (and their organisations).
* **evaluate** those issues, identify root-causes and remedies, prioritize.
* **improve** by applying appropriate remedies, strategies and tactics.

aim42 has been founded by [Gernot Starke](http://gernotstarke.de), is supported by [innoQ Deutschland GmbH](http://innoq.com) and is licenced under the
liberal [Creative Commons Sharealike 4.0](http://creativecommons.org/licenses/by-sa/4.0) licence.


## What is in this repository today

Until the merge, this repository holds the former version of the method reference:

* `src/main/asciidoc`: the method reference as [AsciiDoc](https://asciidoctor.org) sources, formerly built with [Gradle](https://gradle.org). The current text lives as Markdown in [aim42.org-site](https://github.com/aim42/aim42.org-site).
* `graphics`: the sources of the diagrams. The non-deprecated ones have been copied to [`original-graphics/method-reference`](https://github.com/aim42/aim42.org-site/tree/main/original-graphics/method-reference) in aim42.org-site.

### Former repository organization

#### Top-Level

![](./aim42-repo-structure.png)

#### Graphics

![](./graphics-folder-structure.png)

Both diagrams were created with the desktop version of [draw.io](https://draw.io); the source is located in `/graphics/meta/aim42-repo-structure.xml`.
