# Connected Devices Explained

Last reviewed for version 1.3.20.

Cudy routers can report connected clients such as phones, laptops, TVs, and mesh clients. The integration can expose those clients in three related but separate ways.

## Client Devices

Client devices are Home Assistant devices created under the main router device.

They can contain live sensors and switches such as:

- IP address.
- Connection type.
- Signal.
- Online time.
- Internet access.
- DNS filter.
- VPN control.

These live entities depend on the router's current connected-device list. If a selected client goes offline, its live entities can become unavailable until the router reports it again.

## Device Trackers

`device_tracker` entities are presence-style entities.

They are controlled separately from client devices and can remain present when the client is offline. A selected tracker reports `not_home` when the client is not currently connected.

Use device trackers when you want Home Assistant presence behavior. Use client devices when you want router details and controls for a client.

## Automatic Connected Devices

**Automatically add connected devices** creates client devices and live client entities for every currently connected device reported by the router.

This is convenient, but it can create many devices on busy networks or networks with guests and temporary clients.

## Manual Connected Devices

**Manually add connected devices** lets you choose which connected clients should get client devices and live entities when automatic connected-device creation is off.

Selected manual devices stay in Home Assistant when they go offline. Their live sensors and switches become unavailable until the client reconnects.

## Automatic Device Trackers

**Automatically add device trackers for connected devices** creates `device_tracker` entities for every currently connected client with a MAC address.

This is useful if you want broad presence tracking, but it can create more trackers than most homes need.

## Tracked Devices

**Tracked devices** lets you choose specific clients that should always keep a `device_tracker` entity.

This is the best fit for phones, tablets, or other devices used in presence automations.

## Recommended Defaults

For most homes:

- Keep automatic connected-device creation off.
- Manually select only important clients.
- Keep automatic device tracker creation off.
- Select only presence devices in **Tracked devices**.

For monitoring-heavy setups:

- Turn on automatic connected-device creation if you want every current client visible.
- Turn on automatic device trackers only if broad presence tracking is intentional.

## Related Pages

- [[Options and Device Trackers]]
- [[Troubleshooting by Symptom]]
- [[FAQ]]
