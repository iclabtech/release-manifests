# IdentifyCapacity · ICLab Platform release manifests

GH-Pages-hosted manifest URLs consumed by the in-product **Check for Updates** button shipped in ICLab Platform v3.0.5+.

| channel | URL |
|---|---|
| stable | https://identifycapacity.github.io/release-manifests/stable.json |
| beta | https://identifycapacity.github.io/release-manifests/beta.json |
| dev | https://identifycapacity.github.io/release-manifests/dev.json |

Schema: see `iclab/MANIFEST_SCHEMA_V2_SPEC.md` in the iclab-bus coordination repo.

## Operator workflow per release

1. Build release artifacts (image · agent binaries · web · migrations) via IMAGE_BUILD_RECIPE §3.
2. Run `tools/pack_offline.py vX.Y.Z` to produce `update-iclab-platform-vX.Y.Z.zip` (~500-800 MB).
3. Upload ZIP + agent binaries to GitHub Releases on `IdentifyCapacity/iclab-platform`.
4. Upload ZIP to `iclab.identifycapacity.com` portal (air-gapped-customer download surface).
5. Edit `stable.json` (or `beta.json`/`dev.json`) here with the new manifest content per `MANIFEST_SCHEMA_V2_SPEC.md`.
6. Commit + push · GH Pages serves updated manifest within ~1min.
7. Customers' Check-Online polls find the update + display delta.

## Customer workflows

- **Online-connected customer**: clicks Check-Online → manifest fetched here → payload URLs resolved → applies.
- **Air-gapped (air-gapped-class)**: ops downloads ZIP from portal → USB → uploads via UpdateSystemModal → applies.
