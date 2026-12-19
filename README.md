# Tether registry

Community-maintained game profiles and save transforms for [Tether](https://github.com/devZiyad/tether),
an open-source Android app that handles saves, playtime and achievements on Android handhelds.

> **Status: early.** There are no profiles or transforms yet. The profile schema and validator exist (see
> [Validation](#validation)), but the app only uses profiles once they are published as a `registry.json`.

## Layout

```
games/        one JSON profile per game: games/<gameId>.json   (CC-BY-SA-4.0)
transforms/   WASM save-transform modules and their sources    (MPL-2.0)
```

A profile describes how to recognise a game (Steam appId, Switch titleId, ROM hash, ...), where each
runner keeps its saves, and which transforms convert between save formats. See SPEC sections 2 and 4 in the
[Tether repository](https://github.com/devZiyad/tether/blob/main/docs/SPEC.md) for the model.

Never invent save formats or hashes: only submit data you have verified.

## Validation

The JSON Schema and the validator are owned by the app repo, in its `registry-schema` module
([schema file](https://github.com/devZiyad/tether/blob/main/registry-schema/src/main/resources/schemas/game-profile.schema.json)).
This repo does not keep a copy. Besides the schema it checks that `gameId` equals the file name and that no
identity (ROM hash, title ID, ...) is claimed by two profiles.

CI (`.github/workflows/validate.yml`) checks out the app repo at a **pinned tag** (`TETHER_REF` in that file)
and runs the validator on `games/` for every push and pull request. The pin is bumped deliberately, in its own
commit, so a change in the app repo cannot silently change what is accepted here.

To validate locally, with `tether` checked out next to this repo:

```
cd ../tether
./gradlew :registry-schema:run --args="validate ../tether-registry/games"
```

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
