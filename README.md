# Two-Room Home Automation — Setup Guide

## What you're building
- 2x ESP32 boards (one per room), each driving a 4-channel relay module
- Both connect to your existing home WiFi router
- **Local control**: phones on the same WiFi talk directly to each ESP32 — works even with the internet down
- **Remote control**: when you're away, the app and ESP32s talk through a shared MQTT relay over the internet — no router port-forwarding needed
- **The app**: an installable web app (PWA). Open it once in Chrome/Safari → "Add to Home Screen" → it behaves like a normal app icon, and installs the same way on every phone in the house

---

## 1. Hardware per room
- 1x ESP32 dev board
- 1x 4-channel relay module (most are **active-LOW** — the firmware assumes this; flip one setting if yours isn't)
- Appliances wired through the relay's NO/COM terminals

**Wiring (default pin map, edit in the .ino if you want different pins):**

| Appliance | Relay GPIO | Wall switch GPIO | Room 1 default | Room 2 default |
|---|---|---|---|---|
| 1 | 16 | 4  | Light 1 | Light 1 |
| 2 | 17 | 5  | Light 2 | Light 2 |
| 3 | 18 | 13 | Fan | Fan |
| 4 | 19 | 14 | Socket | AC / Socket |

⚠️ Mains wiring safety: relay modules switch live mains voltage. If you're not confident with mains wiring, get a qualified electrician to do the appliance-side connections and the switchboard rewiring below. The ESP32/relay logic side (including the rewired switches) is low voltage and safe.

### Keeping your existing switchboard working

Your current wall switches are wired **in series with mains** — the switch itself carries live current straight to the bulb/fan. That has to change, otherwise the switch and the relay will fight each other (e.g. app says ON, but the wall switch is physically OFF and cuts power anyway).

**New wiring, per appliance:**
1. **Appliance power now comes only from the relay.** Run line/live through the relay's `COM`/`NO` terminals to the appliance, exactly as in the relay wiring diagrams you'll find with your relay module.
2. **Disconnect the old switch from the mains path entirely.** It no longer touches line voltage.
3. **Reuse the same physical switch as a low-voltage sensor:**
   - One switch terminal → ESP32 `GND`
   - Other switch terminal → the appliance's `switchPin` from the table above (e.g. GPIO 4 for Light 1)
   - Nothing else needed — the firmware uses the ESP32's internal pull-up resistor, so no extra resistor is required.
4. Flipping the switch (either direction) now sends a "toggle" signal to the ESP32, which switches the relay and updates the app instantly — same as tapping it in the app.

This is the same technique commercial retrofit WiFi switches (Sonoff, etc.) use to keep your existing switchboard working seamlessly alongside app/remote control.

One behavior to know: the switch is now a **trigger**, not a position indicator — flipping it always toggles, regardless of which way it points. If you turn a light off from the app while the switch was physically "up," the switch will still read as "up," and the next flip (to "down") will turn it back on. In practice this feels completely normal — it works exactly like a light switch — it just doesn't track a strict up=on/down=off mapping once the app has been used independently.

---

## 2. Flash the ESP32 firmware
1. Install **Arduino IDE** → add ESP32 board support (Boards Manager → search "esp32" → install).
2. Install two libraries via Library Manager: **PubSubClient**, **ArduinoJson**.
3. Open `esp32-firmware/Room1_ESP32/Room1_ESP32.ino`.
4. Edit the `USER SETTINGS` block at the top:
   - `WIFI_SSID` / `WIFI_PASSWORD` — your router's credentials
   - `HOME_SECRET` — change this to your own random string (keep it private — it's what stops strangers on the public MQTT broker from finding your topic). **Use the exact same value in Room2's firmware and in the app's settings.**
   - Appliance names, if you want to rename them
5. Select your board + port, upload.
6. Repeat for `Room2_ESP32.ino` (already set to `room2` / different mDNS name).
7. Open Serial Monitor (115200 baud) to confirm it connects to WiFi and prints its local IP.

---

## 3. Install the app on each phone
1. Host the `smart-home-app` folder somewhere with HTTPS — easiest free option is **GitHub Pages**:
   - Create a GitHub repo, upload the contents of `smart-home-app/`, enable Pages in repo Settings.
   - You'll get a URL like `https://yourname.github.io/home-control/`.
2. Open that URL in Chrome (Android) or Safari (iPhone) on each phone.
3. Tap the browser menu → **Add to Home Screen** (Android may show an automatic "Install app" prompt). It now behaves like a real installed app.
4. Open the app → tap **Device settings** at the bottom → enter:
   - Room 1 / Room 2 local address: `room1.local` / `room2.local` (or the fixed IP shown in Serial Monitor if `.local` doesn't resolve on your phone)
   - Home secret: the same string you set in the firmware
   - MQTT broker: leave as `broker.hivemq.com` unless you set up your own

Do this once per phone — settings are saved on that phone.

---

## 4. One browser setting you'll likely need (important)
Because the app is loaded over **HTTPS** (required for it to be installable) but talks to your ESP32 over plain **HTTP** on your local network, Chrome may block that as "insecure content" the first time.

Fix: open the installed app → tap the 🔒/ⓘ icon in the address bar → **Site settings** → **Insecure content** → **Allow**. Reload the app. This is a one-time setting per phone.

(This step isn't needed for remote/MQTT control — only for local-network control — since that goes through secure WebSockets.)

---

## 5. How it behaves day-to-day
- **At home, WiFi up, internet down**: app talks straight to each ESP32's local IP — lights/fans still work.
- **At home, everything up**: same, just faster than going out to the internet and back.
- **Away from home, with internet**: app publishes commands over MQTT; your ESP32s (also online) receive them and switch relays, then publish status back so the app updates.
- **Multiple phones**: every phone independently talks to the same ESP32s / broker, so no phone acts as a "hub" — turning something on from one phone updates the others within a few seconds via the status poll/subscription.

---

## 6. Security note (please read)
`broker.hivemq.com` is a free **public** broker — convenient, no signup, but not private. `HOME_SECRET` gives you obscurity (nobody can guess your exact topic), not real authentication. For a guest room switch, that's usually fine. If you'd rather have real security:
- Sign up for a free **HiveMQ Cloud** (or similar) account, which gives you an authenticated, private broker
- Swap `MQTT_BROKER` in both `.ino` files and `mqttBroker` in the app settings to your cloud broker's hostname, and add username/password to the `mqtt.connect(...)` call in the firmware (I can add this for you if you want the private version)

---

## Customizing
- **More/fewer appliances per room**: edit the `appliances[]` array in the `.ino` file and the matching array in `ROOMS` inside `index.html` — keep the `id` order matching the array index.
- **Active-high relay module**: set `RELAY_ACTIVE_LOW = false` in the firmware.
- **Room names**: edit `ROOMS.room1.label` / `room2.label` in `index.html`.
