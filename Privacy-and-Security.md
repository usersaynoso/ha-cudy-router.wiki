# Privacy and Security

Last reviewed for version 1.3.20.

## Local Polling

The integration talks directly to your Cudy router over your local network. It reads the same LuCI-based status and configuration pages you can see in the router web UI.

The integration does not need a Cudy cloud account.

## Router Credentials

Router credentials are stored by Home Assistant as part of the integration config entry.

If the router password changes, Home Assistant will ask you to reauthenticate the integration.

## HTTPS Certificates

SSL certificate verification is disabled because Cudy routers commonly use self-signed certificates.

This avoids false connection failures on local router HTTPS pages, but it means the integration trusts the local router endpoint you configure.

## SMS

SMS features can expose phone numbers and message text from the router modem.

Only enable and use the SMS panel or SMS service where that is appropriate for your household, installation, or organization.

## AT Commands

`cudy_router.send_at_command` sends raw AT commands to the modem through the router web UI.

Use it only when you know what the command does. Some commands can reveal sensitive modem details or change modem behavior.

## Diagnostics And Debug Reports

Home Assistant diagnostics and `cudy_router.generate_debug_report` are intended to be redacted, but you should still review files and reports before posting them publicly.

Look for:

- Phone numbers.
- Public IP addresses.
- Device names.
- MAC addresses.
- Message contents.
- Any router-specific values you do not want to share.

When opening an issue, attach the standard Home Assistant diagnostics file and include only the debug report content needed for the problem.

## Related Pages

- [[FAQ]]
- [[Troubleshooting and Diagnostics]]
- [[Router Compatibility Reports]]
