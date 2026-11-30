# cluub-lang.github.io

The [Cluub documentation](https://cluub-lang.github.io/). The pages are written in [cluub-lang/cluub](https://github.com/cluub-lang/cluub) under `docs/`: edit them there, not here.

This repository only holds the publishing workflow (`.github/workflows/pages.yml`). It builds the docs from `cluub-lang/cluub` and publishes them with GitHub Pages without making commits: on every push here, on request, when `cluub-lang/cluub` sends a `docs` dispatch, and every 30 minutes when the docs changed.
