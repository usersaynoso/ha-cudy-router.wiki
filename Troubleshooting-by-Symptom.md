# Troubleshooting By Symptom

Last reviewed for version 1.3.46.

For short answers to common questions, see [[FAQ]]. If you are testing an unverified router model, see [[Router Compatibility Reports]].

## Entities Are Missing

Check the basics first:

1. Confirm the router model exposes the relevant page or setting in its own web UI.
2. Check **Configure Cudy Router** options, especially connected-device and tracker options.
3. Restart Home Assistant after updating the custom component.
4. Run `cudy_router.generate_debug_report` and look for blocked entity reasons.

Some missing entities are expected when the router firmware does not expose the related page or value.

See [[Known Limitations and Firmware Quirks]] for common reasons a router may expose fewer entities than another model.

## Router Cannot Connect

1. Confirm the router IP address is correct.
2. Confirm the username and password work in the router web UI.
3. Confirm Home Assistant can reach the router over the local network.
4. Try entering the host as an IP address without `http://` or `https://`; the integration probes the working scheme.
5. If the router shows "Invalid authentication" although the password works in the web UI, check the firmware. Firmware such as 2.5.30 (WR3600H, WR3000S) and 2.5.34 (WR11000) uses a challenge-based login that version 1.3.36 supports; update the integration and try again.
6. From version 1.3.45, a router that does not answer at all shows **Failed to connect** instead of **Invalid authentication**, and the log says which it was. Check the Home Assistant log for a `cudy_router` warning before changing the password.

## People Lose Their Device Trackers After A Restart

If you have more than one Cudy router set up and a Person shows **unknown** after a restart, with its device tracker list empty, update to version 1.3.46 or later. Before that version, one router's startup tidy-up could remove trackers belonging to another router, and Home Assistant does not restore the Person links on its own.

After updating, re-add the trackers once under **Settings > People**. They now stay put across restarts.

## Extender Shows Unavailable Client Count Or Keeps Retrying Setup

On an RE1800 in repeater mode, versions before 1.3.46 could read the connected-devices page twice and retry setup. Update to 1.3.46 or later.

## Too Many Client Devices

Turn off **Automatically add connected devices**.

Then use **Manually add connected devices** to select only the clients you want Home Assistant to keep.

## Offline Clients Still Appear

This can be normal.

Selected manual client devices and selected `device_tracker` entities are persistent Home Assistant selections. They are not deleted only because the client is currently offline.

Live client sensors and switches can become unavailable until the client reconnects. Selected trackers report `not_home`.

## SMS Panel Is Missing

1. Confirm your router model and firmware expose SMS support.
2. Confirm SMS entities such as `SMS inbox`, `SMS outbox`, or `SMS unread` exist.
3. Open **Configure Cudy Router** and enable **Show Cudy SMS in sidebar**.
4. Try opening `/cudy-router-sms` directly.

The SMS panel is only useful on SMS-capable routers.

## WAN Or VPN Values Look Wrong

1. Check whether the same value is visible in the router web UI.
2. Run `cudy_router.generate_debug_report` with `include_html: true`.
3. Attach Home Assistant diagnostics to a bug report.

For multi-WAN routers, values depend on which WAN rows and status pages the router exposes.

For R700-style multi-WAN routers, version 1.3.28 probes the individual WAN aliases even if the load-balancing summary only reports WAN1. This should restore WAN2/WAN3/WAN4 entities when the router exposes real data on those individual WAN pages.

For WR3000S-style WAN detail pages, version 1.3.22 can expose connected time, public IP, WAN IP address, and session upload/download totals when those values are present in diagnostics.

For VPN routers, protocol, tunnel IP, and client count can come from different pages. If one of those values still looks wrong after version 1.3.21, include the debug report with HTML so the returned VPN page layout can be checked.

If the router model is not tested on real hardware yet, include a compatibility report with your issue.

## Entities Stop Updating Until Reload

The integration publishes one combined refresh snapshot. If one router endpoint is very slow or times out, all entities can appear stale because Home Assistant keeps the previous successful snapshot.

Version 1.3.34 skips VPN status page polling when the router settings say VPN is disabled. It also logs slow router requests after 10 seconds. If this symptom continues, enable debug logging for `custom_components.cudy_router`, wait for the next missed refresh, and include any **Slow router request** warnings in the issue. The warning names the LuCI path and redacts common client identifiers.

## WISP Is The Primary WAN But Cellular Entities Still Show

This can be normal on LTE/5G routers.

Cellular/modem entities describe the mobile radio and SIM state. They do not always mean cellular is the active primary uplink.

For WISP-capable models on version 1.3.24 or later, check the WISP entities instead:

- WISP status.
- WISP SSID.
- WISP public IP, if the router shows one in the WISP GUI.
- WISP protocol.
- WISP signal and quality.
- WISP channel details.

If those entities are missing on a model that should support WISP, run `cudy_router.generate_debug_report` with `include_html: true` and include a compatibility report. Version 1.3.30 and later debug reports include the LT300 V3-style path WISP detail probe, query-style detailed WISP status probes, the WISP page shell, likely WISP station interface probes, discovered WISP page AJAX routes, and redacted WISP parser output, which can confirm whether the router exposed a WISP public IP value.

## HACS Still Shows An Old Version

1. Open HACS.
2. Find **Cudy Router**.
3. Use the repository menu and select **Update information**.
4. Download the newer version if HACS offers it.
5. Restart Home Assistant.

If HACS still does not show a new release, check the GitHub releases page and wait for HACS metadata to refresh.

## Debug Report Is Too Large

Run `cudy_router.generate_debug_report` with a smaller `max_html_chars` value, or set `include_html` to `false`.

```yaml
service: cudy_router.generate_debug_report
data:
  include_html: false
  max_html_chars: 0
```

## Related Pages

- [[Error Messages and Repairs]]
- [[Troubleshooting and Diagnostics]]
- [[FAQ]]
