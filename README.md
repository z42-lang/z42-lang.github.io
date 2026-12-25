# z42 — the language homepage

This repository holds the [z42](https://github.com/z42-lang) language homepage —
and the homepage is **built by z42 itself**. There is no Node, no bundler, and no
web framework: a small z42 program emits the static site, and GitHub Pages serves it.

> z42 is a systems programming language that fuses C#'s expressive syntax,
> Rust's systems discipline, and Python's ease of getting started.

## How it works

The repo *is* a z42 project. The generator lives in [`src/`](src/); running it
writes the static site into [`docs/`](docs/), which is the GitHub Pages source.

```
z42.toml            # the z42 project manifest
src/
  Main.z42          # orchestrates the build: writes each file into docs/
  Page.z42          # the HTML document, composed from section methods
  Styles.z42        # the full stylesheet (light + dark themes)
  Script.z42        # the only client-side JS (theme toggle + scroll reveal)
docs/               # ← published files, served by GitHub Pages
  index.html  styles.css  script.js  .nojekyll
  logo/             # static brand assets preserved across builds
```

See the [logo guide](docs/logo/README.md) for marks, icons and usage.

Each template returns its file's contents as a z42
[raw string literal](https://github.com/z42-lang) (`"""…"""`), so the templates
read exactly like the HTML/CSS/JS they produce.

## Rebuild the site

You only need the z42 SDK — nothing else. This site is built with the **nightly**
toolchain (z42 is pre-1.0; nightly tracks the latest language and stdlib).

```sh
# 1. install the nightly SDK (once)
curl -fsSL https://z42-lang.github.io/z42/install-z42.sh | sh -s -- --version nightly

# 2. compile the generator and run it
z42 build z42.toml     # → dist/z42-site.zpkg
z42 run   z42.toml     # → regenerates docs/

# 3. commit docs/ and push — GitHub Pages publishes from /docs on main
```

## Publishing

GitHub Pages is configured to serve from the `docs/` folder on the `main` branch.
Any push that updates `docs/` redeploys the site.
