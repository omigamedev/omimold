# OmiMold: a SolidCraft plugin (in development)

Molds to 3D print for casting resin and rubber: two-part molds with keys, sprue and vents, silicone mold boxes round a printed master, ring molds for tires, and a mold check.

**Nothing to install yet.** OmiMold is planned. Its first release will target the SolidCraft release
current when it is ready (0.51 or later), and its progress is tracked in omicore: the
[OmiMold issues](https://github.com/omigamedev/omicore/issues?q=is%3Aissue+label%3Aomimold) and the
[milestones](https://github.com/omigamedev/omicore/milestones).

## What it will make

| Command | What it makes |
|---|---|
| `mold` | A printed mold from any body: parting plane, keys, sprue, vents and bolts; it reports how much resin to mix |
| `mold-box` | A box to pour silicone round a printed master, in one or two parts |
| `ring-mold` | Ring molds for tires and other round parts, with a core for the rim |
| `mold-check` | Finds undercuts against the pull direction, air traps with no vent and thin walls |
| `edit` | Reopens the form of any OmiMold mold, to change it |

It molds any body you pick, an Omi part or your own. Every mold part prints without supports,
and the mold's report says how much resin to mix. The details, with every parameter and its range, are in the
[plan](https://github.com/omigamedev/omicore/blob/main/docs/vehicle-parts-plan.md).

## How this repository works

OmiMold's code is in [omicore](https://github.com/omigamedev/omicore), the library all the Omi plugins are built from.
This repository holds it in `core/` as a git submodule, pinned to the commit each release is built
from, beside what is OmiMold's own: its Workshop listing (`solidcraft-workshop.json`) and
its release notes. Changes to the plugin are made, and issues opened, in omicore.

```bash
git clone --recursive https://github.com/omigamedev/omimold
cd omimold
./build.sh          # builds omimold-<version>.zip from core/, once omicore has OmiMold
```

## License

[MIT](LICENSE).
