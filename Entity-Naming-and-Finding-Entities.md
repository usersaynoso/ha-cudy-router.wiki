# Entity Naming and Finding Entities

Last reviewed for version 1.3.40.

Home Assistant creates entity IDs from the integration name, device name, and entity name. The exact IDs can vary by your router model, firmware, Home Assistant version, and any names you have customized.

## Find Entity IDs

1. Open **Settings > Devices & services**.
2. Open **Cudy Router**.
3. Select the router, mesh node, or client device.
4. Open the entity you want to use.
5. Copy the entity ID from the entity settings or more-info dialog.

You can also use **Developer Tools > States** and search for `cudy`.

## How Entities Are Grouped

- Main router entities live on the main Cudy Router device.
- Mesh node entities live on separate mesh node devices.
- Connected-client entities live on separate client devices when client device creation is enabled or manually selected.
- `device_tracker` entities are presence-style entities attached to the client device. From version 1.3.40 they have no name of their own and use the client device's name, so on Home Assistant 2026.11+ a new tracker looks like `device_tracker.laptop`.

## Why Names Differ

Names may differ because:

- The router model exposes different pages or labels.
- Firmware uses different wording.
- Home Assistant has already created an entity and kept a customized name.
- Multiple routers, mesh nodes, or clients require unique names.

## Use Entity IDs In Automations

Always replace example entity IDs with your own.

```yaml
alias: Notify when Cudy WAN changes
trigger:
  - platform: state
    entity_id: sensor.cudy_router_wan_protocol
action:
  - service: persistent_notification.create
    data:
      title: Cudy Router
      message: "WAN value changed to {{ states('sensor.cudy_router_wan_protocol') }}"
mode: single
```

If your entity ID is different, update both the `entity_id` and the template value.

## Related Pages

- [[Entities and Device Model]]
- [[Common Automations]]
- [[Dashboard Examples]]
