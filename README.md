# Tether registry

Community-maintained game profiles and save transforms for [Tether](https://github.com/devZiyad/tether),
an open-source Android app that handles saves and playtime on Android handhelds.

> **Status: early.** Two runner profiles (Peanuts Native, RetroArch) and two game profiles exist; there are no
> transforms yet. The app only uses profiles once they are published as a `registry.json`.
>
> **The RetroArch profile is unverified:** it has only been tested with made-up files, not on a real device yet.

## Layout

```
runners/      one JSON profile per runner: runners/<runnerId>.json (CC0-1.0)
games/        one JSON profile per game:   games/<gameId>.json     (CC0-1.0)
transforms/   WASM save-transform modules and their sources        (MPL-2.0)
```

A **runner profile** says how one runner (an emulator, a port, Peanuts Native, ...) lays out its saves: which
files belong to a game's save set, which are working copies to ignore, how to get the game's identity from the
folder layout, and which files signal that the game is in use. All of this is data; the Tether app has no
runner-specific code. A **game profile** says how to recognise a game (Steam appId, Switch titleId, ROM hash, ...),
which runners have it, and which transforms convert between save formats. See SPEC sections 2 and 4 in the
[Tether repository](https://github.com/devZiyad/tether/blob/main/docs/SPEC.md) and ADR 0004 for the model.

Regular expressions in runner profiles are [RE2](https://github.com/google/re2/wiki/Syntax) (no backreferences,
no lookaround), so a profile can never make the app hang. Named groups are written `(?<name>...)`.

A runner profile may list the Android package name(s) of the runner's app in `packages`. Tether uses them to
notice when the runner is opened and closed (so it can sync around a play session) and to forward "sync then launch"
requests only to known apps. List a package only if you have seen it on a device (for example with
`adb shell pm list packages`); one package may belong to one runner only.

Never invent save formats or hashes: only submit data you have verified.

## Requesting a game

Missing a game? Search the [open requests](https://github.com/devZiyad/tether-registry/issues?q=is:open+label:game-request)
first (the Steam app id is in every title). If it is there, **react with 👍 instead of commenting "+1"**: reactions
show which games people want most. If it is not, open a [new request](https://github.com/devZiyad/tether-registry/issues/new?template=game-request.yml).
See the [**most requested games**](https://github.com/devZiyad/tether-registry/issues?q=is:open+label:game-request+sort:reactions-+1-desc).
Anyone can then turn a request into a profile, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Validation

The JSON Schemas ([game](https://github.com/devZiyad/tether/blob/main/registry-schema/src/main/resources/schemas/game-profile.schema.json),
[runner](https://github.com/devZiyad/tether/blob/main/registry-schema/src/main/resources/schemas/runner-profile.schema.json))
and the validator are owned by the app repo, in its `registry-schema` module. This repo does not keep a copy.
Besides the schemas it checks that `gameId` / `runnerId` equal the file name, that no identity (ROM hash, title ID,
...) is claimed by two game profiles, that every runner profile compiles (valid RE2 patterns, templates that only
use groups the rules define), and that a game location naming a runner without a dot in its id refers to an existing
runner profile (Android package names contain a dot and need no runner profile).

CI (`.github/workflows/validate.yml`) checks out the app repo at a **pinned tag** (`TETHER_REF` in that file)
and runs the validator on `games/` for every push and pull request. The pin is bumped deliberately, in its own
commit, so a change in the app repo cannot silently change what is accepted here.

To validate locally, with `tether` checked out next to this repo:

```
cd ../tether
./gradlew :registry-schema:run --args="validate ../tether-registry"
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
| Profiles (`games/`, `runners/`) and all other data/docs | CC0-1.0 ([`LICENSE`](LICENSE)) |
| Transform modules (`transforms/`) | MPL-2.0 ([`transforms/LICENSE`](transforms/LICENSE)) |

Any app may use the data, for any purpose. **Credit is appreciated but not required**, for example "Save locations from
the Tether registry" with a link to this repository.

Until 2026-12-23 the data was published under CC-BY-SA-4.0. Copies from before the change stay under that license.

Contributions use the Developer Certificate of Origin (`git commit -s`); there is no CLA.
See [`CONTRIBUTING.md`](CONTRIBUTING.md).
