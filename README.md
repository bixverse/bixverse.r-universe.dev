# bixverse.r-universe.dev

Registry for <https://bixverse.r-universe.dev>. One file, `packages.json`,
listing the git repos r-universe should build.

The point of this is binaries. Most of these packages link a Rust static
library, so a source install is a long wait. r-universe builds binaries, so an
install is a download instead of a compile.

```r
install.packages(
  "annsearchR",
  repos = c("https://bixverse.r-universe.dev", "https://cloud.r-project.org")
)
```

## Packages

| Package | What it is |
|---|---|
| [bixverse](https://github.com/bixverse/bixverse) | Rust-accelerated bioinformatics and computational biology workflows |
| [annsearchR](https://github.com/bixverse/annsearchR) | Fast approximate nearest neighbour search |
| [genewalkR](https://github.com/bixverse/genewalkR) | Graph diffusion, node2vec, metapath2vec and GeneWalk |
| [manifoldsR](https://github.com/bixverse/manifoldsR) | Fast low-dimensional embeddings and clustering |
| [devforge](https://github.com/bixverse/devforge) | Development tooling for the bixverse family |

Everything tracks `*release`. The repos auto-tag on a DESCRIPTION version bump
gated behind a green R-CMD-check, so the universe only moves when a version has
passed CI.

Rebuilds happen on a commit to the tracked ref, or every 30 days. To force one,
commit anything here. Build logs: https://github.com/r-universe/bixverse/actions
