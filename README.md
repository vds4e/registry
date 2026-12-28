# VDS4E Device Package Registry

Central catalog metadata for VDS4E virtual device packages.

## Publication Status

Public OCI artifact distribution on GitHub Container Registry (`ghcr.io/vds4e/...`) is **planned and not yet published**.

All 11 official device models listed in [`catalog.json`](./catalog.json) currently ship bundled inside the core repository at [`vds4e/vds4e/device-models/examples`](https://github.com/vds4e/vds4e/tree/main/device-models/examples) and are loaded from local package directories.

## Working with Local Packages

```bash
# List packages in a local workspace
vds-cli device-package list

# Validate a device package manifest
vds-cli device-package validate device-models/examples/bosch-bme280
```

## Catalog Index

The package catalog metadata is maintained in [`catalog.json`](./catalog.json).
