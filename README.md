# HollowKnight.GameLibs

Nuget package generator for Hollow Knight game libraries. Strips and publicizes game libraries for local and CI development.

## Versioning

This package uses semantic versioning and follows the naming scheme `(package version)-hollowknight.(game version).api(modding api version)`, for example
`1.0.0-hollowknight.1.5.78.11833.api77`. This allows the package to seamlessly support multiple game/api versions. 

When changes to the packaging setup are being made, a new version can be release without impacting existing consumers.

The `hksr`-suffixed modding API versions use the (partially backported from modern modding api) speedrun community-maintained versions from https://github.com/hk-speedrunning/HK-Resources.

> [!NOTE]
> The `1.5.12620` api version `v78` currently is currently a prerelease, and might not end up as the exact final version.

### Available versions

| game version | modding api | target framework |
|---|---|---|
| 1.2.2.1 | 42hksr | net35 |
| 1.3.1.5 | 74hksr | net35 |
| 1.4.3.2 | 74hksr | net35 |
| 1.5.78.11833 | 77 | net472 |
| 1.5.12620 | 78 | netstandard2.1 |

Published versions:
- `1.0.3-hollowknight.1.2.2.1.api42hksr`
- `1.0.3-hollowknight.1.4.3.2.api74hksr`
- `1.0.3-hollowknight.1.3.1.5.api74hksr`
- `1.0.3-hollowknight.1.5.78.11833.api77`
- `1.0.3-hollowknight.1.5.12620.api78`
## Example project

An example mod making use of `HollowKnight.GameLibs` to build a mod targetting multiple game versions can be found at https://github.com/jakobhellermann/hkmod-GameLibsTemplate.
