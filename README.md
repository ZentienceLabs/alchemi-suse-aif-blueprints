# AlchemiStudio — SUSE AI Factory Blueprints (retired)

This repo was our staging copy of the AlchemiStudio blueprint. It is **retired** (2026-12-01).

Since SUSE AI Factory 2.4.0, partner blueprints come out of the box: the aif-operator chart syncs
[SUSE/partner-blueprints](https://github.com/SUSE/partner-blueprints) (`partners/alchemistudio/`)
into every cluster through a Fleet GitRepo (`partnerBlueprints.enabled: true` by default). That
repo is the only place the AlchemiStudio blueprint lives now; new versions go there by pull request.

- Chart source: `alchemi-suse-marketplace` (`charts/`), published to `alchemi-public-helm-charts`
  and pulled into the Rancher partner charts catalog.
- History of this repo is kept for reference only. Do not install from it.
