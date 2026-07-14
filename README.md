# eos-orbterm

**E-OS fork of [`redox-os/orbterm`](https://gitlab.redox-os.org/redox-os/orbterm).** Part of the [**E-OS**](https://github.com/Gh0s777tt/E-OS) ecosystem — a hardened, Crimson-branded downstream of [Redox OS](https://www.redox-os.org).

This repository is the **Orbital terminal** emulator.

## E-OS changes vs upstream

_None yet_ — pinned to a clean upstream commit. E-OS branding and config for this component are applied via **recipe patches in the [main repo](https://github.com/Gh0s777tt/E-OS)**, not fork commits.

## How it's pinned

The E-OS build pins this fork in [`recipes/gui/orbterm/recipe.toml`](https://github.com/Gh0s777tt/E-OS/blob/main/recipes/gui/orbterm/recipe.toml):

- branch **`master`** · rev **`8ac498177e09`**
- up to date with upstream

## Build standalone

This fork is normally built by the E-OS cookbook (`make CI=1 …` in the [main repo](https://github.com/Gh0s777tt/E-OS)). To build it on its own you need the Redox toolchain; see the main repo's [build guide](https://github.com/Gh0s777tt/E-OS/blob/main/docs/building.md).

## Hosting

**GitLab (source of truth):** https://gitlab.com/e-os/eos-orbterm  
**GitHub (read-only mirror):** https://github.com/Gh0s777tt/eos-orbterm

## License

MIT (inherited from upstream Redox). The E-OS project as a whole is AGPL-3.0; see the [main repo](https://github.com/Gh0s777tt/E-OS/blob/main/LICENSE).

---
[E-OS main repo](https://github.com/Gh0s777tt/E-OS) · [Docs](https://github.com/Gh0s777tt/E-OS/tree/main/docs) · [Upstream](https://gitlab.redox-os.org/redox-os/orbterm)
