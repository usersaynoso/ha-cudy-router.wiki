# Release Notes and Upgrade Guide

Last reviewed for version 1.3.20.

Use this page with the [GitHub releases page](https://github.com/usersaynoso/ha-cudy-router/releases). GitHub releases are the source of truth for the exact published version history.

## Current Version

Current documented version: **1.3.20**.

For each release, this page should be updated with:

- What changed for users.
- What users may notice after updating.
- Any action users need to take.
- Compatibility or router-model changes.
- Troubleshooting notes for the new version.

## Upgrade Through HACS

1. Open **HACS** in Home Assistant.
2. Find **Cudy Router**.
3. Download the available update.
4. Restart Home Assistant.
5. Open the Cudy Router device and confirm the expected entities are available.

If HACS still shows an older version, use **Update information** from the HACS repository menu and check the GitHub releases page.

## Manual Upgrade

1. Download or clone the new repository version.
2. Replace `custom_components/cudy_router`.
3. Restart Home Assistant.
4. Confirm the integration loads and the main router device updates.

Do not leave backup folders such as `cudy_router.old`, `cudy_router.bak`, or `cudy_router.new` inside `custom_components`.

## Post-Upgrade Checklist

- Confirm Home Assistant has restarted after the update.
- Check the main router device for unavailable entities.
- Check connected-device and tracker options if client behavior changed.
- Check the SMS panel if your router supports SMS.
- Run `cudy_router.generate_debug_report` if WAN, VPN, SMS, mesh, or settings values look wrong.

## Related Pages

- [[Updating, Removing, and Reinstalling]]
- [[First Run Checklist]]
- [[Error Messages and Repairs]]
