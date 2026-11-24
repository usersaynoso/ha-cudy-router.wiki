# Supported Routers and Compatibility

Last reviewed for version 1.3.44.

The **Cudy P5**, **Cudy P4** and **Cudy LT700** (V1.0, firmware 2.4.21) have been tested on real hardware.

The integration includes an explicit model capability map so unsupported module families stay hidden instead of showing dead or non-functional entities. Unknown Cudy models fall back to best-effort dynamic detection.

The following devices are mapped but have **not** been tested on real hardware yet:

- **Routers:** WR11000, WR6500, WR3600H, TR3000, TR1200, WR3000E, WR3000EV2, WR3000, WR3000V2, WR3000S, WR3000P, WR1500, WR1300, WR1300V4.0, WR1300E, WR1300EV2, WR1300S, WR1200, WR1200E, WR300, WR300S, R700
- **4G/5G routers:** P2, LT15E, LT18, LT700E, LT700V, LT700-Outdoor, LT500, LT500E, LT500-Outdoor, LT400, LT400E, LT400V, LT400-Outdoor, LT300, LT300V2, LT300V3, IR02, IR04
- **Mesh Wi-Fi:** M11000, M3000, M3000S, M1800, M1500, M1300, M1200, X6
- **Extenders:** RE3600, RE3000, RE1800, RE1500, RE1200, RE1200-Outdoor

If you have one of these models, please use [[Router Compatibility Reports]] when reporting what works or what is missing.

For a scan-friendly view, see [[Supported Model Matrix]].

## What Compatibility Means

Mapped models have known model names and expected capability families. They may still expose different fields depending on firmware version, region, router mode, enabled services, or carrier features.

Entity availability depends on the router model and firmware. Not every router exposes every page or field.

## System Load Notes

Version 1.3.29 reads live LuCI load samples from routers that expose them, including the R700 emulator. Those routers can show **CPU usage** and **RAM usage** sensors on the main router device. Routers that do not return live load samples keep those entities hidden.

## Multi-WAN Notes

R700 and other multi-WAN routers can expose per-interface WAN sensors when the router reports them: WAN1/WAN2/WAN3/WAN4 status, protocol, IP, gateway, DNS, bytes received/sent, and session upload/download.

Load balancing sensors are created only for WANs currently shown by the router.

Version 1.3.28 probes the individual R700 WAN aliases even when the load-balancing summary is incomplete, so WAN2/WAN3/WAN4 can still appear if their own status pages expose real data.

## WAN Detail Notes

WR3000S-style WAN detail pages can expose connected time, public IP, WAN IP address, and session upload/download totals on the main WAN detail endpoint. Version 1.3.22 maps WR3000S as a standard router and keeps those WAN values visible when the router returns them.

## WISP Notes

Version 1.3.24 adds a separate WISP module for emulator-confirmed WISP-capable models, including LT300 V2 devices reported as `LT300 V2.0`.

WISP sensors describe the host-network uplink: status, SSID, BSSID, public IP, signal, quality, channel, channel width, protocol, and transmit power when the router exposes those values. The **WISP enabled** switch is created only when the router exposes the real writable enabled field.

Version 1.3.26 also checks the full WISP status page used by LT300 V2 firmware when public IP, BSSID, channel, or channel width values are not present on the compact WISP status/data endpoints. Version 1.3.28 expands diagnostics with likely WISP station interface probes and discovered WISP page routes. Version 1.3.30 adds the path-style WISP detail route used by the LT300 V3 emulator for **WISP public IP**.

Cellular/modem entities can still appear on LTE/5G routers because they describe the cellular radio. Use the WISP status and protocol entities to confirm when WISP is the active primary uplink.

## Emulator Maintenance

Maintainers can compare Cudy's public emulator pages with the integration capability map by running `scripts/cudy_emulator_catalog.py`. This is an offline maintenance tool and is not used by Home Assistant diagnostics at runtime.

## Related Pages

- [[Supported Model Matrix]]
- [[Router Compatibility Reports]]
- [[Known Limitations and Firmware Quirks]]
