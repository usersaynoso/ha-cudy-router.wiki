# Options and Device Trackers

Last reviewed for version 1.3.47.

The integration supports opt-in `device_tracker` entities for connected clients.

Important behavior:

- `device_tracker` entities are controlled separately from automatic client-device creation.
- **Automatically Add Device Trackers For Connected Devices** creates trackers for every currently connected client with a MAC address.
- **Tracked Devices** keeps individual `device_tracker` entities for selected clients, even after reloads or when those clients are currently offline.
- Live client sensors and switches still use entity availability from the router's current connected-device list.
- **Manually Add Connected Devices** is a picker for client devices and live client entities when automatic connected-device discovery is turned off.

## Best Choice For Most Users

For a small or simple home network, start with:

- **Automatically Add Connected Devices:** off.
- **Manually Add Connected Devices:** select only the clients you care about.
- **Automatically Add Device Trackers For Connected Devices:** off.
- **Tracked Devices:** select phones, tablets, or other devices you want to use for presence.
- **Update Interval:** keep the default 60 seconds unless you need faster updates.

For a busy network with many temporary clients, avoid automatic connected-device creation unless you really want every current client to appear as a Home Assistant device.

For a lab or monitoring-heavy setup, automatic connected-device creation can be useful, but expect more entities and more registry entries.

## Automatically Add Connected Devices

Disabled by default for new integrations.

When enabled, the integration creates client devices and live per-client entities for every currently connected device reported by the router.

These live client entities use availability to show whether the client is currently connected. This option does not control `device_tracker` creation.

## Manually Add Connected Devices

A picker of connected clients.

When **Automatically Add Connected Devices** is turned off, client devices and live client entities are only created for devices selected in this picker.

Selected manual client devices stay in Home Assistant when they go offline and their client sensors and switches become unavailable until the client reconnects.

Legacy text-based values using MAC addresses, hostnames, and IP addresses are still honored until you save the picker.

## Automatically Add Device Trackers For Connected Devices

Disabled by default.

When enabled, the integration creates `device_tracker` entities for every currently connected device with a MAC address.

## Tracked Devices

A picker of connected clients that should always keep a `device_tracker` entity.

Selected trackers persist across reloads and report `not_home` when the client is offline. When automatic connected-device discovery is turned off, this picker shows the manual connected devices selected in the previous step, or all live connected clients when no manual connected devices are selected.

## Tracker Names and Home Assistant 2026.11

From version 1.3.40, each tracker belongs to its client device and uses the device's name rather than a name of its own. On Home Assistant 2026.11 and later this avoids doubled entity IDs such as `device_tracker.laptop_laptop`; new trackers are named like `device_tracker.laptop`. Rename the client device to rename its tracker.

Home Assistant 2026.11 also disables new device trackers by default. Cudy Router trackers stay enabled, because they are only created for devices you chose to track (individually or through the automatic option). Existing trackers keep their current names and enabled state.

## Track Guest Wi-Fi Clients

Disabled by default.

When enabled, the main router device gets:

- **Guest network clients:** the number of devices on the router's guest Wi-Fi. Attributes list each guest's hostname, IP, MAC address and connection type, plus `guest_network_enabled` and `stale_entries_ignored`.
- **Guests present:** an occupancy binary sensor that is on while at least one guest is connected.

How guests are recognised:

- A device counts as a guest when the router labels its connection as a guest network, or when its IP address is outside the main LAN range. Guests joined through a mesh unit are labelled "Mesh", so the address is what identifies them.
- The router keeps departed guests in its device list for around ten minutes. When the router's ARP table can be read, a guest must also appear there, so the count usually drops within a few minutes of a guest leaving. `stale_entries_ignored` shows how many listed guests were skipped for this reason.
- When guest Wi-Fi is switched off, the count is 0 and `guest_network_enabled` is `false`.

This option only adds the guest count. It does not change how client devices, live client entities or trackers are created. Turning it off removes both guest entities.

## Update Interval

Controls how often the router is polled for new data. The default is **60 seconds**. Accepted range is 15 to 3600 seconds, in steps of 5.

## Strict HTTPS

Disabled by default. Added in 1.3.47 and also offered on the setup screen.

When enabled, the integration only ever talks to the router over HTTPS:

- It does not fall back to plain HTTP when HTTPS fails.
- It refuses to follow the router if the router redirects it from an HTTPS page to a plain HTTP one, so nothing is sent unencrypted.
- A router address saved as `http://...` is used as `https://...`.

Turn on HTTPS (or **HTTPS Only**, where the firmware offers it) in the router's web interface first. If the router does not answer over HTTPS, the form shows "The router did not answer over HTTPS" and nothing is saved.

## HTTPS Certificate Fingerprint (SHA-256)

Empty by default. Added in 1.3.47 and also offered on the setup screen.

Cudy routers use self-signed certificates, so Home Assistant cannot check them the way a browser checks a website. Entering the router's certificate fingerprint pins that one certificate: every connection checks it during the HTTPS handshake, before the password, login cookie or any request is sent, and refuses to continue if it does not match. This works with or without **Strict HTTPS**, but turning both on is the strongest setting.

To find the fingerprint:

- In a browser, open the router's web page over HTTPS, view the certificate details and copy the **SHA-256** fingerprint.
- Or, from a computer on the same network, run `openssl s_client -connect 192.168.10.1:443 </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha256` (use your router's address).

The field accepts the fingerprint with or without colons, in either case, or pasted straight from openssl's `sha256 Fingerprint=...` output. It is saved as `AB:CD:...`.

When you save, the integration connects with the new fingerprint first. If the router presents a different certificate, the form shows the fingerprint the router presented. Only use that value if it matches what your browser shows for the router.

After a firmware update or a new certificate, the fingerprint no longer matches:

- Entities become unavailable and the Home Assistant log names both the saved and the presented fingerprint. Nothing is sent to the router.
- After a restart, the integration card shows the same message and keeps retrying.
- Check the new fingerprint, enter it under **Configure**, and the integration reconnects by itself.

Clear the field to turn the check off.

## Mesh Node On Device Trackers

Added in 1.3.47. On a Cudy mesh, each connected client's `device_tracker` shows which mesh unit it is connected to:

- `mesh_node`: the name of the unit, for example `Living Room`. Clients on the main unit show the main unit's mesh name, or the router model when it has none.
- `mesh_node_mac`: the MAC address of the satellite. Not set for the main unit.

Each mesh unit's **Connected devices** sensor also lists the clients that unit reports in a `clients` attribute (MAC address, hostname and IP for each).

If a satellite's device list cannot be read on a refresh (for example while it reboots), clients that might be on it get no `mesh_node` for that refresh rather than being shown on the wrong unit. A tracker for a client that is not connected has no `mesh_node`. See [[Dashboard Examples]] for a per-unit dashboard card.

## Client Device Behavior

Client device creation is intentionally separate from router-level summary sensors.

Summary sensors like total clients and top uploader/downloader remain on the main router device. Per-client IP, signal, online time, internet access, and DNS filter entities live on client devices. Mesh node entities live on mesh devices. Router settings stay on the main router device.

## Related Pages

- [[Connected Devices Explained]]
- [[Entities and Device Model]]
- [[FAQ]]
