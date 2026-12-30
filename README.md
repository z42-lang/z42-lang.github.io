# z42 — the language homepage

This repository holds the [z42](https://github.com/z42-lang) language homepage —
built **100% in z42** using [**zorb**](https://github.com/z42-lang/zorb) (`zorb.ui` + `zorb.render.html` pure zero-runtime SSG). There is no Node.js, no bundler, and no JS framework: declarative z42 UI components compile to a static site in [`docs/`](docs/), which GitHub Pages serves directly.

> z42 is a systems programming language that fuses C#'s expressive syntax,
> Rust's systems discipline, and Python's ease of getting started.

## How it works

The repo *is* a z42 + zorb project (`deps/zorb` submodule). The declarative UI components live in [`src/`](src/); running `z42 run` renders `Z42HomePage` via `Zorb.Render.Html.StaticSiteExporter` into [`docs/`](docs/), preserving `docs/logo/`.

```text
z42.toml              # z42 project manifest (deps: zorb.core, zorb.ui, zorb.render, zorb.render.html)
deps/zorb/            # pinned zorb submodule
src/
  Main.z42            # StaticSiteExporter.ExportComponent("docs", new Z42HomePage(), ...)
  SiteComponents.z42  # Declarative Zorb.UI components (Navbar, Hero, Features, Pillars, QuickStart, Footer)
  SiteData.z42        # Structured homepage data models
  CodeView.z42        # Syntax-highlighted z42 code panel component
  Icons.z42           # Typed Zorb.UI.VectorGraphic SVG icons
  Assets.z42          # Document metadata, CSS stylesheet, and progressive enhancement script
docs/                 # ← published static files served by GitHub Pages
  index.html  styles.css  script.js  .nojekyll
  logo/               # static brand assets preserved across builds
```

See the [logo guide](docs/logo/README.md) for marks, icons and usage.

## Rebuild the site

You only need the z42 nightly SDK — nothing else.

```sh
# 1. clone with the zorb submodule (or run `git submodule update --init --recursive`)
git clone --recursive https://github.com/z42-lang/z42-lang.github.io.git
cd z42-lang.github.io

# 2. install the nightly SDK (once)
curl -fsSL https://z42-lang.github.io/z42/install-z42.sh | sh -s -- --version nightly

# 3. compile and regenerate docs/
z42 run z42.toml

# 4. commit docs/ and push — GitHub Pages publishes from /docs on main
```

## Publishing

GitHub Pages is configured to serve from the `docs/` folder on the `main` branch.
Any push that updates `docs/` redeploys the site.
