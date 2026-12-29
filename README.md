# BearLens

[Take the quiz](https://bearlens.github.io/) · [Source code and issues](https://github.com/BearLens/BearLens)

This repository publishes the BearLens organization site. Make website changes in [`BearLens/BearLens`](https://github.com/BearLens/BearLens/tree/main/dist).

The [Pages workflow](https://github.com/BearLens/bearlens.github.io/actions/workflows/pages.yml) checks the source every ten minutes and skips unchanged versions. It tests the quiz, sets the poster QR codes to the root URL and publishes only the contents of `dist/`. To publish immediately, select **Run workflow** on `main`.

GitHub may delay scheduled runs or disable them after 60 days of inactivity in this repository. If that happens, re-enable the workflow in the Actions tab and run it once.
