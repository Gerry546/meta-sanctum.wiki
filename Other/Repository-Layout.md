# Repository Layout

This page explains where things live and why.

## Top-Level Structure

- `meta-sanctum/`: the local Yocto layer
- `sources/`: upstream and companion layers, each usually as its own git repository
- `build/`: local build directories for direct BitBake workflows
- `configurations/`: repository-specific configuration inputs
- `scripts/`: helper scripts maintained in this repository
- `scripts/homeassistant/`: Home Assistant release and package maintenance automation
- `tests/`: repository test scripts
- `utils/`: support files such as configs and Dockerfiles
- `meta-sanctum.wiki/`: canonical project documentation

## Local Layer vs Upstream Layers

The normal rule is:

- change `meta-sanctum/` or `sources/meta-homeassistant/` for local project work
- avoid editing unrelated upstream layers in `sources/` unless there is a specific reason

## Home Assistant Area

The Home Assistant layer lives in:

```text
sources/meta-homeassistant/
```

The automation scripts for Home Assistant maintenance live in:

```text
scripts/homeassistant/
```

This split is deliberate:

- layer content stays inside the layer
- local automation stays in the repository helper area

See [Projects/HomeAssistant.md](../Projects/HomeAssistant.md) for the actual maintenance workflow.

## Build Directories

Build directories are local working state and should not be treated as source of truth.

Typical example:

```text
build/build-homeassistant/
```

Important files inside a build directory include:

- `build/init-build-env`
- `tmp/deploy/images/`

## Documentation Strategy

- `README.md` is the landing page.
- `meta-sanctum.wiki/` is the detailed documentation set.
- If you are documenting a workflow, explain the commands, the purpose, and the reasoning in the wiki.

## Suggested Reading Order

1. [Getting-Started.md](Getting-Started.md)
2. [Build-Workflows.md](Build-Workflows.md)
3. [Projects/HomeAssistant.md](../Projects/HomeAssistant.md) if you are working on HA
4. [Testing.md](Testing.md) before validation
