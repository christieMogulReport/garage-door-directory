---
title: "Garage door opener won't connect to Wi-Fi after a router change or reset"
slug: garage-door-opener-wont-connect-to-wifi
description: "Unplugged your router, swapped to a new mesh system, or changed your Wi-Fi password and now your smart garage door opener is offline? Step-by-step reconnection for Chamberlain/LiftMaster myQ and Genie Aladdin Connect, required 2.4 GHz and router settings, known router quirks (Eero, TP-Link Deco, Starlink, T-Mobile, Linksys), LED color meanings, and garage signal fixes."
last_updated: 2026-12-24
draft: false
listings:
  - name: "Chamberlain / LiftMaster: Reconnect myQ After a Router or Wi-Fi Change"
    url: https://support.chamberlaingroup.com/s/article/How-to-Reconnect-to-myQ-after-Replacing-the-Router-or-Changing-the-Router-Settings
    summary: "Official step-by-step instructions to update Wi-Fi settings on a myQ Wi-Fi garage door opener, Smart Garage Hub/Control, or integrated camera."
    category: Official myQ Support
  - name: "Chamberlain / LiftMaster: myQ Wi-Fi Network Requirements and Router Settings"
    url: https://support.chamberlaingroup.com/s/article/Recommended-router-settings-for-the-MyQ-Wi-Fi-products-1484145723404
    summary: "Required router settings for myQ devices: 2.4 GHz band, visible SSID, WPA2/WPA3 Personal, DHCP, 802.11 b/g/n, and TCP Port 8883."
    category: Official myQ Support
  - name: "Chamberlain / LiftMaster: Known Router Compatibility Issues & Workarounds"
    url: https://support.chamberlaingroup.com/s/article/Router-Compatibility-with-myQ-Wi-Fi-Devices
    summary: "Model-specific fixes for Eero 6+/Pro 6E, TP-Link Deco M4, Starlink, T-Mobile Arcadyan KVD21, CenturyLink C4000, Arris SBG6580, and Linksys E5400."
    category: Official myQ Support
  - name: "Genie: Aladdin Connect FAQs (Bluetooth Pairing, Wi-Fi & AP Mode)"
    url: https://www.geniecompany.com/aladdin-connect-faq-s
    summary: "Official Genie troubleshooting for Bluetooth pairing errors, missing SSIDs, signal requirements, and Access Point (AP) mode Wi-Fi setup."
    category: Official Genie Support
  - name: "Genie: Aladdin Connect Door Control Module Wi-Fi LED Meanings"
    url: https://support.geniecompany.com/app/answers/detail/a_id/1272/kw/Aladdin%2520connect%2520is%2520flashing%2520green
    summary: "What red, yellow, blinking green, and solid green Wi-Fi lights mean on the Genie Aladdin Connect module."
    category: Official Genie Support
---

If you unplugged your router, switched internet providers, installed a new mesh system, or changed your Wi-Fi password and your smart garage door opener refuses to come back online, you are not alone. Your **wall button, handheld remote, and exterior keypad** work over local radio or wiring and should keep opening the door while you sort out Wi-Fi. (If the whole myQ service is having an outage rather than your home network, see our [myQ app down guide](/myq-app-down-garage-door/).)

Most multi-hour setup loops come down to one of four things: the opener still holds old Wi-Fi credentials, the new router is hiding or steering away from **2.4 GHz**, a router security/firewall setting is blocking cloud communication, or the garage signal is just barely too weak to finish pairing.

---

## 1. Quick checks before touching router settings

Before digging into router menus, Chamberlain Group's official network checklist recommends doing these quick checks first ([Chamberlain Network Requirements](https://support.chamberlaingroup.com/s/article/Recommended-router-settings-for-the-MyQ-Wi-Fi-products-1484145723404)):

- **Power-cycle the router:** Unplug it for 30 seconds, plug it back in, and wait for internet access to return.
- **Restart your phone** and make sure **Bluetooth** is turned on (both myQ and newer Genie Aladdin Connect setups use Bluetooth during pairing).
- **Turn OFF cellular / mobile data on your phone during setup.** Both Chamberlain and Genie flag this because phones can silently switch to cellular data when connecting to a temporary setup network, breaking the handoff ([Chamberlain Network Requirements](https://support.chamberlaingroup.com/s/article/Recommended-router-settings-for-the-MyQ-Wi-Fi-products-1484145723404); [Genie Signal Guide](https://store.geniecompany.com/blogs/genie-blog/how-to-improve-wi-fi-signal-in-your-garage-for-your-aladdin-connect)).
- **Stay close to the opener or hub** while pairing. Genie notes Bluetooth range is typically 30–50 ft (and the hub stays in pairing mode for 15 minutes before timing out) ([Genie FAQs](https://www.geniecompany.com/aladdin-connect-faq-s)).
- **Confirm the opener has power** and its LEDs are lit. If the motor unit is completely dark, start with our [garage door opener has no power guide](/garage-door-opener-dead-no-power/).

---

## 2. Reconnect Chamberlain / LiftMaster (myQ) after a router or password change

Chamberlain notes that **each myQ device must be reconnected separately** (opener, hub, and camera each need their own Wi-Fi update) ([Chamberlain Reconnect Guide](https://support.chamberlaingroup.com/s/article/How-to-Reconnect-to-myQ-after-Replacing-the-Router-or-Changing-the-Router-Settings)).

### Built-in Wi-Fi garage door opener
1. Open the **myQ app**, tap the offline garage door opener on the Home screen, and tap **Update your Wi-Fi settings** (or tap the gear icon **⚙ → My Devices → Select Device → Update Wi-Fi Settings**).
2. Follow the in-app prompts. Depending on your model, the app may ask you to do one of two things on the ceiling motor unit (use a sturdy ladder):
   - **Clear saved Wi-Fi settings (older models):** Locate the **black adjustment button** between the Up and Down arrows, press and hold it until the LED turns off, then return to the app and tap **Next**.
   - **Enter Wi-Fi setup via Learn button:** Press and release the **Learn button** on the opener motor **three times**, then return to the app.
3. Complete the prompt in the app: on Apple devices tap **Join** to connect to the `myQ-XXX` network if prompted; on Android select your home Wi-Fi network, enter the password, and tap **Next → Finish** ([Chamberlain Reconnect Guide](https://support.chamberlaingroup.com/s/article/How-to-Reconnect-to-myQ-after-Replacing-the-Router-or-Changing-the-Router-Settings)).

### myQ Smart Garage Hub or Smart Garage Control (add-on hub)
1. In the myQ app, tap the gear icon **⚙ → My Devices → select the hub → Change Wi-Fi Settings**.
2. To reset Wi-Fi on the hub itself, press and hold the **Gear button** on the hub and release when the LED flashes **blue**.
3. Follow the app to pair, pick your home Wi-Fi network, and enter the new password ([Chamberlain Reconnect Guide](https://support.chamberlaingroup.com/s/article/How-to-Reconnect-to-myQ-after-Replacing-the-Router-or-Changing-the-Router-Settings)).

### Opener with an integrated myQ camera
1. In the myQ app, go to **Settings → Devices → Cameras → select the camera → Update Wi-Fi Settings**.
2. Press and hold the **side button for 20 seconds** until the LED flashes **blue**, enable Bluetooth if prompted, select the camera, and enter your home Wi-Fi credentials ([Chamberlain Reconnect Guide](https://support.chamberlaingroup.com/s/article/How-to-Reconnect-to-myQ-after-Replacing-the-Router-or-Changing-the-Router-Settings)).

---

## 3. Reconnect Genie Aladdin Connect

Genie's Aladdin Connect operates on the **2.4 GHz band** (it is compatible with dual-band routers, but only uses 2.4 GHz) and supports **WPA, WPA2, and WPA3** ([Genie Compatibility](https://store.geniecompany.com/blogs/genie-blog/compatibility-and-aladdin-connect-technology); [Genie FAQs](https://www.geniecompany.com/aladdin-connect-faq-s)).

- **Standard Bluetooth setup:** Press the **Wi-Fi button** on the hub until it beeps and the Wi-Fi LED blinks **blue** (pairing mode stays active for 15 minutes). Make sure Bluetooth is enabled in your phone's settings and allowed for the Aladdin Connect app ([Genie FAQs](https://www.geniecompany.com/aladdin-connect-faq-s)).
- **Fallback Access Point (AP) mode (already-registered hubs):** If standard Bluetooth pairing won't finish on an already-registered hub, Genie's FAQ documents an AP-mode path: press and hold the **Wi-Fi button** for about **10 seconds** until the LED changes from blinking blue to **blinking blue and red**, connect your phone or computer Wi-Fi to the `gdocntl-XXXXXX` network, and follow the browser prompt ([Genie FAQs](https://www.geniecompany.com/aladdin-connect-faq-s)).

---

## 4. What the Wi-Fi LED colors actually tell you

Checking the LED saves hours of guessing whether the problem is your password, your router, or the cloud server:

### Chamberlain / LiftMaster myQ
- **Blinking blue:** The hub or opener is not connected to Wi-Fi — either ready for setup or dropped off your router. Check your Wi-Fi password, 2.4 GHz availability, and signal strength in the garage ([Chamberlain Blinking Blue Guide](https://support.chamberlaingroup.com/s/article/Unable-to-Connect-a-Smart-Garage-Control-or-Smart-Garage-Hub-to-Wi-Fi-and-LED-Light-Flashes-Blue)).
- **Blinking green:** The opener **is connected to your router**, but cannot finish talking to the myQ server. Power-cycle the opener and router first; if it stays blinking green, a router firewall or blocked port is the usual suspect ([Chamberlain Blinking Green Guide](https://support.chamberlaingroup.com/s/article/Unable-to-connect-the-Wi-Fi-Garage-Door-Opener-to-Wi-Fi-network-and-LED-light-flashes-green)).

### Genie Aladdin Connect (Door Control Module)
Per Genie's support documentation ([Genie Wi-Fi LED Meanings](https://support.geniecompany.com/app/answers/detail/a_id/1272/kw/Aladdin%2520connect%2520is%2520flashing%2520green)):
- **Red:** Not configured and/or no Wi-Fi connection.
- **Yellow:** In Wi-Fi configuration mode and ready to be set up.
- **Blinking green:** Connected to your Wi-Fi router, but **not** connected to the internet or cloud server.
- **Solid green:** Properly connected and ready for use.

---

## 5. Router settings that silently block smart garage door openers

If setup fails repeatedly after a router swap, verify every item on Chamberlain's required network settings list ([Chamberlain Network Requirements](https://support.chamberlaingroup.com/s/article/Recommended-router-settings-for-the-MyQ-Wi-Fi-products-1484145723404)):

| Setting | Required / Recommended | What Breaks Connection |
|---|---|---|
| **Frequency band** | **2.4 GHz** enabled | 5 GHz-only networks (neither myQ openers nor Genie Aladdin Connect use 5 GHz) |
| **Network visibility** | **SSID Broadcast ON** (visible network) | Hidden Wi-Fi networks |
| **Security mode** | **WPA2 Personal** or **WPA3 Personal** | WPA2/WPA3 Enterprise, corporate, school, or guest networks |
| **Wireless standard** | **802.11 b/g/n** supported | Routers locked to **802.11ac-only** mode |
| **IP assignment** | **DHCP enabled** | Static-only / DHCP disabled |
| **Access control** | **MAC filtering disabled** (or opener added to allowlist) | Router blocking unknown MAC addresses |
| **Firewall / ports** | **TCP Port 8883** open inbound and outbound (myQ) | ISP or router firewall blocking Port 8883 (connects to Wi-Fi, then shows offline) |
| **Wi-Fi channel** | **Auto** (or manually try **1, 6, or 11** if dropping) | Heavy channel interference |

Chamberlain also notes that routers running custom open-source firmware such as DD-WRT or OpenWRT are untested and compatibility is unknown ([Chamberlain Network Requirements](https://support.chamberlaingroup.com/s/article/Recommended-router-settings-for-the-MyQ-Wi-Fi-products-1484145723404)).

---

## 6. Known router compatibility quirks (straight from Chamberlain's list)

If you have one of these specific routers or mesh systems, Chamberlain documents known compatibility issues and workarounds ([Chamberlain Router Compatibility](https://support.chamberlaingroup.com/s/article/Router-Compatibility-with-myQ-Wi-Fi-Devices)):

- **Eero 6+ and Pro 6E (v7.3.3-2):** Frequent disconnects caused by **Client Steering** pushing the myQ device to a distant mesh node. Chamberlain recommends contacting your ISP/support to disable Client Steering.
- **TP-Link Deco M4 (v4.6):** Frequent disconnects until **Beamforming** is disabled in router settings.
- **Starlink Wi-Fi Router:** Older firmware prevents connection; update to at least firmware **2024.05.31** (myQ connects with default settings once updated).
- **T-Mobile Arcadyan KVD21 5G LTE Gateway:** Firmware **1.00.18** blocks connection; update to **1.00.20** or later so it broadcasts both 2.4 GHz and 5 GHz (or connect a compatible router to a LAN port).
- **CenturyLink C4000 series:** Certain myQ video/camera openers and keypads may stay flashing green due to a router/service interaction; Chamberlain advises contacting CenturyLink directly.
- **Arris SURFboard SBG6580 (v8.5):** Default security settings are incompatible; switch the router to **WPA2 or WPA3**.
- **Linksys E5400:** Built-in **SPI firewall** blocks myQ devices unless disabled.
- **Logitec LAN-W300NRSB (1.0.6.2):** Listed as not compatible with myQ devices.

---

## 7. Check Wi-Fi signal strength in the garage

Garages sit behind exterior walls, appliances, and metal doors that eat Wi-Fi signal.

- **Minimum signal test:** Turn off cellular data on your phone, stand next to the garage door opener or hub, and check the Wi-Fi icon. Genie specifies that Aladdin Connect needs at least **two bars (-65 dBm)** to communicate reliably ([Genie Signal Guide](https://store.geniecompany.com/blogs/genie-blog/how-to-improve-wi-fi-signal-in-your-garage-for-your-aladdin-connect); [Genie FAQs](https://www.geniecompany.com/aladdin-connect-faq-s)).
- **Quick signal fixes before buying hardware:** Move the router out of cabinets or drawers, keep it elevated and away from large metal objects or microwaves, and place it closer to the garage wall if possible. If the signal is still weak, both Chamberlain and Genie suggest adding a **Wi-Fi extender** placed *between* the router and the garage (where it still gets a strong signal from the router) rather than inside the dead zone ([Chamberlain Signal Guide](https://support.chamberlaingroup.com/s/article/How-to-improve-your-Wi-Fi-signal)).

---

## When to stop troubleshooting and call support

- **Chamberlain / LiftMaster:** Technical support can walk through opener/app errors, but Chamberlain explicitly notes it does **not** troubleshoot router configuration changes — contact your **ISP or router manufacturer** for port 8883, firewall, or 2.4 GHz band changes ([Chamberlain Network Requirements](https://support.chamberlaingroup.com/s/article/Recommended-router-settings-for-the-MyQ-Wi-Fi-products-1484145723404)).
- **Genie Aladdin Connect:** Support hours are listed on Genie's support page as Monday–Friday 8 AM–7 PM CT and Saturday 9 AM–5 PM CT (call or check their site to confirm current holiday hours) ([Genie Support](https://www.geniecompany.com/aladdin-connect-support)).
- **Want to skip cloud apps altogether?** If you're tired of fighting Wi-Fi cloud hubs or want to upgrade an older opener, see our [retrofit smart garage door controller guide](/make-old-garage-door-opener-smart/).
