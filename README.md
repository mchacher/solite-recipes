# solite-recipes

The catalogue of script recipes for [Solite](https://github.com/mchacher/solite), the minimal Sowel
that runs in a Sonoff Dongle Max. A box reads `recipes.json` from the latest release
(`https://github.com/mchacher/solite-recipes/releases/latest/download/recipes.json`), lists its
recipes on the Plugins page of Administration, and installs the one picked: it downloads the signed
file, checks its size and SHA-256 against the catalogue, then its signature against the recipe key
built into the firmware.

The recipes are Sowel's (the same id, settings and texts); only their performance is adapted to
the box.

| Recipe | Version | Source |
| --- | --- | --- |
| `motion-light` | 1.1.4 | [`recipes/motion-light.js`](recipes/motion-light.js), Sowel's `sowel-recipe-motion-light` 1.1.4 |
| `switch-light` | 1.0.0 | [`recipes/switch-light.js`](recipes/switch-light.js), Sowel's `sowel-recipe-switch-light` 1.0.0 |
| `motion-light-dimmable` | 1.0.5 | [`recipes/motion-light-dimmable.js`](recipes/motion-light-dimmable.js), Sowel's `sowel-recipe-motion-light-dimmable` 1.0.5 |
| `schedule-on-off` | 2.0.4 (Solite 0.15.0) | [`recipes/schedule-on-off.js`](recipes/schedule-on-off.js), Sowel's `sowel-recipe-schedule-on-off` 2.0.3, and one step more: a window whose end was missed while the box was off is switched off |
| `state-trigger-light` | 0.2.3 | [`recipes/state-trigger-light.js`](recipes/state-trigger-light.js), Sowel's `sowel-recipe-state-trigger-light` 0.2.3 |
| `presence-thermostat` | 1.2.0 | [`recipes/presence-thermostat.js`](recipes/presence-thermostat.js), Sowel's `sowel-recipe-presence-thermostat` 1.2.0 |
| `state-watch` | 3.1.0 | [`recipes/state-watch.js`](recipes/state-watch.js), Sowel's `sowel-recipe-state-watch` 3.1.0 |

## Files of a release

- `recipes.json`: `{"format": 1, "recipes": [{id, version, name, description, i18n?, icon?, size,
  sha256, url, minVersion?}]}`, at most 32 entries and 32 KB; unsigned, each file it points to
  being signed and pinned by its SHA-256.
- `<id>-<version>.srs`: the script signed with the recipe key (at most 32 KB of script; the box needs Solite 0.3.0 for the recipes whose `minVersion` says so).

## Adding or updating a recipe

1. Put the script in `recipes/`; it declares its `id` and `version: "x.y.z"`.
2. Sign it, in a clone of `mchacher/solite` (the private key never enters this repository):
   `cargo run -p solite-host -- --recipe-sign recipes/<id>.js --key ~/keys/solite.recipe-key --out <id>-<version>.srs`,
   and check it with `--recipe-verify <file> --public-key <the 64 hex of release/recipe-key.pub>`.
3. Add or update its entry in `recipes.json` (size and SHA-256 of the signed file, its release URL).
4. Publish a release holding `recipes.json` and every `.srs` it points to.
