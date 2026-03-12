# Getting Started

This page is the best place to restart after a break.

## What Meta-Sanctum Is

Meta-Sanctum is a Yocto workspace focused on home automation systems. The repository combines:

- the local `meta-sanctum` layer
- a maintained Home Assistant layer in `sources/meta-homeassistant`
- selected upstream Yocto layers in `sources/`
- local scripts and tasks for builds, tests, and Home Assistant package maintenance

## Returning After A Hiatus

If you have not worked on the repository for a while, do these first:

1. Read [Home.md](../Home.md) for the navigation map.
2. Read [Build-Workflows.md](Build-Workflows.md) to re-establish the `bitbake-setup` and BitBake workflow.
3. Read [Repository-Layout.md](Repository-Layout.md) to reorient yourself in the tree.
4. If you are touching Home Assistant, read [Projects/HomeAssistant.md](../Projects/HomeAssistant.md).
5. If you are validating changes, read [Testing.md](Testing.md).

## Recommended Host Setup

Create shared Yocto caches on the host:

```sh
sudo mkdir -p /cache/downloads /cache/sstate
sudo chown $(id -u):$(id -g) /cache/downloads /cache/sstate
```

These caches are commonly used by this repository to reduce rebuild and download time.

## Clone The Repository

```sh
git clone https://github.com/Gerry546/meta-sanctum.git
cd meta-sanctum
```

## Development Environment Choices

There are two normal ways to work here.

### Option A: Docker-based Development Environment

Build the development container:

```sh
docker build -t meta-sanctum-dev utils/dockerfile
```

Start a shell in the container:

```sh
docker run --rm -it -v "$PWD:/workspace" -v /cache:/cache -w /workspace meta-sanctum-dev /bin/bash
```

Use this when you want a reproducible environment with the required tooling preinstalled.

### Option B: Native Tooling

For native builds, initialize the repository build environment with `bitbake-setup` and then use BitBake directly. The Home Assistant automation scripts use `uv` for Python dependency management.

## Layer Updates

Upstream layers live under `sources/`. To refresh them:

```sh
./scripts/pull_modules
```

## First Practical Next Step

If your immediate goal is to build an image, continue with [Build-Workflows.md](Build-Workflows.md).

If your immediate goal is to maintain Home Assistant recipes, continue with [Projects/HomeAssistant.md](../Projects/HomeAssistant.md).
