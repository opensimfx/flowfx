<h1><img src=".github/logo.png" alt="FlowFX logo" width="64" height="64" align="absmiddle">&nbsp;FlowFX</h1>

**Physically based water and flow for Blender** — part of [OpenSimFX](https://www.opensimfx.in),
alongside BlastFX, RainFX and AtmosFX.

![Moderate sea in a 12 m/s wind](img/sea_ocean_moderate.png)

| | |
|---|---|
| ![Rough sea from just above the waves](img/sea_ocean_rough.png) | ![Breaking whitecaps and spray in a 25 m/s wind](img/sea_storm.png) |
| ![Motorboat wake with spreading foam at frame 44](img/sea_boat_wake.png) | ![Aerated water beneath a waterfall](img/tank_waterfall.png) |
| ![River rapids over rocks with foam and spray](img/tank_river_rapids.png) | ![Dam break viewed from upstream](img/tank_dam_break.png) |
| ![Water flowing around a bridge pier](img/tank_flow_around_obstacle.png) | ![Calm river between its banks](img/bank_river_calm.png) |

_Development preview rendered in Blender 5.3.1 with Cycles. The open seas use instanced tiles. The motorboat demonstrates a widening Dynamic Paint wake under a daylight sky. The river and Standard tank tests show the simulation boundaries._

FlowFX builds water for Blender from physical parameters instead of hand-keyframed noise. 21 SI-unit presets cover still water and ponds, ocean from calm to storm, rivers and rapids, streams, waterfalls, dam breaks, floods, tsunami bores, breaking surf and boat wakes.

## Get FlowFX

FlowFX is a paid add-on for Blender 5.2 LTS:

- Superhive (formerly Blender Market): coming soon

Every purchase is the complete add-on, including its full Python source under GPL-3.0-or-later, and its updates.
Product page: [opensimfx.in](https://www.opensimfx.in/products/flowfx/) · Documentation: [opensimfx.in/docs](https://www.opensimfx.in/docs/flowfx/)

## What this repository holds

This is the public part of FlowFX: its documentation, its presets and its physics core, the pure-Python
models the add-on is built on, with their tests. The core covers wave and flow theory (dispersion, sea-state spectra, whitecap coverage, river flow,
dam-break fronts, Kelvin wakes), SI units, real-world scale and the preset format.

The Blender add-on itself (operators, interface, scene, node and shader setup, simulation and bake code) is not in
this repository, so the add-on cannot be built or installed from here. Get it from a store above.

| Path | What it is |
|---|---|
| [docs/USER_GUIDE.md](docs/USER_GUIDE.md) | How to use the add-on |
| [docs/PRESETS.md](docs/PRESETS.md) | Every preset and its settings |
| [docs/PHYSICS.md](docs/PHYSICS.md) | The physics behind it, with sources |
| [docs/VALIDATION.md](docs/VALIDATION.md) | What is verified, how, and what is not |
| [docs/REFERENCES.md](docs/REFERENCES.md) | Papers and data used |
| [docs/ROADMAP.md](docs/ROADMAP.md) | What is planned |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each release |
| `flowfx/core/` | The physics core |
| `tests/` | Tests of the physics core |

## Run the tests

```bash
python -m pip install pytest numpy
python -m pytest
```

## Bugs and questions

Open an [issue](../../issues) in this repository. Say which FlowFX version and Blender build you use, and
attach a small .blend file if you can.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
