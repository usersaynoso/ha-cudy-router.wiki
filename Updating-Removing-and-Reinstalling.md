# Updating, Removing, and Reinstalling

Last reviewed for version 1.3.20.

## Update Through HACS

1. Open **HACS** in Home Assistant.
2. Find **Cudy Router**.
3. Download the available update.
4. Restart Home Assistant.

If HACS does not show the latest version, use the repository menu and select **Update information**.

## Manual Update

1. Download or clone the latest repository version.
2. Replace `custom_components/cudy_router` in your Home Assistant `custom_components` directory.
3. Restart Home Assistant.

Do not leave backup folders such as `cudy_router.old`, `cudy_router.bak`, or `cudy_router.new` inside `custom_components`; Home Assistant can try to import them.

## Remove The Integration Entry

1. Go to **Settings > Devices & Services**.
2. Open **Cudy Router**.
3. Remove the relevant integration entry.

This removes the config entry. Home Assistant may keep registry history for entities or devices until you clean them up from the UI.

## Remove The Custom Component

After removing the integration entry:

1. Remove `custom_components/cudy_router`.
2. Restart Home Assistant.

## Reinstall

Install again through HACS or manually, then add the integration from **Settings > Devices & Services**.

If you reuse the same router, Home Assistant may reconnect some registry history to the new entry.

## When To Restart

Restart Home Assistant after installing, updating, manually replacing, or removing the custom component.

Changing options usually only requires saving the options flow, not reinstalling the integration.

## Related Pages

- [[Release Notes and Upgrade Guide]]
- [[Installation and Setup]]
- [[Error Messages and Repairs]]
