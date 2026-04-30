# Supported Routers and Compatibility

Last reviewed for version 1.3.22.

Only the **Cudy P5** has been tested on real hardware so far.

The integration includes an explicit model capability map so unsupported module families stay hidden instead of showing dead or non-functional entities. Unknown Cudy models fall back to best-effort dynamic detection.

The following devices are mapped but have **not** been tested on real hardware yet:

- **Routers:** WR11000, WR6500, WR3600H, TR3000, WR3000E, WR3000, WR3000S, WR1500, WR1300V4.0, WR1300E, WR1300EV2, TR1200, WR1200, WR300S, R700
- **4G/5G routers:** P2, P4, P5, LT15E, LT700E, LT500, LT400E, LT300V3, LT700-Outdoor, LT400-Outdoor, IR02
- **Mesh Wi-Fi:** M11000, M3000, M1500, M1200
- **Extenders:** RE3600, RE1500, RE1200, RE1200-Outdoor

If you have one of these models, please use [[Router Compatibility Reports]] when reporting what works or what is missing.

For a scan-friendly view, see [[Supported Model Matrix]].

## What Compatibility Means

Mapped models have known model names and expected capability families. They may still expose different fields depending on firmware version, region, router mode, enabled services, or carrier features.

Entity availability depends on the router model and firmware. Not every router exposes every page or field.

## Multi-WAN Notes

R700 and other multi-WAN routers can expose per-interface WAN sensors when the router reports them: WAN1/WAN2/WAN3/WAN4 status, protocol, IP, gateway, DNS, bytes received/sent, and session upload/download.

Load balancing sensors are created only for WANs currently shown by the router.

## WAN Detail Notes

WR3000S-style WAN detail pages can expose connected time, public IP, WAN IP address, and session upload/download totals on the main WAN detail endpoint. Version 1.3.22 maps WR3000S as a standard router and keeps those WAN values visible when the router returns them.

## Emulator Maintenance

Maintainers can compare Cudy's public emulator pages with the integration capability map by running `scripts/cudy_emulator_catalog.py`. This is an offline maintenance tool and is not used by Home Assistant diagnostics at runtime.

## Related Pages

- [[Supported Model Matrix]]
- [[Router Compatibility Reports]]
- [[Known Limitations and Firmware Quirks]]
