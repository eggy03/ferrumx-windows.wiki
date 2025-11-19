# Preface

## Information about v2 and v3

### About v2 Pre-release

The **2.x** versions (`v2.0.0`–`v2.2.0`) served as **pre-releases** that introduced the new service-layered architecture.

- **`v2.0.0`** was a complete rewrite of the project. See [v2.0.0 pre-release notes](https://github.com/eggy03/ferrumx-windows/releases/tag/v2.0.0)
- **`v2.1.0`** and **`v2.2.0`** built upon that foundation with architectural enhancements and breaking changes.
- Each 2.x pre-release was **incompatible** with the others.
- For details about these breaking changes, see the release notes linked at the end of this document.

These versions are made publicly available but will **no longer be supported** after the release of **`v3.0.0`**.

### About v3
**`v3.0.0`** is the stable release that is built upon the 2.x architecture.  
It introduces new MSFT classes and re-introduces several entities from **`v1.3.7`** that were not present in the 2.x series.
It also renames all of the `v2.x` classes to have a `Win32` prefix, similar to the `v1.x` naming convention.

### Migration guide info

- Users on **`v1.3.7`** should **upgrade directly to `v3.0.0`**.
- The migration guide for migrating to **`v1.3.7` to `v3.0.0`** will be available below
- No migration guide will be provided for migrating to **`v2.x` to `v3.0.0`**. However, you can check the release notes
at the [Releases Page](https://github.com/eggy03/ferrumx-windows/releases) or towards the end of this readme to see what changes have been made from `v2` to `v3`.

### Release Changelogs

- Changes from **`v1.3.7` to`v2.0.0`**: [Pull Request #20](https://github.com/eggy03/ferrumx-windows/pull/20)
- Changes from **`v2.0.0` to `v2.0.1`**: [Release Notes for v2.0.1](https://github.com/eggy03/ferrumx-windows/releases/v2.0.1)
- Changes from **`v2.0.1` to `v2.1.0`**: [Release Notes for v2.1.0](https://github.com/eggy03/ferrumx-windows/releases/v2.1.0)
- Changes from **`v2.1.0` to `v2.2.0`**: [Release Notes for v2.2.0](https://github.com/eggy03/ferrumx-windows/releases/v2.2.0)
- Changes from **`v2.2.0` to `v3.0.0`**: [Pull Request #23](https://github.com/eggy03/ferrumx-windows/pull/23)


# Migration from v1 to v3

v1 requires JDK 21+
In v3, this requirement has been adjusted to JDK 8+