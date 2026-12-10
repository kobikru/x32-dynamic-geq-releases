![X32/X18 Dyn GEQ](assets/banner.jpeg)
# X32 / X18 Dyn GEQ — Beta Releases

Standalone cross-platform desktop application that turns a **Behringer X32 / M32** or **X-Air (X18 / XR18 / MR18)** **Dual Graphic EQ** FX slot into a real-time 31-band **Dynamic Graphic EQ** driven by the console's built-in RTA stream.

---

## Download

Get the latest installers from the **[Releases page](https://github.com/kobikru/x32-dynamic-geq-releases/releases)**:

- **macOS (Apple Silicon & Intel):** `.dmg` (Universal)
- **Windows (64-bit):** `.exe` (NSIS Installer)

---

## First-Launch Notes (Unsigned Beta Builds)

Current beta builds are not yet code-signed with commercial Apple/Microsoft certificates, so your operating system will display a security warning on first launch:

### macOS
1. Open the `.dmg` and drag **X32-X18 Dyn GEQ** into **Applications**.
2. **Right-Click → Open** on the app (or try opening it once, then open **System Settings → Privacy & Security**, scroll down to **Security**, and click **Open Anyway**).
3. If macOS reports the app *"is damaged and can't be opened"* on macOS Sequoia/Sonoma, run once in Terminal after copying to `/Applications`:
   ```bash
   xattr -cr "/Applications/X32-X18 Dyn GEQ.app"
   ```

### Windows
1. Run the downloaded `.exe` installer.
2. On the blue **Windows protected your PC** (SmartScreen) dialog, click **More info** → **Run anyway**.

---

## Free Trial & Beta Tester Keys

- **14-Day Full-Featured Free Trial:** Starts automatically on first launch with zero registration or internet connection required.
- **100% Offline & Live-Gig Safe:** License verification uses offline Ed25519 cryptography — no internet connection is ever required at venues, and an expiring trial will never interrupt or disconnect an active live mixer session mid-show.
- **Free Extended Beta Keys (Capped Quota):** Extended license keys (`DYNGEQ-...`, locked to your machine's `Device ID` `XXXX-XXXX-XXXX` for the beta period) are granted to the first **12 international testers** and **8 testers in Israel** who connect the app to a console and submit rig feedback.

### How to Submit Feedback & Request a Beta Key

1. Open the app, click the **TRIAL** badge in the top header bar, and click **Copy ID** to copy your **Device ID** (`XXXX-XXXX-XXXX`).
2. Send your feedback + `Device ID` via any of the channels below:
   - **GitHub Issues (Recommended):** Open a quick issue at [github.com/kobikru/x32-dynamic-geq-releases/issues/new](https://github.com/kobikru/x32-dynamic-geq-releases/issues/new)
   - **Email:** Send directly to [kobikru@gmail.com](mailto:kobikru@gmail.com)
   - **Direct Message (DM):** Reply or DM on the Facebook group, Reddit thread, or WhatsApp group where you found the post
3. Paste the `DYNGEQ-...` key you receive back into the License window and click **Activate**.

#### Quick Feedback Template
```text
Console model & firmware: (e.g., X32 Rack FW 4.09, M32R, XR18 FW 1.18)
OS: (macOS / Windows)
Connection: (Wired Ethernet / Wi-Fi)
Use case: (FOH, wedges, vocals, etc.)
Device ID: XXXX-XXXX-XXXX
Feedback / notes:
```

---

## Supported Hardware

Supported **exclusively** on:
- **Behringer X32 / Midas M32** series (UDP port `10023`, `FX 1–8`)
- **Behringer X-Air / Midas M-Air** — **X18, XR18, MR18** (UDP port `10024`, `FX 1–4`)

### Built-In Hardware Safety
- **FX Slot Safety Guard:** Automatically verifies the selected FX slot contains a **Dual Graphic EQ** before transmitting any fader OSC commands.
- **UDP Flood Protection:** `75ms` per-band rate limiter + quantization hysteresis to protect console responsiveness.
- **Fail-Safe Fader Restoration:** Automatically restores all 31 GEQ faders to your static baseline curve on **Bypass**, **Disconnect**, **FX Slot Change**, or **App Exit**.
