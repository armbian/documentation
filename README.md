<h2 align="center">
  <a href=#><img src="https://raw.githubusercontent.com/armbian/.github/master/profile/logosmall.png" alt="Armbian logo"></a>
  <br><br>
</h2>

# Armbian Documentation

## Purpose of This Repository

This repository holds the Markdown source for the Armbian documentation site published at [docs.armbian.com](https://docs.armbian.com). It is the central knowledge base for Armbian OS, the `armbian-config` utility, per-application software pages, and the Armbian build framework.

## Rendered output

The files here are the source; the official rendered site is at [https://docs.armbian.com](https://docs.armbian.com).

## How it is built

The site is built with [MkDocs](https://github.com/mkdocs/mkdocs/) and the [Material for MkDocs](https://github.com/squidfunk/mkdocs-material) theme. Pages are written in Markdown under `docs/`; images live under `docs/images/`. Theme customisations live under `overrides/`, and helper scripts under `tools/` are written in Python. A Bash wrapper `serve-docs-local.sh` reproduces the CI staging steps for an offline preview.

## Repository layout

```text
docs/                    Markdown sources (organised by topic)
  images/                Images referenced by the docs
  build-framework/       Armbian build framework guide
  config/                armbian-config pages
  software/              Per-application pages
  releases/              Release notes and release model
  getting-started/       Getting-started guides
  community/             Community entry points (forums, chat, GitHub)
  contribute/            Contributor guides
  css/                   Site CSS assets
overrides/               MkDocs Material theme overrides
tools/                   Python helpers (see tools/README.md)
.github/workflows/       CI/automation
serve-docs-local.sh      Local preview wrapper (Bash)
```

See [`.github/DOCUMENT_TEMPLATE.md`](.github/DOCUMENT_TEMPLATE.md) before writing new content.

## Contribute

You can contribute to Armbian Documentation directly on GitHub by editing files under [`docs/`](docs/) and opening a pull request. For a fully rendered local preview with proper styling and live reload, set up MkDocs locally as shown below.

### Prerequisites

Ensure Python and the necessary development packages are installed:

```bash
sudo apt-get update
sudo apt-get install python3 python3-pip python3-venv python3-dev
```

### Clone the repository

```bash
git clone https://github.com/armbian/documentation
cd documentation
```

### Set up the environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install setuptools wheel
pip install -r requirements.txt
```

### Build and serve locally

```bash
mkdocs build --clean
mkdocs serve -a 0.0.0.0:8000
```

Then open <http://localhost:8000>. The site reloads automatically when you edit `.md` files.

### One-shot offline preview

`serve-docs-local.sh` reproduces the "Pull from Armbian config" staging steps locally: it generates the software pages from a sibling `armbian/configng` checkout, stages them into `docs/`, and serves the site.

```bash
./serve-docs-local.sh           # generate + stage + serve at http://127.0.0.1:8000
./serve-docs-local.sh build     # generate + stage + one-shot build into ./site
./serve-docs-local.sh clean     # revert the staged generated pages
```

The script uses its own environment, `.venv-docs`. The first run needs network access to fill it. Later runs work offline. To use the `.venv` from the setup steps, set `VENV=.venv`.

`clean` restores `docs/config`, `docs/images` and `mkdocs.yml` from git, and removes `docs/software`. It also discards your uncommitted edits in these paths. Commit or stash them first.

For other repository locations, put the variables before the command:

```bash
CONFIGNG=/path/to/configng DOCS=/path/to/documentation ./serve-docs-local.sh
```

## Generator tools

Helpers under `tools/` (see [`tools/README.md`](tools/README.md)):

- `mkArmbianDocs.py` — writes a basic `mkdocs.yml` from the top-level pages of `docs/`. Do not run it on this repository: the output drops the site settings, the plugins, the redirects and the nested navigation. To add a page, edit the `nav` of `mkdocs.yml` by hand.
- `build-software-nav.py` — regenerates the software section of the `mkdocs.yml` nav from the staged app pages.
- `generate-release-index.py` — regenerates `docs/releases/index.md` from the release pages beside it.

## Continuous integration

Automation in this repository is implemented as GitHub Actions workflows under `.github/workflows/`. It covers, among other things, PR docs previews, deployment of the rendered site, scheduled refreshes of the status pages, and pulls from sibling repositories such as `armbian/configng` and `armbian/build`.

For a live overview of all runs in this repository, see the Armbian CI dashboard:

- <https://actions.armbian.com/?repo=documentation>

## Community

- Website: <https://www.armbian.com>
- Documentation: <https://docs.armbian.com>
- Source: <https://github.com/armbian/documentation>

## License

This project is licensed under the GNU General Public License v3.0. See [`LICENSE`](LICENSE) for details.
