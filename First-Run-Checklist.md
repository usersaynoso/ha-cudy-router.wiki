# First Run Checklist

Last reviewed for version 1.3.20.

Use this checklist after installing or updating the integration.

## 1. Confirm The Router Connection

1. Go to **Settings > Devices & Services**.
2. Open the **Cudy Router** integration.
3. Confirm the integration loads without a repair or authentication prompt.
4. If setup fails, verify the router IP address, username, password, and that Home Assistant can reach the router on the local network.

## 2. Check The Main Router Device

Open the main Cudy Router device and confirm at least the basics appear for your model:

- System uptime or firmware.
- WAN, modem, LAN, or Wi-Fi sensors that match your router type.
- Reboot button.
- Any supported writable settings.

Some routers do not expose every page. Missing unsupported values are expected.

## 3. Choose Connected-Device Behavior

Open **Configure Cudy Router** and start conservatively:

- Leave **Automatically add connected devices** off unless you want every current client as a Home Assistant device.
- Use **Manually add connected devices** for the clients you actually care about.
- Leave **Automatically add device trackers for connected devices** off unless you want presence trackers for every current client.
- Use **Tracked devices** for phones or other presence devices that should remain tracked when offline.

See [[Connected Devices Explained]] for the longer guide.

## 4. Check SMS If Your Router Supports It

If your router has SMS support:

1. Confirm the `SMS inbox`, `SMS outbox`, and `SMS unread` entities appear.
2. Open `/cudy-router-sms` or the sidebar **Cudy SMS** entry.
3. Use **Configure Cudy Router** to show or hide the sidebar link.

## 5. Keep The Default Polling First

The default update interval is 60 seconds. Keep it there until the integration is stable for your router.

Lower values update faster but create more router traffic. Higher values reduce polling.

## 6. If Something Looks Wrong

1. Download Home Assistant diagnostics from **Settings > Devices & services > Cudy Router**.
2. Run `cudy_router.generate_debug_report` from Developer Tools.
3. Open the [bug report form](https://github.com/usersaynoso/ha-cudy-router/issues/new?template=bug_report.yml) and attach diagnostics.

Review diagnostics and debug reports before posting them publicly.

## Related Pages

- [[Installation and Setup]]
- [[Connected Devices Explained]]
- [[Troubleshooting by Symptom]]
