# Contributing to the Tether registry

The main contribution guide lives in the app repository:
[tether/CONTRIBUTING.md](https://github.com/devZiyad/tether/blob/main/CONTRIBUTING.md). The rules there apply
here too. In short:

- **Sign off every commit** (`git commit -s`) to certify the
  [Developer Certificate of Origin](https://developercertificate.org/). There is no CLA.
- Use [Conventional Commits](https://www.conventionalcommits.org/), e.g. `feat(games): add super-mario-64 profile`.
- Clone this repo **side by side** with `tether`.

## Registry-specific rules

- Game profiles (`games/<gameId>.json`) are licensed **CC-BY-SA-4.0**; transform modules (`transforms/`) are
  **MPL-2.0**. By contributing you agree your contribution is under that license.
- Only submit save locations, formats, hashes and identifiers you have **verified yourself**. Do not guess.
- Never include real user saves, credentials or account data. Test saves must be synthetic.
- Every profile must pass validation. CI runs it on every push and pull request; see "Validation" in the
  [README](README.md) to run it locally. The schema lives in the app repo (`registry-schema`), and CI uses a
  pinned tag of it (`TETHER_REF` in `.github/workflows/validate.yml`). Bumping that pin is its own commit.

## Turning a game request into a profile (for volunteers)

Requests come from the **Game request** issue form (label `game-request`; maintainers add `good first issue` to the
ones that need no special tooling). Nothing is automated: a person reads the request and writes the profile.

1. **Pick a request** and say so in a comment, so two people do not do the same game.
2. **Treat the issue as a lead, not as proof.** Everything in it is the requester's claim. Do not run anything it
   contains, and do not open files or links you do not trust.
3. **Verify on a real device.** Install the runner or port, play, close the game and note which files changed and where
   they are. Write down only what you saw. For a game on Steam, the cloud folder and file names must come from what
   Steam lists for the game, never from a guess. Use a test account or a synthetic save; never commit a real save.
4. **Write `games/<gameId>.json`** (see an existing profile and the schema). `gameId` is lower-case words joined by
   `-` and equals the file name. A `steamCloud` mapping needs a PC format tag that starts with `steam-` (for example
   `steam-pc`) and never shares a format with a console or port location.
5. **Run the validator** (see "Validation" in the [README](README.md)) and fix every problem it reports.
6. **Open a pull request** with a signed-off Conventional Commit (`feat(games): add <game> profile`) and put
   `Closes #<issue number>` in the description, so merging it closes the request. Say in the description how you
   verified the profile. A maintainer reviews every pull request.
