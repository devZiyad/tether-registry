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
