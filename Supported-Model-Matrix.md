# Supported Model Matrix

Last reviewed for version 1.3.51.

This matrix is a scan-friendly view of known Cudy models. The **Cudy P5**, **Cudy P4** and **Cudy LT700** have been tested on real hardware. Other mapped models are expected from emulator or firmware page behavior and need user reports to confirm real-world support.

Version 1.3.49 adds LTE and 5G band selection (switches and the `cudy_router.set_cellular_bands` action). It was tested on a real **Cudy P5**, and the requester's P5 V1.1 on firmware 2.4.27 shows the same band picker. Other cellular models get band switches only if their settings page has the same band picker; reports from other models are welcome.

Version 1.3.46 fixes the connected-devices list on the **Cudy RE1800** in repeater mode; a contributor confirmed the fix on real hardware, but no full compatibility report has been filed yet.

Version 1.3.44 lists the **Cudy LT700** (V1.0, firmware 2.4.21) as tested on real hardware with a 4G SIM, covering the cellular and Wi-Fi sensors, mesh devices, and sending, reading and deleting SMS.

Version 1.3.43 adds support for SMS firmware that saves a message before sending it in a second step (reported on an LT450 EU V1.0 with firmware 1.15.30, awaiting confirmation). The new SMS automation actions and received event were tested by a contributor on an LT700.

## Feature Key

- **Core:** system, CPU/RAM usage when live load samples are exposed, WAN/LAN, Wi-Fi, traffic, and basic router status where exposed.
- **Cellular:** modem and mobile network status.
- **SMS:** SMS entities and SMS panel where firmware exposes SMS pages.
- **Mesh:** mesh node devices, mesh sensors, LED control, and reboot where exposed.
- **Clients:** connected-client summary and per-client entities where exposed.
- **Multi-WAN:** multiple WAN interface sensors and load balancing where exposed.
- **WISP:** WISP/host-network uplink status and public IP where exposed, including path-style and query-style detailed WISP status routes; the WISP enabled switch appears only when the router exposes the safe enabled form field.

## Model Matrix

| Model | Family | Real hardware tested | Expected feature families | Notes |
| --- | --- | --- | --- | --- |
| P5 | 4G/5G router | Yes | Core, Cellular, SMS, Clients, Settings | Current real-hardware baseline. LTE/5G band selection tested in 1.3.49. |
| P2 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| P4 | 4G/5G router | Yes | Core, Cellular, SMS, Clients, Settings | Real-hardware testing reported working in 1.3.33. |
| LT15E | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| LT18 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| LT700 | 4G/5G router | Yes | Core, Cellular, SMS, Mesh, Clients, Settings | V1.0 on firmware 2.4.21 reported working in 1.3.44 with a 4G SIM: cellular, Wi-Fi, mesh devices and SMS send/read/delete. |
| LT700E | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| LT700V | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| LT700-Outdoor | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| LT500 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| LT500D | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | User report confirmed the cellular status page can encode network type and signal bars in classes such as `icon-4g2`; parsing improved in 1.3.31 and icon bar strength is preferred over RSSI-derived fallback in 1.3.32. |
| LT500E | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| LT500-Outdoor | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| LT400 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| LT400E | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| LT400V | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| LT400-Outdoor | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| LT300 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | LT300 emulator is the support source for LT300 V2-style WISP pages. |
| LT300V2 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | User diagnostics reported this as `LT300 V2.0`; WISP support added in 1.3.24, public IP probing started in 1.3.25, detailed WISP status probing improved in 1.3.27, WISP diagnostic discovery expanded in 1.3.28, and path-style WISP detail probing added in 1.3.30. |
| LT300V3 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Public emulator uses a path-style WISP detail route for public IP; support added in 1.3.30, but real hardware still needs a compatibility report. |
| IR02 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| IR04 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings, WISP | Needs compatibility report. |
| R700 | Router | No | Core, Multi-WAN, VPN, Clients, Settings | CPU/RAM usage added from the emulator-backed load endpoint in 1.3.29; multi-WAN alias probing improved in 1.3.28; still needs real-hardware reports. |
| WR11000 | Router | Partial | Core, VPN, Clients, Settings, Mesh | User diagnostics reported WR11000 V1.0 with firmware 2.2.25 DE and M3600 mesh nodes. Version 1.3.34 reduces disabled-VPN polling and adds slow-endpoint logging after a refresh-freeze report; needs follow-up confirmation from real hardware. Firmware 2.5.34 login failures are addressed by the challenge-based login added in 1.3.36 and need confirmation. |
| WR6500 | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| WR3600H | Router | No | Core, VPN, Clients, Settings | Reported unable to sign in on firmware 2.5.30; version 1.3.36 adds support for the challenge-based login and needs confirmation. |
| TR3000 | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| TR1200 | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| WR3000E | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| WR3000EV2 | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| WR3000 | Router | Partial | Core, VPN, Clients, Settings, WISP | VPN enabled switch fixed in 1.3.51; the same approach was tested by a user on WR3000 V1.0 with firmware 2.5.41 DE. Other features still need a compatibility report. |
| WR3000V2 | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| WR3000S | Router | No | Core, VPN, Clients, Settings, WISP | WAN detail support added from diagnostics in 1.3.22; challenge-based login (firmware 2.5.30+) confirmed on hardware in 1.3.36; mesh LED control via the per-device LED page confirmed on hardware (2.5.41 main, 2.5.30 node) in 1.3.40; needs full compatibility report. |
| WR3000P | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| WR1500 | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| WR1300 | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| WR1300V4.0 | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| WR1300E | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| WR1300EV2 | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| WR1300S | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| WR1200 | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| WR1200E | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| WR300 | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| WR300S | Router | No | Core, VPN, Clients, Settings, WISP | Needs compatibility report. |
| M11000 | Mesh Wi-Fi | No | Core, Mesh, Clients, Settings, WISP | Needs compatibility report. |
| M3000 | Mesh Wi-Fi | No | Core, Mesh, Clients, Settings, WISP | Needs compatibility report. |
| M3000S | Mesh Wi-Fi | No | Core, Mesh, Clients, Settings, WISP | Needs compatibility report. |
| M1800 | Mesh Wi-Fi | No | Core, Mesh, Clients, Settings, WISP | Needs compatibility report. |
| M1500 | Mesh Wi-Fi | No | Core, Mesh, Clients, Settings, WISP | Needs compatibility report. |
| M1300 | Mesh Wi-Fi | No | Core, Mesh, Clients, Settings, WISP | Needs compatibility report. |
| M1200 | Mesh Wi-Fi | No | Core, Mesh, Clients, Settings, WISP | Needs compatibility report. |
| X6 | Mesh Wi-Fi | No | Core, Mesh, Clients, Settings, WISP | Needs compatibility report. |
| RE3600 | Extender | No | Core, Clients, WISP | Needs compatibility report. |
| RE3000 | Extender | No | Core, Clients, WISP | Needs compatibility report. |
| RE1800 | Extender | No | Core, Clients, WISP | Client list fixed in 1.3.46 (confirmed on hardware in repeater mode). Needs full compatibility report. |
| RE1500 | Extender | No | Core, Clients, WISP | Needs compatibility report. |
| RE1200 | Extender | No | Core, Clients, WISP | Needs compatibility report. |
| RE1200-Outdoor | Extender | No | Core, Clients, WISP | Needs compatibility report. |

## Related Pages

- [[Supported Routers and Compatibility]]
- [[Router Compatibility Reports]]
- [[Known Limitations and Firmware Quirks]]
