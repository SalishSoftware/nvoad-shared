# National VOAD shared pages

The pages that describe National VOAD on every State and Territory VOAD site built on
[@voad/site-theme](https://github.com/SalishSoftware/voad-site-theme) (ADR-0005, ADR-0016).
National edits them here once; every state site that subscribes shows them under its own menu and
design, with a note that National VOAD keeps them. A state can hide a page but not change it.

The starting text comes from nvoad.org (Wayback copies, 2026), lightly edited. It stays here until
National VOAD takes it over.

| Path | What |
|---|---|
| `national.json` | `name`, `owner` (the note under each page), `site` (National's website), `base` (the address the pages sit under, `national-voad`) |
| `pages/index.md` | The main page, at `/national-voad/` on each state site |
| `pages/<name>.md` | Each other page, at `/national-voad/<name>/`. Front matter as a state page (`title`, `heading`, `lede`, `description`, `links`, `cards`, `wide`), plus `order` (lower first) |
| `files/` | Pictures and documents, at `/national-voad/files/<name>` (give them names no state would use) |

## How a change reaches the states

1. A change is committed to `main` (by National's editor, or by hand).
2. `.github/workflows/rebuild-states.yml` calls each subscribing site's Workers Builds Deploy Hook
   (secret `DEPLOY_HOOKS`, one address per line).
3. Each site's build pulls this repo, checks it (a state page at a National address stops that state's
   build, so nothing is quietly replaced) and deploys. Minutes, not instant: anything that must show at
   once belongs in the state's activation banner, not here.

## A state site subscribes

In its `astro.config.mjs`: `voad({ ..., national: true })`. This repo is public (its text is already
public on nvoad.org), so state builds need no token. `NATIONAL_TOKEN` is only for a private fork.
To work on these pages locally, build a state site with `NATIONAL_DIR=<path to this folder>`.

The page text and pictures belong to National VOAD; they are here so state sites can show them.
