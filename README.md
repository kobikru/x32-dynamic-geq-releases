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

## Trial & Offline Licensing

- **14-Day Full-Featured Free Trial:** Starts automatically on first launch with zero registration or internet connection required.
- **Free Extended Beta Keys:** Beta testers who submit rig feedback can receive a free extended license key (`DYNGEQ-...`).
  1. Click the **TRIAL** badge in the top header bar to open the **License & Trial Activation** window.
  2. Click **Copy ID** to copy your **Device ID** (`XXXX-XXXX-XXXX`) and send it with your feedback.
  3. Paste the `DYNGEQ-...` license key you receive back into the modal and click **Activate**.
- **100% Offline & Live-Gig Safe:** License verification uses offline Ed25519 cryptography — no internet connection is ever required at venues, and an expiring trial will never interrupt or disconnect an active live mixer session mid-show.

---

## Supported Hardware

Supported **exclusively** on:
- **Behringer X32 / Midas M32** series (UDP port `10023`, `FX 1–8`)
- **Behringer X-Air / Midas M-Air** — **X18, XR18, MR18** (UDP port `10024`, `FX 1–4`)

### Built-In Hardware Safety
- **FX Slot Safety Guard:** Automatically verifies the selected FX slot contains a **Dual Graphic EQ** before transmitting any fader OSC commands.
- **UDP Flood Protection:** `75ms` per-band rate limiter + quantization hysteresis to protect console responsiveness.
- **Fail-Safe Fader Restoration:** Automatically restores all 31 GEQ faders to your static baseline curve on **Bypass**, **Disconnect**, **FX Slot Change**, or **App Exit**.
