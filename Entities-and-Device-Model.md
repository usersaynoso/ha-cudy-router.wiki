# Entities and Device Model

Last reviewed for version 1.3.47.

## Contents

- [Device Classes](#device-classes)
- [Entity Categories](#entity-categories)
- [Sensors](#sensors)
- [Binary Sensors](#binary-sensors)
- [Switches](#switches)
- [Selects](#selects)
- [Buttons](#buttons)
- [What the Integration Reads](#what-the-integration-reads)

The integration creates entities on these Home Assistant platforms: `sensor`, `binary_sensor`, `switch`, `select`, `button`, `text`, and `device_tracker`.

Entity availability depends on the router model and firmware. Not every router exposes every page or field.

## Device Classes

The integration is structured around three device classes.

### Main Router

The main router device is the parent device for the integration. Router-wide sensors, configuration entities, reboot actions, and router-level diagnostics live here.

Examples: modem and WAN status, traffic and SMS counters, system CPU/RAM usage when reported, DHCP and VPN sensors, Wi-Fi status sensors, writable router settings, main router LED control, and the reboot button.

### Mesh Nodes

Each detected mesh satellite is exposed as its own Home Assistant device under the main router.

Mesh node devices can expose: node name, model, MAC, IP, firmware, hardware, status, backhaul, connected-device count, a per-node LED switch, and a per-node reboot button. From version 1.3.47 the connected-device count sensor lists the unit's clients in a `clients` attribute, and client device trackers show their unit as `mesh_node` (see [[Options and Device Trackers]]).

### Connected Client Devices

Connected clients can also be exposed as separate Home Assistant devices under the main router.

Client devices can expose: IP address, connection type, signal, online time, client upload rate, client download rate, internet access switch, DNS filter switch, and VPN switch.

## Entity Categories

- Writable router settings live under **Configuration**.
- Technical read-only values live under **Diagnostic**.
- Operational controls like reboot buttons or per-client access switches remain normal control entities.

## Sensors

### Modem / Cellular

Network type, Signal strength, SIM slot, Connected time, Cell information, RSRP, RSRQ, SINR, RSSI, Band, Public IP, WAN IP, IMEI, IMSI, ICCID, Mode, Bandwidth, Session upload, Session download.

On LT500D-style cellular status pages, Cudy may encode the network generation and signal bars together in an icon class such as `icon-4g2`. The integration reports that as **Network type: 4G** and **Signal strength: 2**. If the detailed page also exposes RSSI, the icon bar value is preferred for **Signal strength** because it matches the router UI's 0-4 bar display.

### WAN

Protocol, Connected time, Public IP, WAN IP, WAN Subnet mask, Gateway, DNS, WAN bytes received, WAN bytes sent, Session upload, Session download.

When both modem and WAN modules are present, duplicate fields (connected time, public IP, WAN IP, session upload/download) are suppressed from the WAN module to avoid redundant entities.

### WISP

WISP status, WISP SSID, WISP BSSID, WISP public IP, WISP signal, WISP quality, WISP channel, WISP channel width, WISP protocol, WISP transmit power.

On LTE/5G routers, WISP entities can coexist with modem entities. Modem entities describe the cellular radio; WISP entities describe the host-network uplink.

### Data Usage

Current session traffic, Monthly traffic, Total traffic.

### System

Uptime, Local time, Firmware version, CPU usage, RAM usage.

### SMS

SMS inbox, SMS outbox, SMS unread.

### Wi-Fi

WiFi 2.4G SSID, WiFi 2.4G channel, WiFi 5G SSID, WiFi 5G channel.

### LAN

LAN IP, Subnet mask, LAN MAC, Bytes received, Bytes sent.

### DHCP

IP Start, IP End, Preferred DNS, Default Gateway, Leasetime.

### VPN

VPN protocol, VPN clients, VPN tunnel IP.

### Load Balancing

Load balancing WAN1, Load balancing WAN2, Load balancing WAN3, Load balancing WAN4.

### Connected Device Summary

Device count, LAN ARP entries, WiFi 2.4G clients, WiFi 5G clients, WiFi 6G clients (routers with a 6 GHz band), Wired clients, Total clients, Guest network clients (when **Track guest Wi-Fi clients** is on), Top downloader speed, Top downloader MAC, Top downloader hostname, Top uploader speed, Top uploader MAC, Top uploader hostname, Total download speed, Total upload speed, Mesh devices connected.

### Connected Client Detail Sensors

When client devices are enabled, each matched connected client can expose: IP address, Connection type, Signal, Online time, Client upload, Client download (Mbit/s). With automatic adding on, clients that connect after Home Assistant starts get these sensors on the next refresh.

### Mesh Node Sensors

Each mesh node can expose: Name, Model, MAC address, Firmware, Status, IP address, Connected devices, Hardware, Backhaul.

## Binary Sensors

**Guests present** (occupancy) is created on the main router when **Track guest Wi-Fi clients** is on. It is on while **Guest network clients** is above 0. See [[Options and Device Trackers]].

## Switches

### Router Configuration Switches

Cellular enabled, Data roaming, Smart Connect, WiFi 2.4G enabled, WiFi 5G enabled, WiFi 2.4G hidden network, WiFi 5G hidden network, WiFi 2.4G separate clients, WiFi 5G separate clients, VPN enabled, VPN site-to-site, Auto update, WISP enabled, LED.

The WISP enabled switch appears only when the router exposes the safe writable WISP enabled field.

### Mesh Node Switches

LED per node.

### Per-Client Switches

Internet access, DNS filter, VPN.

## Selects

SIM slot, Network mode, Network search, APN profile, PDP type, WiFi 2.4G mode, WiFi 2.4G channel width, WiFi 2.4G channel, WiFi 2.4G transmit power, WiFi 5G mode, WiFi 5G channel width, WiFi 5G channel, WiFi 5G transmit power, VPN protocol, VPN default rule, VPN client access, VPN policy, Auto update time.

Settings like the SIM slot can be changed directly from Home Assistant, for example switching between `Sim 1` and `Sim 2`.

## Buttons

- Main router reboot.
- Mesh node reboot per node (sends the router's own reboot form and logs an error if the router does not confirm it).
- WISP scan and WISP connect on WISP-capable models. Use them with the **WISP network** select and the write-only **WISP password** text entity (the password is never shown in the entity state).

## What the Integration Reads

Depending on the detected router model and available pages, the integration reads and parses data from: modem/cellular status, connected device lists, system status, data-usage pages, SMS status, Wi-Fi status, WISP status and configuration pages, LAN status, VPN status, DHCP status, WAN status, cellular configuration, wireless configuration, VPN configuration, auto-update configuration, and mesh status.

## Related Pages

- [[Entity Naming and Finding Entities]]
- [[Supported Model Matrix]]
- [[Known Limitations and Firmware Quirks]]
