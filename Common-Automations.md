# Common Automations

Last reviewed for version 1.3.49.

## Contents

- [Send An SMS From An Automation](#send-an-sms-from-an-automation)
- [Notify When WAN Status Changes](#notify-when-wan-status-changes)
- [Restart The 5G Connection After An Outage](#restart-the-5g-connection-after-an-outage)
- [Reboot The Router On A Schedule](#reboot-the-router-on-a-schedule)
- [Change Cellular Bands On A Schedule](#change-cellular-bands-on-a-schedule)
- [Skip Away Mode While Guests Are Home](#skip-away-mode-while-guests-are-home)
- [Alert When VPN Client Count Changes](#alert-when-vpn-client-count-changes)
- [Use A Specific Router In Multi-Router Setups](#use-a-specific-router-in-multi-router-setups)
- [Generate A Debug Report](#generate-a-debug-report)

These examples are starting points. Replace entity IDs, phone numbers, messages, and `entry_id` values with the ones from your Home Assistant instance.

## Send An SMS From An Automation

```yaml
alias: Send Cudy SMS when door opens
trigger:
  - platform: state
    entity_id: binary_sensor.front_door
    to: "on"
action:
  - service: cudy_router.send_sms
    data:
      phone_number: "+441234567890"
      message: "Front door opened"
mode: single
```

## Notify When WAN Status Changes

```yaml
alias: Notify when Cudy WAN changes
trigger:
  - platform: state
    entity_id: sensor.cudy_router_wan_protocol
action:
  - service: persistent_notification.create
    data:
      title: Cudy WAN changed
      message: "WAN value is now {{ states('sensor.cudy_router_wan_protocol') }}"
mode: single
```

## Restart The 5G Connection After An Outage

```yaml
alias: Restart Cudy 5G after WAN outage
trigger:
  - platform: state
    entity_id: sensor.cudy_router_wan_protocol
    to: "unavailable"
    for: "00:05:00"
action:
  - service: cudy_router.restart_5g_connection
    data: {}
mode: single
```

## Change Cellular Bands On A Schedule

From version 1.3.49. This example blocks 5G band N78 overnight and allows it again in the morning. Both changes go through the router's own Save & Apply, and each one restarts the mobile connection for about 15 to 25 seconds, so pick quiet times.

```yaml
alias: Cudy bands by time of day
trigger:
  - platform: time
    at: "23:00:00"
    id: night
  - platform: time
    at: "07:00:00"
    id: morning
action:
  - choose:
      - conditions:
          - condition: trigger
            id: night
        sequence:
          - service: cudy_router.set_cellular_bands
            data:
              disable: [N78]
      - conditions:
          - condition: trigger
            id: morning
        sequence:
          - service: cudy_router.set_cellular_bands
            data:
              enable: [N78]
mode: single
```

## Reboot The Router On A Schedule

```yaml
alias: Weekly Cudy router reboot
trigger:
  - platform: time
    at: "04:00:00"
condition:
  - condition: time
    weekday:
      - sun
action:
  - service: cudy_router.reboot_router
    data: {}
mode: single
```

## Alert When VPN Client Count Changes

```yaml
alias: Notify when Cudy VPN clients change
trigger:
  - platform: state
    entity_id: sensor.cudy_router_vpn_clients
action:
  - service: persistent_notification.create
    data:
      title: Cudy VPN clients changed
      message: "VPN clients: {{ states('sensor.cudy_router_vpn_clients') }}"
mode: single
```

## Use A Specific Router In Multi-Router Setups

Add `entry_id` when you have more than one Cudy Router integration entry.

```yaml
alias: Reboot secondary Cudy router
trigger:
  - platform: time
    at: "04:30:00"
action:
  - service: cudy_router.reboot_router
    data:
      entry_id: "abcd1234"
mode: single
```

## Skip Away Mode While Guests Are Home

Needs **Track guest Wi-Fi clients** turned on. The `for` delay stops a guest's phone briefly dropping off Wi-Fi from switching away mode on.

```yaml
alias: Away mode when nobody is home
trigger:
  - platform: state
    entity_id: zone.home
    to: "0"
condition:
  - condition: state
    entity_id: binary_sensor.main_router_guests_present
    state: "off"
    for:
      minutes: 5
action:
  - service: script.turn_on
    target:
      entity_id: script.away_mode
mode: single
```

## Generate A Debug Report

```yaml
service: cudy_router.generate_debug_report
data:
  include_html: true
  max_html_chars: 3000
```

## Related Pages

- [[Services and Example Calls]]
- [[Dashboard Examples]]
- [[Entity Naming and Finding Entities]]
