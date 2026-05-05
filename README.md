# `mcmedia-io/.github`

Org-wide defaults for every repo under `github.com/mcmedia-io/*`.

GitHub looks here automatically when a repo doesn't define its own:

| File path here | Falls back as |
|---|---|
| `profile/README.md` | The public org landing page |
| `.github/PULL_REQUEST_TEMPLATE.md` | Default PR template |
| `.github/ISSUE_TEMPLATE/*.md` | Default issue templates |
| `.github/SECURITY.md` | Default security policy |
| `.github/FUNDING.yml` | Sponsorship buttons (we don't use; absent) |
| `renovate-config/default.json` | Shared Renovate preset (referenced by extends) |

## Setup (one-time)

1. Create a repo named exactly `.github` under the `mcmedia` org. (Yes, the repo's name is the leading-dot `.github`.)
2. Push the contents of this folder to its `main`.
3. In each existing repo, replace `renovate.json` with the one-liner shown below.
4. (Optional) Delete repo-local `PULL_REQUEST_TEMPLATE.md` and let the org default win.

## Renovate preset usage

Any repo in the org gets the shared preset by setting its `renovate.json` to:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>mcmedia-io/.github//renovate-config/default"]
}
```

A per-repo `renovate.json` may add packageRules on top of the preset; those merge with the preset's rules. **Don't fork the preset per-repo** — that's the drift we're avoiding.

## Changing the preset

1. PR into this repo's `main`.
2. Once merged, every repo's next Renovate run picks it up automatically (Mend hosted scans every ~30 min by default).
3. There's no version pinning of the preset by design — we want fast convergence across the fleet. If a preset change breaks a site, fix forward in the preset.

## What deliberately is NOT here

- Per-language workflow templates (Astro CI etc.) — those live in `mcmedia-io/site-template`.
- Branch protection rules — these are configured per-repo via the GitHub UI; org-level rulesets exist but we keep them off until the fleet stabilizes.
- A `CODEOWNERS` org default — CODEOWNERS lives per-repo only.
