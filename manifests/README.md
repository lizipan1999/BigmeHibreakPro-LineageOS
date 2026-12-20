# Local manifests

`scripts/build/buildserver-pipeline.sh` copies `*.xml` here into `.repo/local_manifests/` on
every build (files that still contain `OWNER` are skipped); there are none at the moment.
`flavors/gapps.xml` brings in MindTheGapps and is copied when gapps is built (`HIBREAK_FLAVORS`,
docs/building.md). The device and vendor trees are not synced: the build scripts upload
them (`scripts/ci/hcloud-build.sh`).

LineageOS platform projects are **not** listed here. The build uses a floating
`lineage-23.2` branch from `https://github.com/LineageOS/android.git` (see
docs/lineage-sync.md). The only SHA pin under `manifests/` is MindTheGapps in
`flavors/gapps.xml`. There is no roomservice manifest in this repository.
