This page is a WIP with some outdated screenshots!!

# SmokeSync

One Android app for Char-Griller's connected smokers. It replaces the two original apps:


| Grill | Original app it replaces |
|---|---|
| **Gravity 980** | Char-Griller Gravity 1.0.2 |
| **Auto Kamado (Akorn)** | Char-Griller 2.0.8 |

SmokeSync connects over **Bluetooth** when you're near the grill and switches to **Wi-Fi** automatically when you're out of
Bluetooth range but on the same network. Several grills can be connected at once.

It has no cloud, account, ads or tracking. Everything stays between your phone and your grills.

> SmokeSync is an independent project. It is not made by, affiliated with, or endorsed by Char-Griller.

---

<p align="center">
  <img width="120" alt="SmokeSync icon" src="https://github.com/user-attachments/assets/7e47ac00-ba22-48e9-8305-55ac9754985d" />
</p>

## Screenshots

<table>
  <tr>
    <td align="center" valign="top" width="25%">
      <a href="https://github.com/user-attachments/assets/bcb051a3-b6b5-4a39-9188-67a5e02e385d">
        <img width="180" alt="Empty list" src="https://github.com/user-attachments/assets/bcb051a3-b6b5-4a39-9188-67a5e02e385d" />
      </a>
      <br><b>First launch</b><br>
      <sub>Start here: power on a grill, stand nearby and tap + Add grill</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <a href="https://github.com/user-attachments/assets/65eff232-9796-4f83-a789-d63317e14d24">
        <img width="180" alt="Grills found" src="https://github.com/user-attachments/assets/65eff232-9796-4f83-a789-d63317e14d24" />
      </a>
      <br><b>Add a grill</b><br>
      <sub>Nearby grills found over Bluetooth; tap one to add it</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <a href="https://github.com/user-attachments/assets/795d1250-086f-45f5-bc8c-1b73ed0e9754">
        <img width="180" alt="Grills" src="https://github.com/user-attachments/assets/795d1250-086f-45f5-bc8c-1b73ed0e9754" />
      </a>
      <br><b>Grills</b><br>
      <sub>Gravity 980 and Auto Kamado side by side: live temps, probes, damper and controls</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <a href="https://github.com/user-attachments/assets/f6cc7245-1fea-4ea1-911e-a211c1e5153d">
        <img width="180" alt="Cook logs" src="https://github.com/user-attachments/assets/f6cc7245-1fea-4ea1-911e-a211c1e5153d" />
      </a>
      <br><b>Cook logs</b><br>
      <sub>Every cook is saved automatically, with an optional description</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%">
      <a href="https://github.com/user-attachments/assets/308efb42-101a-4183-baf1-de3d1fdace30">
        <img width="180" alt="Cook chart" src="https://github.com/user-attachments/assets/308efb42-101a-4183-baf1-de3d1fdace30" />
      </a>
      <br><b>Cook chart</b><br>
      <sub>Grill, set temp and both probes over time, with a readings table and CSV sharing</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <a href="https://github.com/user-attachments/assets/f777a724-606b-4cec-bba4-4a209407b61c">
        <img width="180" alt="Wood Guide" src="https://github.com/user-attachments/assets/f777a724-606b-4cec-bba4-4a209407b61c" />
      </a>
      <br><b>Wood Guide</b><br>
      <sub>Which smoking woods pair best with each food</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <a href="https://github.com/user-attachments/assets/5f001954-d180-455e-84cd-b779c6d303eb">
        <img width="180" alt="Smoke Temp and Time" src="https://github.com/user-attachments/assets/5f001954-d180-455e-84cd-b779c6d303eb" />
      </a>
      <br><b>Smoke Temp &amp; Time</b><br>
      <sub>Smoker temp, cook time and done temp by cut, in °F or °C</sub>
    </td>
    <td></td>
  </tr>
</table>

### Notifications

<p align="center">
  <a href="https://github.com/user-attachments/assets/aeb3c6fb-cf2f-48f2-91c0-2b8c2567bf9f">
    <img width="420" alt="Collapsed notification" src="https://github.com/user-attachments/assets/aeb3c6fb-cf2f-48f2-91c0-2b8c2567bf9f" />
  </a>
  <br><sub><b>Collapsed:</b> first grill's temps at a glance</sub>
  <br><br>
  <a href="https://github.com/user-attachments/assets/ef8a00c7-0f1f-48e7-81e2-a226fdff1c74">
    <img width="420" alt="Expanded notification" src="https://github.com/user-attachments/assets/ef8a00c7-0f1f-48e7-81e2-a226fdff1c74" />
  </a>
  <br><sub><b>Expanded:</b> every grill in bold with its probes, plus a Close button</sub>
</p>

## Features

- Live grill temperature and set point, both meat probes with targets, and a cook timer
- **Auto Kamado:** Hold (pauses the fan, like the controller's HOLD button), fan override (AUTO, 0, 5, 20, 40, 60, 80, 100%),
  and the recommended damper setting next to the set temp (`Grill set: 225°F - Damper 1`)
- **Gravity 980:** Fan Boost
- °F / °C switching and shut down (power-on is only possible at the controller, for safety, the same as the original apps)
- Wi-Fi setup for each grill over Bluetooth
- Mini graph of the cook in progress on each grill card (tap it for the full cook log)
- Background monitoring with a status notification showing the temps and probes of each grill in use
  (grills that are off or offline are left out)
- Alerts: probe target reached, grill up to temp, temperature dropping (fuel running out), timer done,
  error codes (ErP / ErF / ErH, hopper door), door open, connection lost
- **Cook log:** a reading every 30 seconds while a grill is on, with a chart, a readings table (1 / 5 / 10 min),
  a description per cook (e.g. "Brisket") and CSV sharing. Quick power on/off blips under 10 minutes are hidden.
- **Wood Guide** and **Smoke Temp & Time** reference charts (with a °F / °C toggle)
- Reorder grills, rename them, or hide one from the notification for the current session
- Safety limits on every temperature you can send (see [Safety limits](#safety-limits))
- Version and update check at the bottom of the main screen: shows when a newer release is on GitHub (tap to open it)

## Requirements

- **SmokeSync.apk:** Android 13 or newer (developed and tested on Android 17)
- **SmokeSync-Legacy.apk:** Android 7.0 to 12, for older phones and tablets
- Bluetooth LE. The grill's Wi-Fi only joins **2.4 GHz** networks.

### Which APK?

| | SmokeSync | SmokeSync Legacy |
|---|---|---|
| File | `SmokeSync.apk` | `SmokeSync-Legacy.apk` |
| Android | 13 and newer | 7.0 and newer |
| App name on the phone | SmokeSync | **SmokeSync Legacy** |
| Package ID | `com.grillhub.app` | `com.grillhub.app.legacy` |
| Version shown | e.g. `1.11` | e.g. `1.11-legacy` |

Both have the same features. Because their package IDs differ, they are separate apps: both can be installed on one phone,
and each keeps its own grills and cook logs. On Android 13 and newer, use the regular SmokeSync.

**Legacy notes (Android 7 to 11):** Android grants Bluetooth scanning through the **Location** permission on these versions, so
SmokeSync Legacy asks for Location, and **Location must be switched on** while adding a grill. Android 12 uses the
*Nearby devices* permission like the regular app.

## Install

1. Uninstall or force-stop the original Char-Griller apps. The controller accepts only one Bluetooth connection at a time.
2. Copy `SmokeSync.apk` (or `SmokeSync-Legacy.apk` on Android 7–12) to the phone and open it. Allow "Install unknown apps"
   for your file manager when Android asks.
3. Open SmokeSync and allow **Nearby devices** (or **Location** on Android 7–11) and **Notifications**.
4. Power on a grill, stand next to it, tap **+ Add grill**, then tap it in the list. Repeat for each grill.
5. On each grill's card, tap **Wi-Fi setup**, pick your network and enter the password.

Updates install over the existing app and keep your grills, settings and cook logs.

### If the install is blocked

**Samsung: "Auto Blocker" message.** Samsung Galaxy phones (One UI 6 and later) have a security feature called Auto Blocker.
While it's on, it blocks apps that don't come from the Play Store or Galaxy Store, and on many newer Galaxy phones it's on by
default. To install SmokeSync:

1. Open **Settings → Security and privacy → Auto Blocker** and turn it **off**.
2. Install `SmokeSync.apk`.
3. Turn **Auto Blocker back on** if you want it. SmokeSync keeps working normally.

With Auto Blocker on, a sideloaded app can't be *updated* either, so turn it off again briefly each time you install a new
SmokeSync version. Menu names can differ slightly between phones and One UI versions.

**Google Play Protect warning.** Play Protect may say the app is unrecognized and offer to scan it. That's normal for apps that
aren't on the Play Store. Tap **More details → Install anyway**, or let it scan and then install.

**"Install unknown apps."** Android asks you to allow installs from whichever app opened the APK (Files, My Files, Chrome and so on).
Allow it for that app. You can turn it back off afterwards.

**Coming in 2027: Google developer verification.** Google is starting to require apps on certified Android phones to be
registered by a verified developer. It began in Brazil, Indonesia, Singapore and Thailand on September 30, 2026, and goes global
in 2027. After that, an unregistered app like SmokeSync can still be installed with **ADB** from a computer, or through
Google's "advanced flow" for installing apps from unverified developers. Google also offers free limited-distribution
registration for hobbyists. See [developer.android.com/developer-verification](https://developer.android.com/developer-verification).

---

## Safety limits

SmokeSync refuses to send values outside the ranges the original Char-Griller apps allowed. It shows an "Out of range" message
and sends nothing:

| Setting | °F | °C |
|---|---|---|
| Grill set temperature (both grills) | 200–700 | 95–370 |
| Probe target, Gravity 980 | 50–250 | 10–120 |
| Probe target, Auto Kamado | 50–225 | 10–107 |
| Timer | up to 24 h (1440 min) | |

0 always means off / clear. The range shown in each input box follows the grill's current units. The controllers also have their
own limits and safety logic; these app limits are an extra layer, not a replacement for watching your cook.

---

## Why the original apps stopped working

The original apps were decompiled to work out how they talk to the grills. Along the way, several reasons turned up for why
they run badly, or not at all, on current Android versions. Neither app had kept up with the platform changes listed here.

**1. Missing Android 12+ Bluetooth permissions (Gravity app).**
Android 12 replaced location-based Bluetooth access with the *Nearby devices* permissions (`BLUETOOTH_SCAN`,
`BLUETOOTH_CONNECT`). The Gravity app targets Android 11 and never asks for them, so it only works in a compatibility mode
that needs Location switched on and granted. That's why scanning often found nothing.

**2. Reliance on hidden Android internals.**
Before each Bluetooth write, the apps read a private field inside Android's Bluetooth code (`mDeviceBusy`) using reflection.
Android has blocked apps from these internal fields since Android 9. The check silently fails, so the apps fire writes
regardless of whether the previous one finished.

**3. No Bluetooth write queue.**
Android's Bluetooth LE stack handles one operation at a time. The apps send commands without waiting for the previous one to
complete, so commands sent close together (for example, Wi-Fi setup followed by a status request) can be dropped.

**4. Trying to switch Bluetooth on by themselves.**
If Bluetooth was off, the apps called `BluetoothAdapter.enable()`. Since Android 13, apps targeting current versions can't do
that, so the call quietly does nothing and the app just waits.

**5. Background services that modern Android shuts down.**
Each app runs two extra services in separate background processes to stay alive. Android has tightened background execution
in nearly every release since 8. Android 14 also requires each foreground service to declare a type, and these declare none.
The result is the dropped connections and missing alerts once the phone is locked or the app is in the background.

**6. Wi-Fi assumptions about your network.**
The apps' network-discovery code broadcasts to a fixed address, `192.168.0.255`, which only reaches networks numbered
`192.168.0.x`. Many routers use `192.168.1.x`, `10.0.0.x` or something else.

**7. A typo in the classic Bluetooth code.**
The legacy serial-Bluetooth path uses the identifier `00001101-2300-1000-8000-00815F9B34FB`. The standard Serial Port
identifier is `00001101-0000-1000-8000-00805F9B34FB`, so that connection path can never match.

**8. Status over Bluetooth only shown when Wi-Fi was also connected.**
Both apps ignore the grill's Bluetooth status messages unless a Wi-Fi connection is also up. Near the grill with no Wi-Fi
connection, they could show nothing even though the grill was sending data.

**Also worth knowing:** both apps bundle Tencent's *Bugly* crash-reporting SDK. They also request permissions they don't need
for a grill, such as `READ_PHONE_STATE`, `READ_LOGS` and `ACCESS_MEDIA_LOCATION`. SmokeSync has no third-party SDKs and only
asks for Nearby devices (Location on Android 7–11) and Notifications.

**How SmokeSync handles these points:**
- It targets Android 15 with the modern Bluetooth permissions.
- It queues Bluetooth operations one at a time.
- It gets each grill's IP address directly from the grill over Bluetooth, so it works on any home network.
- It reads status from whichever connection is up.
- It uses a single properly typed foreground service that only runs while there are grills to watch.

---

## How the grills communicate

Both controllers share one protocol.

**Bluetooth LE:** service `0xAAAA`, write characteristic `0xBBB0` (write without response), notify characteristic `0xBBB1`.
**Wi-Fi:** plain TCP to the grill on port **3333**. The grill's IP comes from the Bluetooth Wi-Fi-info request.

Commands are hex: `0019 0400 FF <cmd> <4-hex value>`. Over TCP the first 4 bytes (`00190400`) are dropped.

| cmd | Meaning | Value |
|---|---|---|
| `00` | Grill set temp | Temperature in the grill's units, `1000` = off |
| `01` | Timer | Minutes, `1000` = cancel |
| `02` / `03` | Probe 1 / 2 target | Temperature, `1000` = clear |
| `04` | Flags | 4 characters: power, units, Fan Boost, (unused); `F` = unchanged. `0FFF` = shut down, `F1FF` = °C, `FF1F` = Fan Boost on |
| `06` | Auto Kamado fan | `1000` = AUTO, `00xx` = hex percent; only 0, 5, 20, 40, 60, 80, 100 are accepted |
| `07` | Auto Kamado Hold | Digits A B C E from the status frame; E = 1 holds (fan paused) |

**Status frame** (Bluetooth adds the header words `0019 1000`), as 4-hex-digit words:
grill temp, grill set, timer, probe 1, probe 1 target, probe 2, probe 2 target, then a status word read as **decimal** digits:
power / units (1 = °C) / 0 normal, 1 Fan Boost on, 2 ErP, 3 hopper door or ErF, 4 ErH / door open.
The Auto Kamado adds a fan word (`1xxx` = AUTO) and the A B C E word. `03E8` = probe not plugged in.

**Wi-Fi setup** uses Opulinks "netstrap" packets (LE16 type + LE16 length): scan `0000 0200 01 02`,
connect `0100 len bssid(6) 01 pwlen password`, Wi-Fi info `0600 0000` (the `0x1007` reply contains the IP).

**Auto Kamado damper chart** (measured on the controller): D-1 up to 254°F, D-2 from 255°F, D-3 from 355°F,
D-4 from 455°F, D-5 from 555°F. The ranges are editable in the app.

---

## Version history

- **1.11** Mini graph of the current cook on each grill card; version and update check at the bottom of the main screen;
  the notification lists only the grills in use; cooks shorter than 10 minutes are hidden from the cook log;
  the Gravity 980 door warning reads "Hopper lid or ash door open".
- **1.8** **SmokeSync Legacy** for Android 7.0+ (separate APK and package, `com.grillhub.app.legacy`).
- **1.7** Safety limits on grill temp (200–700°F), probe targets and timer, matching the original apps; install troubleshooting in this README.
- **1.6.2** °F / °C toggle on Smoke Temp & Time.
- **1.6.1** Wood Guide wording.
- **1.6** Cook-log table columns aligned and color-matched; per-cook descriptions; reconnecting mid-cook no longer splits a cook into two logs.
- **1.5.2** Bold grill names in the notification (custom layout; Samsung strips formatting from the standard styles).
- **1.5** Reorder grills; damper chart only on the Auto Kamado.
- **1.4** Renamed SmokeSync, new icon.
- **1.3 / 1.3.1** Fan Boost and Fan OVRD labels, damper chart pre-filled, cook-log interval choice, hide a grill from the
  notification, Wood Guide and Smoke Temp & Time. Labels correct while a grill is offline.
- **1.2** Auto Kamado fan steps that the controller accepts.
- **1.1** Hold button, cook log, damper chart, multi-line notification with a Close button, Close app button.
- **1.0** First release (as Grill Hub).
