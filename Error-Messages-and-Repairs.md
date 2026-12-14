# Error Messages and Repairs

Last reviewed for version 1.3.47.

Use this page when Home Assistant shows a repair, setup error, authentication prompt, or unavailable entities.

## Cannot Connect

Check:

- Router IP address.
- Home Assistant network access to the router.
- Whether the router web UI is reachable from the same network.
- Whether the router is rebooting or busy.

Try entering the router as an IP address without `http://` or `https://`; the integration probes the working scheme.

From version 1.3.45, setup shows **Failed to connect** (rather than **Invalid authentication**) when the router does not answer at all, and the Home Assistant log carries a warning saying so. If Home Assistant has moved to new hardware or a different network, check the new machine can open the router's web page.

## Invalid Authentication

Check that the username and password work in the router web UI.

From version 1.3.45, the Home Assistant log carries a warning that says which of these happened: the router refused the login, or it answered without showing a Cudy login page (usually a wrong address). Include that line when reporting a problem.

If the router password changed, complete the Home Assistant reauthentication prompt for the Cudy Router integration.

## The Router's HTTPS Certificate Does Not Match

Shown when an **HTTPS certificate fingerprint** is set (version 1.3.47 and later) and the router presents a different certificate. Nothing was sent to the router.

- **On the setup or Configure screen:** the message shows the fingerprint the router presented. Compare it with the SHA-256 fingerprint your browser shows for the router. If they match, enter that value; if they do not, something other than your router may be answering at that address.
- **In the log, after it was working:** usually a firmware update replaced the router's certificate. Entities go unavailable and the log line names the saved and presented fingerprints. Check the new fingerprint, then enter it under **Configure**. After a restart, the integration card shows the same message and keeps retrying until the fingerprint is fixed.

To stop checking, clear the fingerprint field under **Configure**.

## The Router Did Not Answer Over HTTPS

Shown when **Strict HTTPS** is on and the router does not answer over HTTPS. Turn on HTTPS in the router's web interface, or turn off **Strict HTTPS**. The log also warns when strict mode refuses a plain HTTP request or a redirect to HTTP.

## Not A SHA-256 Fingerprint

The fingerprint field needs 64 hexadecimal characters (0-9 and A-F), with or without colons. A SHA-1 fingerprint (40 characters) is not accepted; copy the SHA-256 one instead.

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
