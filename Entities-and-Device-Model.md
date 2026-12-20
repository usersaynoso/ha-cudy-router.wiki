# Entities and Device Model

Last reviewed for version 1.3.50.

## Contents

- [Device Classes](#device-classes)
- [Entity Categories](#entity-categories)
- [Sensors](#sensors)
- [Binary Sensors](#binary-sensors)
- [Switches](#switches)
- [Selects](#selects)
- [Buttons](#buttons)
- [Firmware Update](#firmware-update)
- [What the Integration Reads](#what-the-integration-reads)

The integration creates entities on these Home Assistant platforms: `sensor`, `binary_sensor`, `switch`, `select`, `button`, `text`, `update`, and `device_tracker`.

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

The **Band** sensor lists the primary band and every secondary carrier joined with `+` (for example `B3+B7+B78`), with each one also in the `pcc`, `scc1`, `scc2` and following attributes. Before 1.3.50 the value left out the fifth carrier on five-carrier connections.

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

### Cellular Band Switches

Added in 1.3.49. On 4G/5G routers whose cellular settings page has a band picker, the router device gets one switch per band the router offers, such as **LTE band B8** and **5G band N78**. A switch is on while the modem is allowed to use that band. Routers without 4G/5G, or whose firmware has no band picker, get none.

They are disabled by default, because a router can offer around 30 bands. Enable the ones you want from the router device's entity list (under **Configuration**).

- Each change uses the router's own **Save & Apply** and restarts the mobile connection for about 15 to 25 seconds. To change several bands with a single restart, use `cudy_router.set_cellular_bands` (see [[Services and Example Calls]]).
- The last allowed band in each list cannot be switched off; the switch shows an error instead.
- The 5G switches cover both 5G SA and 5G NSA, as the router's own page does.
- These show the *allowed* bands. The bands in use right now are shown by the **Band** sensor.
- If a firmware update stops offering a band, its switch is removed.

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

## Firmware Update

**Firmware** (an `update` entity) appears on the main router for models with the router's own Firmware page (auto-update settings). It shows the installed firmware version and turns on when the router's online check finds newer firmware.

- About twice a day, the integration asks the router to run its own **Check for update**, the same as pressing that button on the router's Firmware page. The check only asks Cudy's server; nothing is downloaded or installed.
- When a check fails (for example the router cannot reach Cudy), the entity keeps showing the installed version and the latest version stays unknown until the next check.
- The entity is read-only: install updates from the router's own web page. The entity links straight to it.
- On a Cudy P5 that is up to date the router says "The current version is the latest.", and the entity shows **Up to date**. The router's wording for an available update has not been seen on a real router yet, so any other message counts as an update, with the version taken from the message where there is one. If the entity gets this wrong on your router, see [[Known Limitations and Firmware Quirks]].

## What the Integration Reads

Depending on the detected router model and available pages, the integration reads and parses data from: modem/cellular status, connected device lists, system status, data-usage pages, SMS status, Wi-Fi status, WISP status and configuration pages, LAN status, VPN status, DHCP status, WAN status, cellular configuration, wireless configuration, VPN configuration, auto-update configuration, the router's online firmware check, and mesh status.

## Related Pages

- [[Entity Naming and Finding Entities]]
- [[Supported Model Matrix]]
- [[Known Limitations and Firmware Quirks]]
