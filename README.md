# Tether registry

Community-maintained game profiles and save transforms for [Tether](https://github.com/devZiyad/tether),
an open-source Android app that handles saves, playtime and achievements on Android handhelds.

> **Status: Phase 0 skeleton.** There are no profiles or transforms yet, and the JSON Schemas are
> not defined yet (they arrive in Tether's Phase 1 as `registry-schema`). Nothing here is
> usable by the app yet.

## Layout

```
games/        one JSON profile per game: games/<gameId>.json   (CC-BY-SA-4.0)
transforms/   WASM save-transform modules and their sources    (MPL-2.0)
```

A profile describes how to recognise a game (Steam appId, Switch titleId, ROM hash, ...), where each
runner keeps its saves, and which transforms convert between save formats. See SPEC sections 2 and 4 in the
[Tether repository](https://github.com/devZiyad/tether/blob/main/docs/SPEC.md) for the model.

Profiles must be validated against the JSON Schema in CI before they are merged. Never invent save formats or
hashes: only submit data you have verified.

## Cloning

Clone this repo **next to** the app repo:

```
workspace/
├── tether/
└── tether-registry/
```

## Licenses

| Path | License |
|---|---|
| Game profiles (`games/`) and all other data/docs | CC-BY-SA-4.0 ([`LICENSE`](LICENSE)) |
| Transform modules (`transforms/`) | MPL-2.0 ([`transforms/LICENSE`](transforms/LICENSE)) |

Contributions use the Developer Certificate of Origin (`git commit -s`); there is no CLA.
See [`CONTRIBUTING.md`](CONTRIBUTING.md).
