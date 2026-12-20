# Services and Example Calls

Last reviewed for version 1.3.49.

## Contents

- [`cudy_router.reboot_router`](#cudy_routerreboot_router)
- [`cudy_router.restart_5g_connection`](#cudy_routerrestart_5g_connection)
- [`cudy_router.switch_5g_band`](#cudy_routerswitch_5g_band)
- [`cudy_router.set_cellular_bands`](#cudy_routerset_cellular_bands)
- [`cudy_router.send_sms`](#cudy_routersend_sms)
- [`cudy_router.get_sms`](#cudy_routerget_sms)
- [`cudy_router.delete_sms`](#cudy_routerdelete_sms)
- [SMS received event](#sms-received-event)
- [`cudy_router.send_at_command`](#cudy_routersend_at_command)
- [`cudy_router.generate_debug_report`](#cudy_routergenerate_debug_report)
- [Example Service Calls](#example-service-calls)
- [Multiple Routers](#multiple-routers)

## `cudy_router.reboot_router`

Reboots the router using the same action as its Cudy web portal. Home Assistant reports that the reboot has started once the router accepts the action; it may then be briefly unavailable while it restarts.

Optional fields: `entry_id`.

## `cudy_router.restart_5g_connection`

Restarts the router's cellular connection by triggering a modem reset.

Optional fields: `entry_id`.

## `cudy_router.switch_5g_band`

Changes the modem's network mode (Auto, LTE only, 5G NSA and so on). Despite its name it does not pick individual frequency bands: for that, use `cudy_router.set_cellular_bands` or the band switches added in 1.3.49.

Fields: `band` (required), `entry_id` (optional).

The `band` field accepts shorthand values that are mapped to the firmware's network-mode selector: `auto`, `5g-only`, `lte-only`, `5g-nsa`. Any other value is passed through directly.

## `cudy_router.set_cellular_bands`

Added in 1.3.49. Chooses which LTE and 5G frequency bands the modem may use, through the router's own **Save & Apply**, so the choice survives a modem restart. Every other cellular setting (APN, SIM slot, network mode) is left exactly as it was.

Optional fields (give at least one):

- `enable`: bands to allow, prefixed `B` for LTE or `N` for 5G, for example `[B8, N78]`. Other bands stay as they are.
- `disable`: bands to block, with the same prefixes, for example `[B20]`.
- `lte_bands`: replace the allowed LTE bands with exactly this list, for example `[1, 3, 7, 20]`.
- `nr5g_bands`: replace the allowed 5G bands with exactly this list, for example `[78]`.
- `entry_id`: target a specific router.

All the changes in one call are saved together, so the mobile connection restarts once (for about 15 to 25 seconds) rather than once per band. The action fails, and changes nothing, if it names a band the router does not offer or would leave a list with no bands. If the bands are already set as asked, nothing is saved and the connection is not restarted.

The 5G list controls both 5G SA and 5G NSA bands, as the router's own page does. The bands the modem is actually using right now are shown by the existing **Band** sensor.

## `cudy_router.send_sms`

Sends an SMS through the router's modem.

Fields: `phone_number` (required), `message` (required), `entry_id` (optional).

Since 1.3.43 this also works on firmware that saves a message before sending it in a second step, such as the LT450 on 1.15.x.

## `cudy_router.get_sms`

Returns SMS messages with their full text as a response, for use in automations and scripts.

Fields: `folder` (optional: `inbox`, `outbox` or `all`, default `inbox`), `unread_only` (optional, default `false`), `entry_id` (optional).

Each returned message includes `cfg` (the message ID), `phone`, `text`, `timestamp`, `received_at`, `folder` and `read`.

## `cudy_router.delete_sms`

Deletes one or more SMS messages by their `cfg` ID, as returned by `get_sms` or the SMS received event.

Fields: `cfg` (required, one ID or a list), `entry_id` (optional).

## SMS Received Event

SMS-capable routers fire a `cudy_router_sms_received` event once for every new inbox message, with `entry_id`, `cfg`, `phone`, `text`, `timestamp` and `received_at`. Messages already in the inbox when Home Assistant starts are not reported. New messages are noticed on the next poll after the router's message counts change.

## `cudy_router.send_at_command`

Sends a raw AT command to the modem and logs the result.

Fields: `command` (required), `entry_id` (optional).

Raw AT commands are advanced operations and should be used carefully.

## `cudy_router.generate_debug_report`

Creates a redacted Cudy Router debug report for troubleshooting entity, WAN, VPN, SMS, mesh, or settings issues.

Fields: `entry_id` (optional), `include_html` (optional, default `true`), `max_html_chars` (optional, default `3000`).

The action returns a Markdown report and also writes the report to the Home Assistant log between `CUDY_ROUTER_DEBUG_REPORT_START` and `CUDY_ROUTER_DEBUG_REPORT_END`.

## Example Service Calls

```yaml
service: cudy_router.reboot_router
data: {}
```

```yaml
service: cudy_router.send_sms
data:
  phone_number: "+441234567890"
  message: "Hello from Home Assistant"
```

```yaml
service: cudy_router.get_sms
data:
  folder: inbox
  unread_only: true
response_variable: sms
```

```yaml
trigger:
  - platform: event
    event_type: cudy_router_sms_received
action:
  - service: notify.notify
    data:
      message: "SMS from {{ trigger.event.data.phone }}: {{ trigger.event.data.text }}"
  - service: cudy_router.delete_sms
    data:
      cfg: "{{ trigger.event.data.cfg }}"
```

```yaml
service: cudy_router.send_at_command
data:
  command: "AT+CSQ"
```

```yaml
service: cudy_router.switch_5g_band
data:
  band: "auto"
```

```yaml
service: cudy_router.set_cellular_bands
data:
  enable: [B8, N78]
  disable: [B20]
```

```yaml
service: cudy_router.set_cellular_bands
data:
  lte_bands: [1, 3, 7]
  nr5g_bands: [78]
```

```yaml
service: cudy_router.generate_debug_report
data:
  include_html: true
  max_html_chars: 3000
```

## Multiple Routers

Use the optional `entry_id` field to target a specific router when you have multiple Cudy Router entries.

```yaml
service: cudy_router.reboot_router
data:
  entry_id: "abcd1234"
```

## Related Pages

- [[Common Automations]]
- [[SMS Panel]]
- [[Troubleshooting and Diagnostics]]
