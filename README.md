# jdardash.github.io

[![ci](https://github.com/jdardash/jdardash.github.io/actions/workflows/ci.yml/badge.svg)](https://github.com/jdardash/jdardash.github.io/actions/workflows/ci.yml)

Personal portfolio site, served by GitHub Pages at https://jdardash.github.io

One self-contained `index.html`: no build step, no external requests, no
trackers. Pushing to `main` is the deploy.

## Run it locally

No setup. Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

## Test it

CI runs two checks on every push to `main` and every pull request. Both run
locally with Node 22 (the second needs [lychee](https://github.com/lycheeverse/lychee)):

```
npx html-validate@9 "*.html"
lychee --offline --include-fragments "*.html" README.md
```

The link check is offline on purpose: it verifies internal links and `#fragments`
only, so external sites cannot make CI flaky.

## License

The code (HTML, CSS, JavaScript) is MIT licensed, see [LICENSE](LICENSE).
The written content and photos are all rights reserved and are not covered by
that license.
