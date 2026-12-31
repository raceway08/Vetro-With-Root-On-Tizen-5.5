# Installed Vetro Build Record

This record identifies the Vetro widget package that the installation log shows was successfully installed on the test television.

## Device

- **TV:** Samsung UN50TU8000FXZA
- **Tizen:** 5.5
- **Firmware:** `T-NKLAKUC-2743.0`
- **Installed package ID:** `vetrotvapp.app`
- **Installed package version:** `0.7.9`
- **Service component:** `vetrotvapp.svc`

## Exact installed package

| Property | Value |
|---|---|
| File | `vetro.wgt` |
| Size | 2,262,646 bytes |
| SHA-256 | `0d0eaccfcd3f8bdd720c360f59601b2560d7c5a70bc6063034d64fabaa1d3a2d` |
| Embedded source revision | `e84b5bd931af8d17fc6f4c9c78f74073e5a872d2` |
| Embedded source dirty flag | `true` |

The exported copy at `installed-build/vetro.wgt` is byte-for-byte identical to `source/rooting/dist/vetro.wgt` in the supplied archive. The install transcript identifies `rooting/dist/vetro.wgt` as the package installed under `vetrotvapp.app`, with a successful install result.

The embedded `sourceDirty: true` marker means the build was produced from a working tree containing local changes. The supplied source directory is a working-tree snapshot that preserves the local changes and diagnostic backups included in the export. Because the build marker says the source was dirty and does not embed the dirty diff, this record cannot prove that every source file in the later export is byte-for-byte identical to the files used at the moment the installed WGT was built. The WGT itself is independently identified by its SHA-256 hash.

## Export archive

- **Archive:** `Vetro-Tizen-5.5-Source.zip`
- **SHA-256:** `c07f1d8d8c3a9b25b4c61132850ab557ab4268106d86907dc9b5cfc2ad47c811`
- **Entries:** 1,016 (including directory entries)
- **Uncompressed size:** 33,679,450 bytes

The archive contains the source snapshot, local diagnostics/backup files, and the signed installed package.

## Builds that are not the installed package

The same export also contains `vetro-9000.wgt` and `vetro-unsigned.wgt`. They are different artifacts and must not be represented as the installed package. The installation transcript shows the later `vetro-9000.wgt` install attempt stopped because the SDK reported that no target was connected.

## Signing and rebuilding

The signing certificates and private keys were not included in the export. Rebuilding and signing requires a certificate profile controlled by the person performing the build. Do not commit private signing material.

## Scope

This record identifies the artifact and its provenance; it does not claim that every feature declared in the package is working on the test television. Runtime behavior and service persistence are tracked separately in the main README.
