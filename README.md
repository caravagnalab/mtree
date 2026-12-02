# mtree <a href="https://caravagnalab.github.io/mtree/"><img src="man/figures/logo.png" align="right" height="139" alt="mtree logo"></a>

[![Package CI](https://github.com/caravagnalab/mtree/actions/workflows/package-ci.yaml/badge.svg)](https://github.com/caravagnalab/mtree/actions/workflows/package-ci.yaml)
[![Lifecycle: maturing](https://img.shields.io/badge/lifecycle-maturing-blue.svg)](https://lifecycle.r-lib.org/articles/stages.html#maturing)
[![Help & Support](https://img.shields.io/badge/Help_%26_Support-Issues-155a76)](https://github.com/caravagnalab/mtree/issues)

mtree reconstructs tumour mutation trees from binary profiles of somatic alterations across sampled regions. It combines [Chow–Liu trees](https://en.wikipedia.org/wiki/Chow%E2%80%93Liu_tree) with [probabilistic causation](https://plato.stanford.edu/entries/causation-probabilistic/) to generate, visualise and summarise candidate trees.

## Installation

```r
# install.packages("remotes")
remotes::install_github("caravagnalab/mtree")
```

## Documentation and support

- [Get started](https://caravagnalab.github.io/mtree/articles/mtree.html)
- [Function reference](https://caravagnalab.github.io/mtree/reference/index.html)
- [Changelog](https://caravagnalab.github.io/mtree/news/index.html)
- [Ask a question or report a bug](https://github.com/caravagnalab/mtree/issues)

For clone trees inferred from subclonal deconvolution, see [ctree](https://caravagnalab.github.io/ctree/).

## Citation

If you use mtree, cite [Caravagna et al. (2018), PMID 30171232](https://pubmed.ncbi.nlm.nih.gov/30171232/).

Developed by the [Cancer Data Science Laboratory](https://www.caravagnalab.org/). Licensed under GPL-3.
