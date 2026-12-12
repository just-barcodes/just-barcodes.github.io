> **Moved.** The landing page for the learning pages is now generated from [just-barcodes/learn-pages](https://github.com/just-barcodes/learn-pages) and served at https://learn.rupprechter.ch/. This repository is archived.

# just-barcodes.github.io

The GitHub user site. Its only job is to be the landing page at
`learn.rupprechter.ch/` and to carry the custom domain for every `learn-*`
project site, which are then served as sub-paths automatically:

- `learn.rupprechter.ch/learn-cors/`
- `learn.rupprechter.ch/learn-delta-lake/`
- `learn.rupprechter.ch/learn-apache-iceberg/`

## One-time setup

1. **Create the repo** on GitHub named exactly `just-barcodes.github.io` (public)
   and push this directory to it.
2. **Enable Pages**: Settings -> Pages -> Source -> *Deploy from a branch* ->
   `main` / `/ (root)`.
3. **Custom domain**: Settings -> Pages -> Custom domain -> `learn.rupprechter.ch`.
   (The `CNAME` file in this repo already declares it.)
4. **DNS**: add a `CNAME` record at the `rupprechter.ch` DNS:
   `learn  CNAME  just-barcodes.github.io.`
5. Wait for the certificate to provision, then tick **Enforce HTTPS**.

## How the shared domain works

The custom domain is set **only on this repo**. Every other `learn-*` project
repo inherits it automatically and is served at `learn.rupprechter.ch/<repo>/`.
Do **not** set a custom domain on the individual project repos, and do not add a
`CNAME` file to them, or it will fragment the setup.

Because project sites live under the `/<repo>/` sub-path, those projects must
build with a relative base (`learn-cors` already sets Vite `base: './'`).
