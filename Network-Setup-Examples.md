# Network Setup Examples

Last reviewed for version 1.3.20.

These examples describe common Home Assistant and Cudy network layouts. Exact entity availability still depends on model and firmware.

## Single Cudy Router

Home Assistant and clients are on the same local network as the Cudy router.

Use the router IP address during setup, for example `192.168.10.1`.

## Cudy Behind Another Router

If the Cudy router is behind another router, Home Assistant must still be able to reach the Cudy web UI IP address.

Use the Cudy router's LAN-side address if Home Assistant is on the Cudy network, or the reachable upstream address if you have routed access.

## Access Point Mode

In access point mode, some WAN, DHCP, or routing controls may be unavailable because the Cudy device is not acting as the main router.

This is expected if the firmware hides those pages.

## Mesh Setup

Mesh-capable firmware can expose mesh nodes as separate Home Assistant devices.

Mesh values may be missing if the router does not expose node status, backhaul, LED, or reboot pages.

## Multiple Cudy Routers

Add each router as its own Cudy Router integration entry.

Use `entry_id` on service calls when you need to target one specific router.

## Cellular Failover

Cellular routers can expose modem, cellular, SMS, WAN, and traffic values when firmware provides those pages.

For automations, avoid reboot loops. Prefer a delay and a clear condition before calling `cudy_router.restart_5g_connection`.

## Related Pages

- [[Installation and Setup]]
- [[Common Automations]]
- [[Known Limitations and Firmware Quirks]]
