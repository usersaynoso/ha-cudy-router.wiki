# Release Notes and Upgrade Guide

Last reviewed for version 1.3.51.

Use this page with the [GitHub releases page](https://github.com/usersaynoso/ha-cudy-router/releases). GitHub releases are the source of truth for the exact published version history.

## Current Version

Current documented version: **1.3.51**.

## Version 1.3.51

The **VPN enabled** switch now really starts and stops the VPN server on routers such as the WR3000. Previously the router politely wrote the request down and then did nothing about it, a management style we have all encountered.

Users may notice:

- **VPN enabled works on the WR3000.** Some firmware saves a settings change first and only applies it when a second page is opened. Your browser does that by itself; the integration did not, so the VPN server never started or stopped. It now opens that second page too. Reported and diagnosed by auto-ie in issue #57, who also tested the same approach on a WR3000 V1.0 (firmware 2.5.41).
- **Other settings may benefit too.** The VPN, cellular, Wi-Fi, auto-update and WISP settings all save in the same way, so any that changed on screen but had no effect on the router should now be applied. Only the VPN switch has been tried on a real router so far.
- **Failures are no longer hidden.** If the router saves a change but the page that applies it cannot be loaded, Home Assistant logs an error instead of treating it as a success.
- No configuration, entity or service names change. Update through the Home Assistant Marketplace (HACS before 2026.11), then **restart** Home Assistant.

## Version 1.3.50

A small fix for the cellular **Band** sensor: when the modem combined five carriers, the sensor quietly left the last one out. It now lists them all, which is only fair to the band doing a fifth of the work.

Users may notice:

- **Band shows every carrier.** On a connection using carrier aggregation, the sensor's value now lists the primary band and every secondary carrier, for example `B3+B3+B7+B78+B78` rather than `B3+B3+B7+B78`. Found while testing 1.3.49 on a Cudy P5.
- The `pcc` and `scc1` to `scc4` attributes are unchanged. If a router ever reports more than four secondary carriers, they appear as `scc5` and so on.
- If you have automations or templates that compare the Band value with a fixed string, check they still match now that the fifth carrier is included.
- No configuration, entity or service names change. Update through the Home Assistant Marketplace (HACS before 2026.11), then **restart** Home Assistant.

## Version 1.3.49

You can now choose which LTE and 5G frequency bands your Cudy router's modem is allowed to use, straight from Home Assistant, and change them in automations. Ideal for anyone who has spent an evening logging in to the router to untick B20 and then forgotten why.

Users may notice:

- **A switch for every band.** On 4G/5G routers whose cellular settings page has a band picker, the router device gets one switch per band it offers, such as **LTE band B8** and **5G band N78**. They are added disabled, because a router can offer around 30; turn on the ones you want from the router device's entity list. Requested by JeepNL in issue #56. See [[Entities and Device Model]].
- **Change several bands in one go** with the new `cudy_router.set_cellular_bands` action: `enable: [B8, N78]`, `disable: [B20]`, or exact `lte_bands` / `nr5g_bands` lists. See [[Services and Example Calls]] and [[Common Automations]].
- **The mobile connection restarts after each change**, for about 15 to 25 seconds, exactly as when you press Save & Apply on the router's own page. Use the action to change many bands with a single restart. Nothing is saved if the bands are already as asked.
- **Your other cellular settings are untouched**, the last band in each list cannot be switched off, and bands the router does not offer are refused.
- **5G bands cover both 5G SA and NSA.** The switches show the *allowed* bands; the existing **Band** sensor still shows the ones in use.
- Tested on a real Cudy P5. Other cellular models get the switches only if their settings page has the same band checkboxes; please report how it goes (see [[Router Compatibility Reports]]).
- **Feature request form.** The project's GitHub page now has a feature request form alongside the bug report form.
- No existing configuration, entity or service names change. Update through the Home Assistant Marketplace (HACS before 2026.11), then **restart** Home Assistant.

## Version 1.3.48

Home Assistant can now tell you when your Cudy router has new firmware waiting, so you no longer have to log in to the router to find out. A new **Firmware** update entity sits on the router's device and turns on when the router's own update check finds something newer: one less reason to visit a web page last redesigned when Wi-Fi 5 was exciting.

Users may notice:

- **New Firmware update entity.** It shows the installed firmware version and appears in **Settings > Updates** when newer firmware is available. Requested by vothar in issue #55.
- **How it checks.** About twice a day the integration presses the router's own **Check for update** button for you. That only asks Cudy's server whether there is anything new; nothing is downloaded or installed.
- **Installing stays on the router.** The entity is read-only and links to the router's Firmware page. A firmware install that goes wrong cannot be undone from Home Assistant, so it is left to the router's own page.
- **Help wanted.** The "up to date" message was confirmed on a real Cudy P5, but nobody had an update waiting while this was built, so the "update available" message is untested. If the entity misbehaves when an update arrives, run the `cudy_router.generate_debug_report` action before installing the update and attach the report to issue #55. Debug reports now include the result of the router's update check.
- Routers that offer automatic updates may install new firmware overnight before Home Assistant sees it. To be told first, turn **Auto update** off (on the router or with the integration's **Auto update** switch).
- No existing configuration, entity or service names change. Update through the Home Assistant Marketplace (HACS before 2026.11), then **restart** Home Assistant.

## Version 1.3.47

Two optional security settings for the router connection, and mesh owners can now see which unit each device is connected to. You can tell Home Assistant to only ever talk to your router over HTTPS, and to check the router's certificate before it sends your password: the networking equivalent of checking the courier's ID before handing over the parcel.

Users may notice:

- **Strict HTTPS (optional, off by default).** When turned on, Home Assistant only talks to the router over HTTPS. It never falls back to plain HTTP, and it refuses to follow the router if the router tries to send it to a plain HTTP page. Turn on HTTPS in the router's own web page first. Requested by scareaga69 in issue #53.
- **Certificate fingerprint check (optional, off by default).** Cudy routers use their own self-signed certificates, which Home Assistant previously accepted without question. You can now enter the router's SHA-256 certificate fingerprint. Home Assistant checks it before sending anything and refuses to connect if it does not match. When it does not match, the error shows the fingerprint the router actually presented, so you can compare it with the one your browser shows. If a firmware update changes the certificate, the integration stops connecting and says why in the log; enter the new fingerprint under **Configure** and it carries on by itself.
- Both settings are on the setup screen and under **Settings > Devices & Services > Cudy Router > Configure**. The integration tests the connection with the new settings before saving them, so a typing mistake shows straight away rather than taking the integration offline. See [[Options and Device Trackers]] for how to find the fingerprint.
- **Which mesh unit is each device on?** On a Cudy mesh, device trackers now carry a `mesh_node` attribute with the name of the unit the device is connected to, plus `mesh_node_mac` for a satellite. Each mesh unit's **Connected devices** sensor lists its devices in a `clients` attribute, which makes per-room dashboards possible (see [[Dashboard Examples]]). If a mesh unit's device list cannot be read, devices are left without a unit rather than shown on the wrong one. Requested by vail34 in issue #54.
- **Mesh owners, please report back.** The mesh unit feature was built without a sample of the M3000's device-list page. If `mesh_node` does not appear on your trackers, run the `cudy_router.generate_debug_report` action and attach the report to issue #54. Debug reports now include each mesh unit's status and device-list pages, with MAC addresses, IP addresses and names redacted.
- No existing configuration, entity or service names change, and both security settings start switched off, so nothing changes until you turn them on. Update through the Home Assistant Marketplace (HACS before 2026.11), then **restart** Home Assistant.

## Version 1.3.46

Two fixes: Cudy RE1800 repeaters now set up properly and count each connected device once, and people running more than one Cudy router should stop finding their phones unlinked from their Person after a restart. Presence-based heating can go back to heating the house rather than an empty one.

Users may notice:

- **RE1800 repeaters set up normally again.** The RE1800's connected-devices page was being read twice, which invented a phantom device with no speeds and made setup retry. Each device is now counted once and shows its Wi-Fi band (for example "5G WiFi"). Contributed by Pench0, who confirmed the fix on a real RE1800.
- **Top uploader/downloader sensors cope with missing speeds.** A device whose speed the router doesn't report no longer breaks them. A device genuinely sitting at 0 Mbps still counts.
- **Person links survive restarts with more than one Cudy router.** With two or more Cudy routers set up (for example an R700 and an M1500 mesh point), one router's startup tidy-up could remove the other router's device trackers, and Home Assistant Person entities lost their links to them. Each router now only tidies up its own trackers, sensors and switches. Reported and diagnosed by zaneimik.
- **One-off action:** if a Person lost its device trackers before you updated, re-add them once under **Settings > People**. They now stay put across restarts.
- No configuration, entity or service names change. Update through the Home Assistant Marketplace (HACS before 2026.11), then **restart** Home Assistant.

## Version 1.3.45

Two fixes that make the integration a better house guest. Home Assistant no longer freezes for a second or two every time the router is read, and a router that simply cannot be reached is no longer reported as a wrong password. Nobody likes being told their password is wrong when the real problem is that nobody answered the door.

Users may notice:

- **No more brief freezes on each refresh.** Reading the router's pages used to run on Home Assistant's main loop, which could stall the interface, automations and dashboards for up to two seconds per refresh on slower machines. That work now happens in the background. Contributed by MrTomRocker.
- **Refreshes no longer stack up when the router hangs.** If the router stops responding, a new refresh now waits for the previous one to finish instead of starting alongside it. You may see "Previous refresh of the router is still running" in the log while the router recovers.
- **"Failed to connect" instead of "Invalid authentication"** when setup cannot reach the router at all, for example after moving Home Assistant to new hardware or a different network.
- **A clear log line for every failed login.** The Home Assistant log now says whether the router could not be reached, answered without a Cudy login page, or refused the username and password.
- **No reauthentication prompt for an unreachable router.** If the router cannot be reached when Home Assistant starts, the integration now retries on its own instead of asking you to re-enter credentials.
- No configuration, entity or service names change. Update through the Home Assistant Marketplace (HACS before 2026.11), then **restart** Home Assistant.

## Version 1.3.44

The integration now speaks European Portuguese, and the Cudy LT700 joins the short list of routers tested on real hardware. Both come from community contributor JorgeS15, who has clearly had a busy week. Obrigado.

Users may notice:

- **European Portuguese translation.** If your Home Assistant language is Portuguese, the setup screens, options, actions (including the SMS ones) and mesh entity names now appear in Portuguese.
- **Cudy LT700 tested on real hardware.** The LT700 (V1.0, firmware 2.4.21) has been tested with a 4G SIM, covering the cellular and Wi-Fi sensors, mesh devices, and sending, reading and deleting SMS.
- No behaviour, configuration, entity or service names change. Update through the Home Assistant Marketplace (HACS before 2026.11), then **restart** Home Assistant to pick up the new language.

## Version 1.3.43

This release fixes text messages getting stuck on the Cudy LT450, adds new SMS tools for automations, and tidies up one French word. If you have an LT450 and messages sent from Home Assistant were sitting in the router's Outbox without ever arriving, they should now actually go. Turns out the router was very good at writing letters and very bad at posting them.

Users may notice:

- **SMS sending on the LT450 (and similar firmware) now delivers.** Some firmware, such as the LT450 on 1.15.x, saves a message first and sends it in a second step. Home Assistant now completes that second step the same way the router's own web page does. Routers that already sent messages fine behave exactly as before, and the second step is never repeated, so you won't get double texts.
- **New Get SMS action** (`cudy_router.get_sms`) returns messages with their full text for automations, from the inbox, outbox or both, optionally unread only.
- **New Delete SMS action** (`cudy_router.delete_sms`) deletes one or more messages by the message ID Get SMS returns.
- **New `cudy_router_sms_received` event** fires once for every new inbox message, with the sender, text and time. Messages already in the inbox when Home Assistant starts are not reported.
- **French:** the mesh LED switch now reads "DEL", the French term for an LED.
- No configuration, entity or existing service names change. Update through the Home Assistant Marketplace (HACS before 2026.11), then **restart** Home Assistant. LT450 owners: please send a test SMS and report on GitHub whether it arrives.

## Version 1.3.42

A maintenance release so the integration keeps working on Home Assistant 2026.11 and later. Home Assistant 2026.11 logs warnings when an integration uses some older ways of reading and linking devices, and those older ways stop working in 2027 (between 2027.8 and 2027.10). This release switches to the new ones, so nothing you use changes and your log stays quiet. Think of it as servicing the boiler before winter rather than after it gives up.

Users may notice:

- **No Cudy Router deprecation warnings** in the Home Assistant log on 2026.11. Before this release, a normal start-up could log up to five of them (mentioning `via_device`, `device_registry.devices` or `DeviceEntry.config_entries`).
- **Connected devices and mesh units stay grouped under the router** on the Devices page, exactly as before. The router device is now registered as the integration starts, and its child devices are linked to it by device ID.
- **Older Home Assistant versions keep working.** Before Home Assistant 2026.8 the integration automatically uses the older linking method.
- No configuration, entity or service names change. Update through the Home Assistant Marketplace (HACS before 2026.11) or replace the files manually, then **restart** Home Assistant.

## Version 1.3.41

You can now see how many devices are on your guest Wi-Fi, so "nobody's home" automations can hold off while visitors are around. Turn on **Track guest Wi-Fi clients** in the options to get a guest count and a **Guests present** sensor, and it works even when guests join through a mesh unit. **Total clients** also stops undercounting, so the sensor finally agrees with the router about how full the house is.

Users may notice:

- **Guest Wi-Fi tracking (optional, off by default):** a **Guest network clients** sensor counts devices on the guest network and lists each guest's name, IP and MAC address as attributes. A **Guests present** occupancy binary sensor is on while at least one guest is connected.
- **Mesh guests are counted:** guests joined through a mesh unit appear as "Mesh" on the router, so they are recognised by their guest network address (outside the main LAN range).
- **Departed guests clear sooner:** the router keeps guests in its device list for around ten minutes after they leave. A guest only counts while it is also in the router's ARP table, so the count usually drops within a few minutes.
- **Guest Wi-Fi switched off:** the count shows 0 and the `guest_network_enabled` attribute is `false`, so automations do not break on an unavailable sensor.
- **Total clients** now uses the router's own total, so devices on mesh units and the guest network are included.
- Client counts that are really 0 now show 0 instead of unknown.
- A **WiFi 6G clients** sensor appears on routers that report a 6 GHz band.
- Phones and watches often join the guest network together, so one visitor can count as two devices.
- Update through HACS (or replace the files manually), then **restart** Home Assistant. A restart is needed because this release adds the `binary_sensor` platform.

## Version 1.3.40

Device trackers stop showing their name twice on Home Assistant 2026.11 and later, the integration gains a French translation contributed by the community, and mesh LED switches now really change the lights on routers whose firmware was upgraded in place. Your router can now turn its lights off and say "bonsoir" while doing it.

Users may notice:

- **Device trackers (Home Assistant 2026.11+):** trackers take the client device's name instead of adding their own, so new trackers get IDs such as `device_tracker.laptop` rather than `device_tracker.laptop_laptop`. Home Assistant 2026.11 switches new trackers off by default; Cudy Router trackers stay on because they only exist for devices you chose to track. Existing trackers keep their current names and enabled state.
- **French:** setup, options, services and mesh entity names are available in French when Home Assistant's language is French.
- **Mesh LED control:** main-router and mesh-node LED switches use the router's per-device LED Control page, which works on firmware upgraded in place (tested on WR3000S 2.5.41 / 2.5.30). If that page is missing, the older LED method is used automatically.
- The main-router **LED** switch now appears on every mesh-capable router, even when the router does not report its LED state. In that case the switch shows the last setting you picked and starts as "on" after a Home Assistant restart.
- No configuration or service names change. Update through HACS (or replace the files manually), then restart Home Assistant to load the update.

## Version 1.3.39

The SMS panel now works on routers whose web interface is set to German (and, thanks to a fallback, other languages too) instead of showing "Unknown error". The README also gained screenshots of the setup dialog, options, device pages, SMS panel and diagnostics download. Your router can now read its own mail in any language, which is more than most of us manage.

Users may notice:

- SMS inbox and outbox counts are read correctly on German routers (`Posteingang` / `Postausgang`), and message headers using `Von` / `An` are understood.
- On other languages, the counts are picked up by their position on the SMS status page rather than by English labels.
- No configuration, entity IDs, or service names change. Update through HACS (or replace the files manually), then restart Home Assistant to load the update.

## Version 1.3.38

This follow-up makes the main router **Reboot** button finish the same sequence that the Cudy portal uses on firmware which returns the reboot page directly rather than redirecting it. The router was answering “yes” in its own dialect; the integration now understands both accents.

Users may notice:

- The reboot action now continues to the router's reboot and apply endpoints whether the initial request returns HTTP 200 or the usual HTTP 302 redirect.
- No configuration, entity IDs, or service names change. Update through HACS (or replace the files manually), then restart Home Assistant to load the update.

## Version 1.3.37

The main router **Reboot** button now uses the same restart sequence as the Cudy web portal, so it should genuinely restart compatible routers instead of submitting a harmless-looking form. At last, the button has been taught the difference between “reboot” and “politely waving at the router”.

Users may notice:

- The main-router **Reboot** button and `cudy_router.reboot_router` service send the router's empty multipart reboot action, then follow the portal's reboot and apply pages.
- A reboot is reported as started only after the router returns the expected redirect. The router can become unavailable immediately afterwards; that is normal while it restarts.
- No configuration, entity IDs, or service names change. Update through HACS (or replace the files manually), then restart Home Assistant to load the new integration code.

## Version 1.3.36

This is a big clean-up release. Newer Cudy firmware that changed how the login works (WR3000S, WR3600H, WR11000 and friends) can now sign in, the mesh node Reboot button actually reboots the node, 5G-NSA and 3G connections are reported correctly, and a handful of smaller bugs from your reports are fixed. Think of it as a spring clean, except the dust was mostly in the login screen.

Users may notice:


- **Newer firmware can log in again.** Routers on firmware such as 2.5.30 and 2.5.34 use a new challenge-based login. The integration now supports it and still falls back to the older methods, so existing setups carry on as before. If you could not add your router because the password was "wrong", try again.
- **Mesh node Reboot button now works.** It previously did nothing and still said it was fine. It now sends the same request the router's own web page does, and logs an error if the router does not confirm it.
- **Client sensors for devices that connect later.** With "Automatically add connected devices" on, a phone or TV box that joins after Home Assistant has started now gets its sensors without a restart. New per-client **Client upload** and **Client download** rate sensors (in Mbit/s) are included. Switches and device trackers keep their own behaviour.
- **Client entities survive a failed refresh.** If the router's device list comes back empty (for example after a network outage), existing client sensors and switches are kept instead of deleted. Entities for clients that joined while the router was unreachable come back as sensors without a reload; their switches still need a reload.
- **Correct network type.** A 5G-NSA connection (for example "EE 5G-NSA" on a P5) was shown as 4G, and a 3G connection was shown as 4G on the LT500D. The integration now reads the name in the router's own "Network Type" text. Signal bars are unchanged.
- **Per-device VPN, internet and DNS filter switches now take effect straight away.** Previously the setting changed in the router but the routing only changed after pressing Apply in the router's web page. The integration now presses Apply for you.
- **WISP scan and connect (new, for supported models).** New entities: a **WISP scan** button, a **WISP network** picker, a **WISP password** field and a **WISP connect** button. The password field is write-only: its value is never shown in the entity state or recorded history.
- **Home Assistant 2027.6 readiness.** The device tracker no longer uses a deprecated import, which removes the warning in the Home Assistant log.
- **Installation check fix.** The beautifulsoup4 requirement is now a minimum version so it follows the version Home Assistant ships.

Update through HACS (or replace the files manually) and restart Home Assistant. No settings change and nothing is renamed. The new per-client rate sensors and WISP entities appear automatically where supported; if you do not want the per-client rates in your history, exclude `sensor.*_client_upload` and `sensor.*_client_download` in the recorder.

## Version 1.3.35

This release fixes a startup failure that left every entity unavailable on Home Assistant 2026.5.0 with Python 3.14. When Home Assistant imports bs4 (BeautifulSoup) while another thread is doing the same thing, the module can be caught mid-build and raise an ImportError about a missing internal name such as `AttributeDict`. Previously this error escaped the loader and aborted integration setup entirely: silently, from the integration's point of view, but loudly in the logs. The fix adds a short back-off retry loop to the bs4 loader: if a partial-import error occurs, it clears the half-built modules and tries again up to five times. In testing, the second attempt always succeeds. Consider it a polite knock instead of walking away when the door is briefly stuck.

Users may notice:

- Entities that have been stuck unavailable since a container restart (around 23 June 2026 for affected installs) should come back online after updating and restarting Home Assistant.
- No configuration changes are required. No entities were removed or renamed.
- The fix is internal to the bs4 compatibility loader. The "blocking call to import_module inside the event loop" warning visible in HA logs is a separate cosmetic note and does not cause the failure; it will still appear until a later refactor defers the bs4 import.
- A regression test now covers this exact concurrent-import failure scenario.

Update through HACS or replace the custom component manually, then restart Home Assistant. Entities should return to their normal state within the first polling cycle.

## Version 1.3.34

This release improves refresh reliability and diagnostics for routers where one slow optional LuCI endpoint can make the whole integration look stuck. When VPN is disabled in the router settings, the integration now stops after reading the VPN configuration instead of probing every VPN status page anyway. It also logs slow router requests with redacted endpoint details, so future reports can point to the exact page that is holding things up. Fewer mystery pauses, more useful breadcrumbs.

Users may notice:

- Routers with VPN disabled should avoid unnecessary VPN status polling during each refresh.
- The VPN protocol sensor can still show the selected configured protocol, while the VPN client count reports `0` when VPN is disabled.
- If a router request takes more than 10 seconds, Home Assistant logs now include a warning naming the LuCI path that was slow.
- Slow-request log messages redact common client identifiers such as MAC address, client id, hostname, and SMS cfg values.
- This was investigated after a WR11000 report where entities appeared to stop updating until the integration was reloaded. The change reduces one plausible source of refresh stalls and makes any remaining stall easier to identify, but it does not claim every WR11000 freeze is fixed without follow-up logs.
- The release includes tests for disabled-VPN collection and redacted slow-request logging.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant. If entities still appear frozen, enable debug logging for `custom_components.cudy_router` and check for **Slow router request** warnings before reloading the integration.

## Version 1.3.33

This release improves the Cudy SMS panel for routers that support modem text messages. The compose box should now keep keyboard focus while Home Assistant sends normal UI updates, and selected inbox or outbox messages can be deleted from the router when the firmware exposes a message `cfg` id. The cursor can finally stop doing its disappearing act.

Users may notice:

- Typing in the SMS compose form should feel steadier because the panel no longer fully redraws on every Home Assistant state update.
- Inbox and outbox message details now include a **Delete** button when the router provides the message id needed for deletion.
- After a successful delete, the panel refreshes the mailbox and clears the selected message so the counts and list can catch up.
- Multi-line message bodies keep rendering with line breaks in the detail view.
- P4 real-hardware testing has been reported as working, so the compatibility documentation now lists P4 as tested.
- The release includes extra tests for SMS deletion, websocket wiring, and the router LuCI delete request.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant. After restart, open **Cudy SMS**, type in the compose form, and try deleting an old inbox or outbox message if your router shows one.

## Version 1.3.32

This release follows up on LT500D signal parsing and diagnostics downloads. When the router exposes both an RSSI value and an icon class such as `icon-4g2`, **Signal strength** now follows the router's 0-4 bar icon instead of recalculating from RSSI. It also makes standard Home Assistant diagnostics use cached integration data so the download returns quickly. The router still gets to keep its tiny icon secrets; Home Assistant just reads them correctly now.

Users may notice:

- LT500D-style cellular pages that show `icon-4g2` should now report **Signal strength: 2**, even if the detailed page also has an RSSI value that would previously map to 4.
- **Network type** remains the network generation, such as 4G.
- Standard **Download diagnostics** no longer probes every live router endpoint, which should avoid long-running downloads that can fail as `401: Unauthorized` with some authentication/proxy setups.
- The full live endpoint probe remains available through `cudy_router.generate_debug_report` when a maintainer asks for deeper router page details.
- README, issue template, and troubleshooting docs now describe the split between quick standard diagnostics and the slower debug report action.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant. After restart, check **Network type** and **Signal strength** on the router device.

## Version 1.3.31

This release fixes cellular signal parsing on LT500D-style firmware where the router hides the useful bar count inside an icon class such as `icon-4g2`. Home Assistant now reads that as **Network type: 4G** and **Signal strength: 2** instead of mixing the network generation into the signal value. Tiny icon classes: surprisingly opinionated.

Users may notice:

- The modem **Signal strength** sensor now uses the router's 0-4 bar value when the cellular status page exposes compact icon classes such as `icon-4g2`.
- The modem network entity is now labelled **Network type** so it is clear that it reports the mobile network generation, such as 3G, 4G, or 5G.
- The original rendered network text, such as `Movistar 4G`, is preserved in diagnostics attributes when available.
- The bug report form, README, and troubleshooting docs now warn that Home Assistant diagnostics can take a few minutes to prepare on some routers.
- The diagnostics instructions now advise starting the download from the Home Assistant menu and not opening the diagnostics URL in a new tab, because that can return `401: Unauthorized` before Home Assistant has finished preparing the file.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant. After restart, LT500D and similar cellular-router users should check the router device for **Network type** and **Signal strength**.

## Version 1.3.30

This release fixes WISP public IP detection for LT300-style firmware that loads the useful WISP table from a path-style LuCI route instead of the query-string routes the integration was already probing. In plain terms: the router had the address, but it put it behind the web UI's backstage door.

Users may notice:

- The **WISP public IP** sensor can now be populated from `admin/network/wireless/wds/status/detail/1/wisp`, the route used by the LT300 V3 emulator WISP page.
- The integration probes that path-style WISP detail endpoint before the older query-string detail routes, so richer WISP status data wins when the router exposes it.
- WISP diagnostics now include the WISP page shell and the path-style WISP config/status routes, which should make future reports clearer when the router UI loads values with JavaScript.
- Diagnostic route discovery now understands emulator-prefixed LuCI URLs such as `/emulator/LT300V3/cgi-bin/luci/...` and normalizes them to router paths.
- Existing modem/cellular entities, WISP enabled handling, R700 multi-WAN probing, and CPU/RAM sensors are unchanged.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant. After restart, open the router device and check for **WISP public IP** if your router web UI shows that value under WISP or Host Network.

## Version 1.3.29

This release adds CPU and RAM usage sensors for Cudy firmware that exposes live load samples, including the R700 dashboard pattern where the browser fills in the numbers from an AJAX endpoint. The router was already doing the maths; Home Assistant just needed to ask the right page politely.

Users may notice:

- R700 and other routers that expose LuCI load samples can now show **CPU usage** and **RAM usage** sensors on the main router device.
- The sensors are created only when the router returns real values, so models without this endpoint should not gain empty CPU/RAM entities.
- The parser also understands rendered dashboard labels such as `CPU: 37.19% / MEM: 36.00%` for diagnostics and fixture coverage.
- The public Cudy emulator catalog was checked during this release; the load endpoint was present for R700 and C200P at the time of testing.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant. After restart, open the router device and look for **CPU usage** and **RAM usage** if your router web UI shows those values.

## Version 1.3.28

This release fixes an R700 multi-WAN discovery issue that could show only WAN1 after an update or reload, and expands WISP diagnostics so LT300 V2-style routers can tell us exactly where they hide the public IP value next time. Routers do like a dramatic entrance.

Users may notice:

- R700 and similar multi-WAN routers now probe the individual WAN aliases directly instead of trusting the load-balancing summary as the only source of truth.
- WAN2, WAN3, and WAN4 entities should be recreated when their individual status pages expose real WAN data, even if the load-balancing summary only reports WAN1.
- Placeholder or duplicate WAN pages are still ignored, so inactive WAN slots should not grow new empty entities just because they have a protocol label.
- WISP diagnostics now include likely station interface names such as `apcli0`, `wwan`, `wisp`, `wlan01`, and `wlan11`.
- WISP diagnostics also capture relevant LuCI/AJAX routes discovered from the router's WISP page, then probe those discovered routes in the same report.
- The WISP data change is diagnostic-only for now; it does not guess a public IP from modem/cellular data.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant. R700 users should check the router device for WAN2/WAN3/WAN4 entities after restart. LT300 V2 WISP users who still miss **WISP public IP** should send a fresh diagnostics file from this version.

## Version 1.3.27

This release follows up on LT300 V2 WISP public IP detection for firmware that shows the value in the router UI but returns only the outer LuCI shell from the normal WISP page URL.

Users may notice:

- The **WISP public IP** sensor should now appear on LT300 V2-style firmware when the router exposes that value through the detailed WISP status route.
- The integration now probes extra WISP detail/status routes before falling back to the compact WISP status and data endpoints.
- WISP radio details from the JSON data endpoint are still merged with the public IP from the richer status table, so SSID, BSSID, channel, channel width, protocol, signal, and transmit power stay together.
- Diagnostics now include the new WISP route candidates, which should make future reports less like playing hide-and-seek with a router web UI.
- Existing WISP switches, cellular/modem entities, connected-device options, and tracker behavior are unchanged.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant. After restart, open the router device and look for **WISP public IP** if your router web UI shows that value under **System Status > WISP**.

## Version 1.3.26

This release attempted to improve WISP public IP detection on LT300 V2 firmware that shows the value on the full WISP page instead of the compact WISP status/data endpoints.

Users may notice:

- The **WISP public IP** sensor may appear when the router web UI returns the full WISP table directly.
- The integration now probes the full WISP page as well as the compact WISP endpoints, so firmware that hides the good stuff on the bigger page is covered.
- WISP BSSID, channel, channel width, and protocol values can also be preserved from the full WISP table when the router exposes them there.
- Diagnostics and debug reports now include the full WISP page probe with redacted parser output, making it easier to confirm whether the router exposed the public IP.
- Existing WISP model support, the WISP enabled switch, cellular/modem entities, connected-device options, and tracker behavior are unchanged.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant. After restart, open the router device and look for **WISP public IP** if your router firmware shows that value in the WISP page.

## Version 1.3.25

This release fills in the missing WISP public IP value for routers that show it in the WISP GUI.

Users may notice:

- Supported WISP routers can now expose a **WISP public IP** sensor when the router returns that field from the WISP status or data pages.
- The WISP public IP is separate from the modem public IP, so LT300 V2 users can see the address for the WISP uplink without having the cellular radio steal the spotlight.
- Debug reports now prove whether the WISP public IP was present in parsed WISP endpoint output while keeping the address redacted.
- The existing WISP model gating, WISP enabled switch behavior, and modem entities remain unchanged.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant. After restart, open the router device and look for **WISP public IP** if your router firmware exposes it.

## Version 1.3.24

This release adds WISP as a first-class uplink for supported Cudy routers, including LT300 V2 devices reported by the router as `LT300 V2.0`.

Users may notice:

- Supported WISP routers can now expose WISP status, SSID, BSSID, signal, quality, channel, channel width, protocol, and transmit power sensors.
- Routers that expose the safe WISP enabled form field can also show a **WISP enabled** configuration switch.
- LT300 V2 users who use WISP as the primary WAN should now have explicit WISP entities instead of only seeing cellular/modem entities and wondering why Home Assistant thinks the router is living its best 4G-only life.
- Existing modem entities stay visible because they describe the cellular radio, not necessarily the active primary uplink.
- Diagnostics and debug reports now include WISP endpoint probes and entity catalog rows, with the existing redaction handling applied.
- WISP entities are only created for mapped WISP-capable models or when live parsed data proves the module exists; unsupported routers should not grow mystery WISP entities.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant. After restart, open the router device and look for the new WISP entities if your model supports WISP.

## Version 1.3.23

This release fixes a startup failure caused by a partial Beautiful Soup dependency import inside Home Assistant.

Users may notice:

- The Cudy Router integration should no longer fail setup with `module 'bs4' has no attribute 'Tag'`.
- Router login and data collection continue to work with the current Cudy P5 firmware shape.
- The integration now repairs stale Beautiful Soup selector-module references more carefully after a broken import attempt.
- Release notes now get a small touch of humour. Not enough to distract from the fix, just enough to prove the changelog had a cup of tea.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant so the repaired Python module is loaded.

## Version 1.3.22

This release adds WR3000S WAN status support and fixes a case where WAN values could be hidden when a router was treated as a best-effort unknown model.

Users may notice:

- WR3000S routers can now expose WAN connected time, public IP, WAN IP address, and session upload/download values when the router returns them on the WAN detail page.
- WAN values are no longer suppressed just because an empty modem probe ran first. This helps non-cellular routers keep real WAN data visible.
- P5 and other cellular routers still avoid duplicate WAN entities when the matching modem/cellular entity already has a real value.
- WR3000S is now mapped as a standard router model instead of falling through to the permissive unknown-model profile.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant.

## Version 1.3.21

This release fixes VPN status selection when a router exposes multiple VPN status pages at the same time.

Users may notice:

- The VPN protocol sensor now follows the selected VPN protocol from the router settings page when that information is available.
- Inactive VPN protocol pages should no longer override the active protocol. For example, an OpenVPN Server setup should not show as PPTP Client only because the PPTP status page still returns stale data.
- R700 routers using PPTP should keep the VPN client count from the active PPTP/device data instead of being forced back to 0 by an inactive OpenVPN Server page.
- The HACS installation button in the project documentation now opens in a new browser tab.
- The wiki guidance was expanded so users can find release notes, upgrade steps, and troubleshooting pages more easily.

No configuration changes are required. Update through HACS or replace the custom component manually, then restart Home Assistant.

For each release, this page should be updated with:

- What changed for users.
- What users may notice after updating.
- Any action users need to take.
- Compatibility or router-model changes.
- Troubleshooting notes for the new version.

## Upgrade Through HACS

1. Open **HACS** in Home Assistant.
2. Find **Cudy Router**.
3. Download the available update.
4. Restart Home Assistant.
5. Open the Cudy Router device and confirm the expected entities are available.

If HACS still shows an older version, use **Update information** from the HACS repository menu and check the GitHub releases page.

## Manual Upgrade

1. Download or clone the new repository version.
2. Replace `custom_components/cudy_router`.
3. Restart Home Assistant.
4. Confirm the integration loads and the main router device updates.

Do not leave backup folders such as `cudy_router.old`, `cudy_router.bak`, or `cudy_router.new` inside `custom_components`.

## Post-Upgrade Checklist

- Confirm Home Assistant has restarted after the update.
- Check the main router device for unavailable entities.
- Check connected-device and tracker options if client behavior changed.
- Check the SMS panel if your router supports SMS.
- Run `cudy_router.generate_debug_report` if WAN, VPN, SMS, mesh, or settings values look wrong.

## Related Pages

- [[Updating, Removing, and Reinstalling]]
- [[First Run Checklist]]
- [[Error Messages and Repairs]]
