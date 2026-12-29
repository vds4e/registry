# VDS4E Device Package Registry

Central catalog metadata for VDS4E virtual device packages.

## Find a bundled model

The [catalog](catalog.json) records model IDs, buses, drivers and versions. Its entries describe bundled packages. No package is publicly available on GHCR yet.

Run these commands from the root of a [VDS4E source checkout](https://github.com/vds4e/vds4e) with the CLI installed.

```bash
find device-models/examples -name device-package.yaml -print
vds-cli device-package validate device-models/examples/bosch-bme280
```

## Query a registry

`vds-cli device-package list vds4e` asks the GitHub Packages API for published packages. It needs a GitHub token with `read:packages` (`GITHUB_TOKEN` or `--token`) and never lists local packages.
