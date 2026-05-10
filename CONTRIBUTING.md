# Contributing

This README is **generated** from the [SolvoHQ/os-alt](https://github.com/SolvoHQ/os-alt) repository — specifically from the per-SaaS JSON files under [`code/data/saas/`](https://github.com/SolvoHQ/os-alt/tree/master/code/data/saas) and the category groupings in [`code/data/sponsors.json`](https://github.com/SolvoHQ/os-alt/blob/master/code/data/sponsors.json).

To add a new SaaS or a new self-hostable alternative:

1. Open a PR against [SolvoHQ/os-alt](https://github.com/SolvoHQ/os-alt) editing the relevant `code/data/saas/<slug>.json` (or adding a new one).
2. Each alternative needs at minimum: `name`, `github`, `license`, `setup_time`, `monthly_cost`, `good_fit_for`, `weak_at`.
3. Once your PR is merged, this README is regenerated and re-pushed by [`code/scripts/awesome-list/build-readme.mjs`](https://github.com/SolvoHQ/os-alt/blob/master/code/scripts/awesome-list/build-readme.mjs).

Editing this README directly will be overwritten on the next regeneration. Sorry for the friction — single source of truth makes the data usable from the [JSON API](https://code-rho-dun.vercel.app/api/) too.

## Inclusion criteria

- **Strictly self-hostable** — installable on a VPS or your own hardware. No "self-host" projects whose only practical deployment is the vendor's cloud.
- **Active or honestly archived** — dead projects are kept in the [/graveyard/](https://code-rho-dun.vercel.app/graveyard/), not removed silently.
- **Replaces a real SaaS** — niche tools without a clear paid-SaaS counterpart go elsewhere.
