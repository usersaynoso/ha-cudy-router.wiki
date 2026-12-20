# Router Compatibility Reports

Last reviewed for version 1.3.49.

Compatibility reports help improve support for router models that have not been tested on real hardware. P4 real-hardware testing has been reported as working in version 1.3.33. LT700 V1.0 on firmware 2.4.21 has been reported working with a 4G SIM in version 1.3.44, including cellular and Wi-Fi sensors, mesh devices and SMS. WR11000 V1.0 diagnostics have been reported with firmware 2.2.25 DE and M3600 mesh nodes; version 1.3.34 needs follow-up confirmation for the reported refresh-freeze symptom.

Version 1.3.36 adds the challenge-based login used by newer firmware (WR3000S 2.5.30 confirmed on hardware; WR3600H 2.5.30 and WR11000 2.5.34 awaiting confirmation) and fixes the network type for 5G-NSA (Cudy P5) and 3G (LT500D) connections.

Version 1.3.40 switches mesh LED control to the router's per-device LED Control page (confirmed on a WR3000S mesh with firmware 2.5.41 / 2.5.30, including firmware upgraded in place) and falls back to the older LED method when that page is missing. If LED switches on another mesh model stop changing the lights after updating, please report it with the model, firmware and diagnostics.

Version 1.3.43 fixes SMS messages staying in the Outbox on firmware that sends in two steps (reported on an LT450 EU V1.0, firmware 1.15.30; awaiting confirmation). If SMS sending from Home Assistant stops working, or a message arrives twice, after updating, please report it with the model, firmware and diagnostics.

Version 1.3.46 fixes the RE1800's connected-devices page being read twice in repeater mode (confirmed by a contributor on real hardware), and stops one Cudy router's tidy-up removing device trackers that belong to another Cudy router entry (reported with an R700 V1.0 on firmware 2.5.4 and an M1500 V1.0 on firmware 2.3.13). If client counts, Wi-Fi band or the top uploader/downloader sensors look wrong on an RE1800 or other extender, please report it with the model, firmware and diagnostics.

Version 1.3.49 adds LTE and 5G band selection, tested on a Cudy P5. If your cellular router's settings page has band checkboxes but no band switches appear, or switching a band does not stick, please report it with the model, firmware and a debug report.

Use this page when reporting a mapped-but-untested model, a new model, or firmware behavior that differs from the wiki.

## Include Router Details

Please include:

- Router model, for example `P5`, `R700`, `WR3000`, or `WR3000S`.
- Firmware version.
- Router mode, for example router, bridge, access point, mesh, or modem/cellular mode.
- Whether the router is using HTTP or HTTPS.
- Whether the router has modem, SMS, VPN, mesh, or multi-WAN features enabled.
- Whether the router uses WISP as its primary uplink, fallback uplink, or not at all.

## Include Home Assistant Details

Please include:

- Cudy Router integration version.
- Home Assistant version.
- Installation method: HACS or manual.
- Whether this is one router or one of multiple Cudy Router entries.

## Attach Diagnostics

Download diagnostics from **Settings > Devices & services > Cudy Router** using the three-dot menu on the affected integration entry. Keep the Home Assistant tab open and avoid opening the diagnostics URL in a new tab because it can return `401: Unauthorized`. Standard diagnostics use cached integration data so the download can return quickly.

Attach the diagnostics file to the [bug report form](https://github.com/usersaynoso/ha-cudy-router/issues/new?template=bug_report.yml).

## Add A Debug Report

Run `cudy_router.generate_debug_report` from Developer Tools when a maintainer asks for live router endpoint probes. This report can take a few minutes on some routers.

Use:

```yaml
service: cudy_router.generate_debug_report
data:
  include_html: true
  max_html_chars: 3000
```

Review the report before posting it publicly.

## Tell Us What Works

Mention whether these areas work, are missing, or look wrong:

- WAN sensors, including whether R700-style WAN2/WAN3/WAN4 entities appear after version 1.3.28.
- WAN connected time, public IP, WAN IP address, and upload/download totals if your router exposes them.
- System sensors, including whether CPU usage and RAM usage appear when the router web UI shows those values.
- Cellular or modem sensors, especially **Network type** and **Signal strength** on LT500D-style firmware where the router may encode values in classes such as `icon-4g2`.
- VPN sensors.
- WISP sensors, especially WISP status, SSID, public IP, protocol, signal, and whether the **WISP enabled** switch appears. If the router web UI shows **System Status > WISP**, mention whether the public IP appears on that page and include diagnostics so the path-style WISP detail route, detailed WISP status routes, likely WISP station interfaces, and discovered WISP page routes can be checked.
- LTE and 5G band switches, if your router's cellular settings page has band checkboxes: whether they appear, match the router's page, and stay changed after the connection restarts.
- SMS entities and SMS panel.
- Mesh node entities.
- Connected-client devices.
- Per-client controls.
- Writable router settings.
- Reboot buttons and services.

## Useful Screenshots Or Notes

Screenshots are optional. If you include them, avoid exposing passwords, phone numbers, message text, public IP addresses, or private device details.

Plain text notes from the router web UI are often enough.

## Related Pages

- [[Supported Model Matrix]]
- [[Supported Routers and Compatibility]]
- [[Troubleshooting and Diagnostics]]
