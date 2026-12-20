# Mario Kart Wii (CTGP-R + Wiimmfi) on eero Wi-Fi 6E — Troubleshooting & Working Setup Guide

If you're trying to play **Mario Kart Wii** online through **CTGP-R** and **Wiimmfi** on a modern **eero Wi-Fi 6E** router (tested on **Wii System Menu 4.3U** + **Sonic Fiber** ISP) and running into errors **`71010`**, **`61010`**, **`52131`**, or **`20100`**, this is the exact sequence that resolved every error and got online play working reliably on regular home Wi-Fi.

---

## Symptoms & What Each Error Meant

| Error Code | Cause in This Setup |
| --- | --- |
| **`71010`** | Old pre-2014 Mario Kart Wii license with legacy Nintendo WFC friend list data, or GPCM server communication drop. |
| **`61010`** | GPCM login/auth communication failure (TCP port `29900`) — happened on an older ~1-year-old license and on eero before network tweaks. |
| **`52131` / `20100`** | Wii associated with Wi-Fi and got a local IP, but failed the internet/DNS connection test (e.g., during eero reboot or DNS hiccup). |

---

## Step-by-Step Working Setup

### 1. Prepare the SD Card & Update CTGP-R
- Use a full-size **32 GB SDHC** card formatted **`FAT32`** with **`MBR`** partition scheme.
- Install stock **CTGP-R** and apply all current manual `.dif` updates (verified up to **`v1.03.1196-2`**) while preserving `boot.elf` if launching via LetterBomb/Homebrew.
- Launch CTGP-R on the Wii and let it finish applying updates before going online.

### 2. Initialize a Brand-New Mario Kart Wii License (Fixes `71010` / Stale `61010`)
- Old licenses (especially pre-2014 Nintendo WFC saves, or even older unused licenses) can throw `71010` or `61010`.
- Create a **brand-new blank license** in Mario Kart Wii.
- **Helpful isolation & initialization step:** Connect the Wii to a **mobile hotspot** (e.g., iPhone Personal Hotspot) with the brand-new license and play one online match.
  - This confirms the Wii, CTGP-R install, and Wiimmfi servers are all working cleanly (ruling out console/SD issues) and initializes the new license on Wiimmfi.

### 3. Connect the Wii to Regular eero Wi-Fi via Manual Setup
- In **Wii Settings → Internet → Connection Settings**, choose **Wireless Connection → Manual Setup** and type your eero SSID and Wi-Fi password manually (if the Wii doesn't see the 2.4 GHz network cleanly in automatic search).
- Set:
  - **Auto-Obtain IP Address:** `Yes`
  - **Auto-Obtain DNS:** `No`
    - **Primary DNS:** `1.1.1.1`
    - **Secondary DNS:** `8.8.8.8`
    - *(Do **not** enter a custom Wiimmfi patcher DNS when using CTGP-R — CTGP-R patches Wiimmfi automatically.)*
- Save and run the **Connection Test** (fixes `52131` / `20100`).

### 4. Configure eero App Settings
Open the **eero app → Settings → Advanced networking** (called **Network settings** on some versions):

1. **UPnP:** `On`
2. **DNS → Local DNS caching:** `Off`
3. **IPv6:** `Off` *(tapping Save will reboot the eero network for ~1–2 minutes)*
4. *(If you have a paid **eero Plus** subscription)*: under **Security & privacy → Network Controls**, disable **Advanced Security / Ad Blocking** or allow `wiimmfi.de`.
5. *(Optional, if still seeing NAT/matchmaking issues)*:
   - Under **DHCP & NAT → NAT Mode**, confirm it is set to **Direct (default)**, not Randomized.
   - Turn **Client steering** `Off`.
   - Under **Reservations & port forwarding**, reserve your Wii's MAC address and forward **TCP `29900-29901`** and **UDP `1024-65535`**.

### 5. Reconnect & Play
- Wait for the eero reboot to finish (solid white LED).
- Switch the Wii back to your regular eero Wi-Fi connection, launch **CTGP-R**, pick your **new license**, and connect to **Nintendo WFC (Wiimmfi)**.

---

## Quick Note on ISPs
- **Sonic Fiber** does not block ports, does not use CGNAT, and does not run an ISP-level security filter — so any `61010` on Sonic + eero is local to the router/license.
- If you are on **AT&T**, **Xfinity**, or **Spectrum**, their built-in ISP security filters (**AT&T ActiveArmor**, **Xfinity Advanced Security**, **Spectrum Security Shield**) are also known to block Wiimmfi's GPCM port (`29900`) and may need to be disabled in your ISP's app.

## Fallback Options If eero Wi-Fi Still Won't Cooperate
- **Mobile Hotspot:** Mario Kart Wii uses very little bandwidth (~20–30 MB/hour).
- **Wii USB-to-Ethernet LAN Adapter:** Wires the Wii directly into an eero Ethernet port, bypassing the Wii's 2006 802.11b/g Wi-Fi chip completely.
- **eero Support:** Ask eero support to enable Legacy / Compatibility Mode if older 802.11b/g Wi-Fi devices struggle to associate.
