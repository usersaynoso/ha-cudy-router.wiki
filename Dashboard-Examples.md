# Dashboard Examples

Last reviewed for version 1.3.47.

## Contents

- [WAN And Cellular Status](#wan-and-cellular-status)
- [SMS Counts](#sms-counts)
- [Connected Client Monitoring](#connected-client-monitoring)
- [Mesh Status](#mesh-status)
- [Devices Per Mesh Unit](#devices-per-mesh-unit)
- [Quick Action Buttons](#quick-action-buttons)
- [Service Button Example](#service-button-example)

These examples use placeholder entity IDs. Replace every entity ID with the actual IDs from your Home Assistant instance.

See [[Entity Naming and Finding Entities]] if you need help finding entity IDs.

## WAN And Cellular Status

```yaml
type: entities
title: Cudy Router Status
entities:
  - entity: sensor.cudy_router_wan_protocol
    name: WAN protocol
  - entity: sensor.cudy_router_wan_ip
    name: WAN IP
  - entity: sensor.cudy_router_signal_strength
    name: Signal strength
  - entity: sensor.cudy_router_firmware_version
    name: Firmware
```

## SMS Counts

```yaml
type: entities
title: Cudy SMS
entities:
  - entity: sensor.cudy_router_sms_inbox
    name: Inbox
  - entity: sensor.cudy_router_sms_outbox
    name: Outbox
  - entity: sensor.cudy_router_sms_unread
    name: Unread
```

## Connected Client Monitoring

```yaml
type: entities
title: Cudy Clients
entities:
  - entity: sensor.cudy_router_total_clients
    name: Total clients
  - entity: sensor.cudy_router_top_downloader_hostname
    name: Top downloader
  - entity: sensor.cudy_router_top_uploader_hostname
    name: Top uploader
  - entity: sensor.cudy_router_mesh_devices
    name: Mesh devices connected
```

## Mesh Status

```yaml
type: entities
title: Cudy Mesh
entities:
  - entity: sensor.cudy_mesh_node_status
    name: Node status
  - entity: sensor.cudy_mesh_node_ip_address
    name: Node IP
  - entity: sensor.cudy_mesh_node_backhaul
    name: Backhaul
  - entity: switch.cudy_mesh_node_led
    name: Node LED
```

## Devices Per Mesh Unit

From version 1.3.47, device trackers carry a `mesh_node` attribute naming the mesh unit each client is connected to. This Markdown card groups your tracked devices by unit:

```yaml
type: markdown
title: Devices by mesh unit
content: |
  {%- set trackers = states.device_tracker
     | selectattr('attributes.mesh_node', 'defined') | list %}
  {%- for node in trackers | map(attribute='attributes.mesh_node') | unique | sort %}

  **{{ node }}**
  {% for tracker in trackers | selectattr('attributes.mesh_node', 'eq', node) %}
  - {{ tracker.name }}{{ ' (away)' if tracker.state != 'home' }}
  {%- endfor %}
  {%- endfor %}
```

To list everything a single unit reports, including clients without a tracker, read the `clients` attribute of that unit's **Connected devices** sensor:

```yaml
type: markdown
title: Living Room unit
content: |
  {%- for client in state_attr('sensor.mesh_living_room_connected_devices', 'clients') or [] %}
  - {{ client.hostname or client.mac }} {{ client.ip or '' }}
  {%- endfor %}
```

## Quick Action Buttons

```yaml
type: grid
title: Cudy Actions
columns: 2
square: false
cards:
  - type: button
    name: Reboot router
    entity: button.cudy_router_reboot
    tap_action:
      action: call-service
      service: button.press
      target:
        entity_id: button.cudy_router_reboot
  - type: button
    name: Mesh reboot
    entity: button.cudy_mesh_node_reboot
    tap_action:
      action: call-service
      service: button.press
      target:
        entity_id: button.cudy_mesh_node_reboot
```

## Service Button Example

Use a script when you want a dashboard button to call a service such as restarting the 5G connection.

```yaml
alias: Restart Cudy 5G
sequence:
  - service: cudy_router.restart_5g_connection
    data: {}
mode: single
```

Then add the script to a dashboard button:

```yaml
type: button
name: Restart Cudy 5G
entity: script.restart_cudy_5g
tap_action:
  action: call-service
  service: script.turn_on
  target:
    entity_id: script.restart_cudy_5g
```

## Related Pages

- [[Entity Naming and Finding Entities]]
- [[Common Automations]]
- [[Services and Example Calls]]
