# SMS Panel

Last reviewed for version 1.3.20.

SMS-capable routers expose an admin-only sidebar panel at `/cudy-router-sms`.

The **Cudy SMS** panel provides:

- A router selector for multi-router setups.
- Inbox and outbox browsing with full message bodies.
- Reply prefill from a selected message.
- An SMS compose form for sending messages through the router modem.

On SMS-capable routers, **Configure Cudy Router** also includes a **Show Cudy SMS in sidebar** option. Turning it off hides the sidebar link while keeping the panel available by direct URL.

The device page still keeps `SMS inbox`, `SMS outbox`, and `SMS unread` as standard count entities. Clicking those entities uses the normal Home Assistant more-info dialog and does not open the SMS browser.

## Related Service

Use `cudy_router.send_sms` to send an SMS through the router modem from Home Assistant automations or Developer Tools.

## Related Pages

- [[Services and Example Calls]]
- [[Common Automations]]
- [[Privacy and Security]]
