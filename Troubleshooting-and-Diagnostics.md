# Troubleshooting and Diagnostics

Last reviewed for version 1.3.32.

For a step-by-step list of common problems, see [[Troubleshooting by Symptom]].

## Entities Missing

Check that the router model actually exposes the relevant page or control, that the integration options for automatic or manual client creation are set correctly, and that Home Assistant has been restarted after updating the custom component.

Unsupported entities are reported for troubleshooting but are not created in Home Assistant unless the model map or live parsed router data proves support.

## Too Many Client Devices

Turn off **Automatically Add Connected Devices** and use **Manually Add Connected Devices** instead.

## Client Device Did Not Match

Open the manual connected-device picker while the client is online and select it from the list.

Legacy text-based values using MAC addresses, hostnames, and IP addresses are still read until you save the picker.

## Router Cannot Connect

Check the router IP address, username, and password, and confirm that Home Assistant can reach the router over the local network.

## Debug Report

For router-specific entity, WAN, VPN, SMS, mesh, or settings issues, run the `cudy_router.generate_debug_report` action from Home Assistant Developer Tools when a maintainer asks for live router endpoint probes.

It can take a few minutes on some routers. It returns a redacted Markdown report and also writes the same report to the Home Assistant log between `CUDY_ROUTER_DEBUG_REPORT_START` and `CUDY_ROUTER_DEBUG_REPORT_END`.

Standard Home Assistant diagnostics use cached integration data so the download can return quickly. They include an entity catalog that lists created entities, live supported entities that should be available, and blocked entities with reasons such as unsupported model, missing router page, empty parsed value, or disabled option.

Use the standard Home Assistant diagnostics download when opening an issue. Use the debug report when a maintainer needs a readable summary of router page parsing, blocked entities, or endpoint behavior.

For WISP-capable models, debug reports include WISP endpoint probes, WISP parser output, and WISP entity catalog rows. Version 1.3.30 includes the path-style WISP detail route used by the LT300 V3 emulator, the WISP page shell, detailed WISP status route candidates, compact WISP endpoints, likely WISP station interface names such as `apcli0`, and relevant LuCI/AJAX routes discovered from the WISP page. If the router exposes a WISP public IP, the report shows that field in redacted form. This helps separate WISP uplink status from modem/cellular radio status on LTE/5G routers.

For R700-style multi-WAN routers, debug reports include load-balancing probes plus individual WAN alias probes for WAN1/WAN2/WAN3/WAN4. Version 1.3.28 probes individual WAN status pages even when the load-balancing summary is incomplete, so a report can show whether the router still exposes the missing WAN interface data.

## Reporting Issues

Please use the [bug report form](https://github.com/usersaynoso/ha-cudy-router/issues/new?template=bug_report.yml) and attach the Home Assistant diagnostics file for the Cudy Router integration.

To download diagnostics, open Home Assistant and go to **Settings > Devices & services > Cudy Router**, use the three-dot menu on the affected Cudy Router entry, then choose **Download diagnostics**.

Keep the Home Assistant tab open and avoid opening the diagnostics download URL in a new tab, because that can return `401: Unauthorized`.

## Runtime Notes

- Feature coverage varies by router model and firmware.
- Some mesh values may be unavailable or reported as unknown if the router firmware does not expose them.
- The integration polls the router web UI. If the router is busy, rebooting, unreachable, or returns a different page layout, entities may be temporarily unavailable.
- If the router password changes, reauthentication is handled through the config entry.
- SSL certificate verification is disabled because Cudy routers use self-signed certificates.

## Related Pages

- [[Troubleshooting by Symptom]]
- [[Error Messages and Repairs]]
- [[Router Compatibility Reports]]
