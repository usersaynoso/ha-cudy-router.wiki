# Known Limitations and Firmware Quirks

Last reviewed for version 1.3.51.

## Entity Availability Varies

Different Cudy models and firmware versions expose different LuCI pages, labels, fields, and controls.

The integration creates entities only when the router model map or live parsed router data proves support.

## Read-Only Data And Writable Settings Differ

Some routers expose status values but not matching writable controls.

For example, a router may show Wi-Fi or VPN status but not expose the configuration page needed to create a working switch or select.

## Multi-WAN Differences

Multi-WAN routers can expose WAN rows differently by model and firmware.

R700-style routers may expose WAN1/WAN2/WAN3/WAN4 values, but the exact labels and available fields depend on the returned router pages.

Some single-WAN routers, including WR3000S-style firmware, expose richer WAN data on the WAN detail page instead of separate byte-counter labels. When available, the integration uses those detail values for connected time, public IP, WAN IP address, and session upload/download totals.

## Settings That Save But Do Not Apply

Some firmware, such as the WR3000 V1.0 on 2.5.41, saves a settings change and then sends the browser to a second page that applies it. Before version 1.3.51 the integration did not open that second page, so a switch such as **VPN enabled** could have no effect. If a setting still does nothing on 1.3.51 or later, open an issue with a debug report.

## VPN Page Differences

VPN protocol, tunnel IP, and connected-client count may come from different router pages.

Some firmware versions expose only part of that data.

When the router settings page exposes the selected VPN protocol, the integration prefers the matching protocol-specific status page and ignores inactive protocol pages for the main VPN status. Generic VPN pages may still be used when the active protocol page does not expose a connected-client count.

When VPN is disabled in the router settings, version 1.3.34 keeps the configured protocol label and reports zero VPN clients without polling every VPN status page. This avoids unnecessary optional endpoint requests on routers that have no active VPN session.

## SMS Requires SMS-Capable Firmware

The SMS panel and SMS entities require router firmware that exposes SMS pages.

Routers without SMS support will not show the SMS panel as a useful feature.

## Self-Signed HTTPS

Cudy routers commonly use self-signed HTTPS certificates. The integration disables SSL verification to avoid local connection failures.

Only configure trusted router addresses on your local network.

## AT Commands Are Advanced

`cudy_router.send_at_command` sends raw AT commands to the modem through the router web UI.

AT commands can expose sensitive details or change modem behavior. Use them only when you know what the command does.

## Temporary Unavailability Is Expected

Entities may become temporarily unavailable when the router is busy, rebooting, changing modem state, or returning a different page layout.

If the value stays wrong after the router is stable, collect diagnostics and a debug report.

## Firmware Update Detection Is Partly Untested

The **Firmware** update entity reads the message the router shows after its own **Check for update**. The "up to date" message ("The current version is the latest.") was confirmed on a Cudy P5. The message for an available update has not been seen on a real router yet, so the integration treats any other message as an update and takes the version from it where it can. If the entity shows an update that is not there, or misses one, run the `cudy_router.generate_debug_report` action before installing the update and attach the report to issue #55.

Routers with **Auto update** turned on may install new firmware overnight before Home Assistant notices it.

## Related Pages

- [[Supported Model Matrix]]
- [[Troubleshooting by Symptom]]
- [[Router Compatibility Reports]]
