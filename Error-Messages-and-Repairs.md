# Error Messages and Repairs

Last reviewed for version 1.3.20.

Use this page when Home Assistant shows a repair, setup error, authentication prompt, or unavailable entities.

## Cannot Connect

Check:

- Router IP address.
- Home Assistant network access to the router.
- Whether the router web UI is reachable from the same network.
- Whether the router is rebooting or busy.

Try entering the router as an IP address without `http://` or `https://`; the integration probes the working scheme.

## Invalid Authentication

Check that the username and password work in the router web UI.

If the router password changed, complete the Home Assistant reauthentication prompt for the Cudy Router integration.

## Already Configured

Home Assistant has already added this router. Open the existing Cudy Router integration entry instead of adding it again.

For multiple routers, each entry must point at a different router host.

## Entities Are Unavailable

Unavailable entities can happen when:

- The router is rebooting or busy.
- A selected client is offline.
- The firmware temporarily returns a different page layout.
- The router model does not expose the relevant page.

If the state does not recover, run `cudy_router.generate_debug_report`.

## HACS Shows An Old Version

Open HACS, find **Cudy Router**, and use **Update information** from the repository menu.

If GitHub shows a newer release but HACS does not, wait for HACS metadata to refresh and restart Home Assistant after downloading the update.

## Related Pages

- [[Troubleshooting by Symptom]]
- [[Troubleshooting and Diagnostics]]
- [[Release Notes and Upgrade Guide]]
