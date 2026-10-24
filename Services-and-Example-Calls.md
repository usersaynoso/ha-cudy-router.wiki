# Services and Example Calls

Last reviewed for version 1.3.37.

## Contents

- [`cudy_router.reboot_router`](#cudy_routerreboot_router)
- [`cudy_router.restart_5g_connection`](#cudy_routerrestart_5g_connection)
- [`cudy_router.switch_5g_band`](#cudy_routerswitch_5g_band)
- [`cudy_router.send_sms`](#cudy_routersend_sms)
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

Changes the modem band/network-mode preference.

Fields: `band` (required), `entry_id` (optional).

The `band` field accepts shorthand values that are mapped to the firmware's network-mode selector: `auto`, `5g-only`, `lte-only`, `5g-nsa`. Any other value is passed through directly.

## `cudy_router.send_sms`

Sends an SMS through the router's modem.

Fields: `phone_number` (required), `message` (required), `entry_id` (optional).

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
