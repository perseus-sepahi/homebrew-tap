# Homebrew tap

Casks for Mac apps by Perseus Sepahi.

| Cask | App | Install |
|---|---|---|
| `fluidcraft` | [FluidCraft](https://perseus-sepahi.github.io/software/fluidcraft/): a Mac interface for OpenFOAM® | `brew install --cask perseus-sepahi/tap/fluidcraft` |

FluidCraft is signed and notarized, and keeps itself up to date (FluidCraft › Check for Updates…),
so `brew upgrade` leaves it alone unless you pass `--greedy`. The cask also puts FluidCraft's
command-line tool, `fluidcraft`, on your path.

The cask is generated from [FluidCraft's repository](https://github.com/perseus-sepahi/fluidcraft)
(`macOS/Homebrew/fluidcraft.rb`) at each release.

OPENFOAM® is a registered trade mark of OpenCFD Limited, producer and distributor of the OpenFOAM
software via www.openfoam.com. FluidCraft is not approved or endorsed by OpenCFD Limited.
