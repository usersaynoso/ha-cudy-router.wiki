# Maintainer and Contributor Guide

Last reviewed for version 1.3.20.

This page is for contributors changing integration behavior or router compatibility. User-facing setup help lives in the other wiki pages.

## Router Compatibility Changes

For router page-shape or endpoint compatibility fixes, add both:

- A parser fixture test.
- A `collect_router_data` test that proves endpoint selection and merged output.

Do not rely only on source-string assertions for compatibility changes.

## Model Capability Map

Keep the model capability map aligned with:

- Runtime entity creation.
- README and wiki compatibility wording.
- `Supported-Model-Matrix.md`.
- Router compatibility reports from real hardware.

## Emulator Catalog

Use `scripts/cudy_emulator_catalog.py` to compare Cudy public emulator pages with the integration capability map.

This tool is for maintenance and is not used by Home Assistant diagnostics at runtime.

## Documentation Sync

When behavior changes, update the affected README or wiki pages in the same work:

- Entity and device behavior.
- Options flow behavior.
- Service fields and examples.
- Troubleshooting steps.
- Dashboard or automation examples.
- Supported model matrix and compatibility notes.

## Release Documentation

For release-bearing work:

- Update `Release-Notes-and-Upgrade-Guide.md` for the manifest version.
- Add or update `Last reviewed for version <manifest_version>` on touched wiki pages.
- Push the wiki update before reporting the release complete unless the user explicitly asks not to publish wiki changes.

## Related Pages

- [[Release Notes and Upgrade Guide]]
- [[Supported Model Matrix]]
- [[Router Compatibility Reports]]
