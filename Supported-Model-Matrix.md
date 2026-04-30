# Supported Model Matrix

Last reviewed for version 1.3.22.

This matrix is a scan-friendly view of known Cudy models. Only the **Cudy P5** has been tested on real hardware so far. Other mapped models are expected from emulator or firmware page behavior and need user reports to confirm real-world support.

## Feature Key

- **Core:** system, WAN/LAN, Wi-Fi, traffic, and basic router status where exposed.
- **Cellular:** modem and mobile network status.
- **SMS:** SMS entities and SMS panel where firmware exposes SMS pages.
- **Mesh:** mesh node devices, mesh sensors, LED control, and reboot where exposed.
- **Clients:** connected-client summary and per-client entities where exposed.
- **Multi-WAN:** multiple WAN interface sensors and load balancing where exposed.

## Model Matrix

| Model | Family | Real hardware tested | Expected feature families | Notes |
| --- | --- | --- | --- | --- |
| P5 | 4G/5G router | Yes | Core, Cellular, SMS, Clients, Settings | Current real-hardware baseline. |
| P2 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings | Needs compatibility report. |
| P4 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings | Needs compatibility report. |
| LT15E | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings | Needs compatibility report. |
| LT700E | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings | Needs compatibility report. |
| LT500 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings | Needs compatibility report. |
| LT400E | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings | Needs compatibility report. |
| LT300V3 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings | Needs compatibility report. |
| LT700-Outdoor | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings | Needs compatibility report. |
| LT400-Outdoor | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings | Needs compatibility report. |
| IR02 | 4G/5G router | No | Core, Cellular, SMS, Clients, Settings | Needs compatibility report. |
| R700 | Router | No | Core, Multi-WAN, VPN, Clients, Settings | Multi-WAN behavior needs real-hardware reports. |
| WR11000 | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| WR6500 | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| WR3600H | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| TR3000 | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| WR3000E | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| WR3000 | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| WR3000S | Router | No | Core, VPN, Clients, Settings | WAN detail support added from diagnostics in 1.3.22; needs full compatibility report. |
| WR1500 | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| WR1300V4.0 | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| WR1300E | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| WR1300EV2 | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| TR1200 | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| WR1200 | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| WR300S | Router | No | Core, VPN, Clients, Settings | Needs compatibility report. |
| M11000 | Mesh Wi-Fi | No | Core, Mesh, Clients, Settings | Needs compatibility report. |
| M3000 | Mesh Wi-Fi | No | Core, Mesh, Clients, Settings | Needs compatibility report. |
| M1500 | Mesh Wi-Fi | No | Core, Mesh, Clients, Settings | Needs compatibility report. |
| M1200 | Mesh Wi-Fi | No | Core, Mesh, Clients, Settings | Needs compatibility report. |
| RE3600 | Extender | No | Core, Clients | Needs compatibility report. |
| RE1500 | Extender | No | Core, Clients | Needs compatibility report. |
| RE1200 | Extender | No | Core, Clients | Needs compatibility report. |
| RE1200-Outdoor | Extender | No | Core, Clients | Needs compatibility report. |

## Related Pages

- [[Supported Routers and Compatibility]]
- [[Router Compatibility Reports]]
- [[Known Limitations and Firmware Quirks]]
