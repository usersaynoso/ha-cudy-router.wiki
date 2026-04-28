# Installation and Setup

Last reviewed for version 1.3.20.

## HACS Installation

Use this button to open the repository directly in HACS:

[![Open your Home Assistant instance and open this repository in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=usersaynoso&repository=ha-cudy-router&category=integration)

Then download **Cudy Router** and restart Home Assistant.

If the button does not work:

1. Open **HACS** in Home Assistant.
2. Open the menu in the top-right corner.
3. Choose **Custom repositories**.
4. Add `https://github.com/usersaynoso/ha-cudy-router` as an **Integration** repository.
5. Search for **Cudy Router** in HACS and install it.
6. Restart Home Assistant.

## Manual Installation

1. Copy `custom_components/cudy_router` into your Home Assistant `custom_components` directory.
2. Restart Home Assistant.

## Setup

1. Go to **Settings > Devices & Services**.
2. Add the **Cudy Router** integration.
3. Enter the router IP address, username, and password.

The integration normalizes the host automatically. If you enter `192.168.10.1`, it will probe the router and store the working scheme as either `http://192.168.10.1` or `https://192.168.10.1`.

## Multiple Routers

The integration supports multiple router instances. Use the optional `entry_id` field on service calls to target a specific one.

## Notes

- Feature coverage varies by router model and firmware.
- The integration polls the router web UI. If the router is busy, rebooting, unreachable, or returns a different page layout, entities may be temporarily unavailable.
- If the router password changes, reauthentication is handled through the config entry.
- SSL certificate verification is disabled because Cudy routers use self-signed certificates.

## Related Pages

- [[First Run Checklist]]
- [[Network Setup Examples]]
- [[Error Messages and Repairs]]
