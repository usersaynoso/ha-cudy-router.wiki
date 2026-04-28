# FAQ

Last reviewed for version 1.3.20.

## Why Are Some Entities Missing?

Entity availability depends on the router model, firmware, enabled router features, and the pages exposed by the router web UI.

The integration hides unsupported entities instead of creating dead entities. If you think a value should exist, run `cudy_router.generate_debug_report` and check [[Troubleshooting by Symptom]].

## Why Do Offline Devices Still Show?

Selected manual client devices and selected `device_tracker` entities are persistent Home Assistant selections.

They are not deleted only because the client is currently offline. Live client sensors and switches may become unavailable until the client reconnects, while selected trackers report `not_home`.

## Why Do I Need To Restart After Installing Or Updating?

Home Assistant loads custom integration code at startup. After installing or updating through HACS or manually replacing files, restart Home Assistant so it loads the new integration code.

Changing integration options usually does not require reinstalling the integration.

## Does This Use Cudy Cloud?

No. The integration polls the router directly over your local network.

It reads the same LuCI-based web pages that you can access in the router web UI.

## Why Is SSL Verification Disabled?

Cudy routers commonly use self-signed HTTPS certificates. Certificate verification is disabled so local router HTTPS pages can be used without false failures.

Only configure a router endpoint you trust on your local network.

## Can I Use Multiple Routers?

Yes. Add each router as a separate Cudy Router integration entry.

For service calls, use the optional `entry_id` field to target a specific router.

## Why Is The SMS Panel Missing?

The SMS panel is only useful on SMS-capable routers. Confirm your router exposes SMS pages and that SMS entities such as `SMS inbox`, `SMS outbox`, or `SMS unread` exist.

If supported, use **Configure Cudy Router** to show or hide the sidebar entry. The panel can also be opened directly at `/cudy-router-sms`.

## Should I Enable Automatic Device Trackers?

Most users should leave automatic tracker creation off and select specific phones or presence devices under **Tracked devices**.

Automatic tracker creation is useful only if you intentionally want a `device_tracker` entity for every currently connected client with a MAC address.

## Related Pages

- [[Troubleshooting by Symptom]]
- [[Known Limitations and Firmware Quirks]]
- [[Privacy and Security]]
