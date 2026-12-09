<html><head></head><body><p>This guide takes you from a <strong>fresh install of Fedora 45</strong> to playing Easy Anti-Cheat games (like Fortnite) with fairgame. Allow about <strong>30–45 minutes</strong>, most of it waiting for downloads.</p>
<blockquote>
<p><strong>Read Step 10 before you start.</strong> After the first reboot a blue screen appears for only a few seconds, and you need to be at the PC to deal with it.</p>
</blockquote>
<hr>
<h2>What you need</h2>
<ul>
<li><strong>Fedora 45</strong> (Workstation or KDE), installed with the default settings. The default Btrfs layout is what lets fairgame take snapshots before updates.</li>
<li><strong>A wired or stable internet connection.</strong> The setup downloads a few gigabytes.</li>
<li><strong>A graphics card that's supported:</strong>
<ul>
<li>AMD and Intel: any card Fedora supports.</li>
<li>NVIDIA: GTX 900 series or newer. RTX cards and GTX 16 series use NVIDIA's open driver. GTX 900 and GTX 10 series use the closed 580-series driver. Cards older than the GTX 900 series can't be used with Easy Anti-Cheat.</li>
</ul>
</li>
<li><strong>About 10 minutes in your PC's firmware settings</strong> (often called the BIOS). Step 1 covers this.</li>
</ul>
<hr>
<h2>Step 1 — Check your firmware settings (recommended first)</h2>
<p>Easy Anti-Cheat needs three firmware features. Turning them on now saves a trip into the firmware later. Restart, then press the firmware key while the PC starts (usually <strong>Del</strong>, <strong>F2</strong> or <strong>F12</strong>). The names vary by manufacturer:</p>

Setting | What it's usually called
-- | --
Secure Boot | Secure Boot → Enabled, with Standard / Windows UEFI keys
TPM 2.0 | AMD: fTPM · Intel: PTT or Intel Platform Trust Technology
IOMMU | AMD: IOMMU or AMD-Vi · Intel: VT-d


<p>Still stuck? <a href="https://github.com/Fate101/Fairgame/issues">Open an issue</a> and include the output of <code>fairgame check</code>.</p></body></html>This guide takes you from a **fresh install of Fedora 45** to playing Easy Anti-Cheat games (like Fortnite) with fairgame. Allow about **30–45 minutes**, most of it waiting for downloads.

> **Read Step 10 before you start.** After the first reboot a blue screen appears for only a few seconds, and you need to be at the PC to deal with it.

---

## What you need

- **Fedora 45** (Workstation or KDE), installed with the default settings. The default Btrfs layout is what lets fairgame take snapshots before updates.
- **A wired or stable internet connection.** The setup downloads a few gigabytes.
- **A graphics card that's supported:**
  - AMD and Intel: any card Fedora supports.
  - NVIDIA: GTX 900 series or newer. RTX cards and GTX 16 series use NVIDIA's open driver. GTX 900 and GTX 10 series use the closed 580-series driver. Cards older than the GTX 900 series can't be used with Easy Anti-Cheat.
- **About 10 minutes in your PC's firmware settings** (often called the BIOS). Step 1 covers this.

---

## Step 1 — Check your firmware settings (recommended first)

Easy Anti-Cheat needs three firmware features. Turning them on now saves a trip into the firmware later. Restart, then press the firmware key while the PC starts (usually **Del**, **F2** or **F12**). The names vary by manufacturer:

| Setting | What it's usually called |
|---|---|
| **Secure Boot** | Secure Boot → *Enabled*, with *Standard* / *Windows UEFI* keys |
| **TPM 2.0** | AMD: *fTPM* · Intel: *PTT* or *Intel Platform Trust Technology* |
| **IOMMU** | AMD: *IOMMU* or *AMD-Vi* · Intel: *VT-d* |

Save and exit.

⚠️ **Don't** clear the TPM or reset or delete the Secure Boot keys. You only need to turn these settings *on*.

> Most PCs that shipped with Windows 11 already have all three on. If you're not sure, skip this step: fairgame checks all three in Step 4 and tells you if any are off.

---

## Step 2 — Download the Epic Games Launcher (optional)

If you play Epic games, download the **Epic Games Launcher AppImage** from the Epic website now and leave it in your **Downloads** folder. fairgame finds it there during setup and adds it to your app menu, including the link that lets browser sign-in return to the launcher.

You can also do this later. See [[After setup](https://claude.ai/chat/d442d7ae-3960-4873-9d11-617f0ef87303#after-setup-everyday-use)](#after-setup-everyday-use).

---

## Step 3 — Get fairgame and start it

Open a **Terminal** and run:

```bash
sudo dnf install git
git clone https://github.com/Fate101/Fairgame.git
cd Fairgame
./fairgame.sh
```

When asked, type **your normal login password**. fairgame needs admin rights to install drivers, and it asks once.

> Don't have git, or don't want it? On the GitHub page, click **Code → Download ZIP**, extract it, then open a terminal in that folder and run `./fairgame.sh`.

---

## Step 4 — "Before we start": the checks

fairgame first looks at your PC and prints something like this:

```
==> Before we start
  ✔ Secure Boot on
  ✔ TPM 2.0 found
  ✔ IOMMU on
  ✔ Graphics: NVIDIA GeForce RTX 3080
```

A **!** line means a firmware setting from Step 1 is off. **You can still continue.** You'll turn it on at the end, in Step 11.

If your NVIDIA card is too old to be supported, fairgame stops here and says so. Nothing on your system has been changed at that point.

---

## Step 5 — Choose your kernel

The kernel is the core of Linux. Easy Anti-Cheat only accepts kernels signed by organisations it trusts, and both options offered here are signed. The options depend on your graphics card:

**NVIDIA**

| Option | What it is | Pick it if… |
|---|---|---|
| **1) ogc** *(default)* | The OGC gaming kernel, with gaming-focused patches | You want the gaming-tuned option. This is the usual choice. |
| **2) main** | Fedora's own kernel, rebuilt with a signed NVIDIA driver | You'd rather stay close to stock Fedora |

**AMD / Intel**

| Option | What it is | Pick it if… |
|---|---|---|
| **1) fedora** *(default)* | Fedora's own kernel, updated straight from Fedora | You want the simplest setup, with no extra reboot screen |
| **2) ogc** | The OGC gaming kernel | You want the gaming patches or one of the extra drivers in Step 6 |

Type **1** or **2** and press Enter. Pressing Enter on its own picks the default.

You can switch later with `fairgame channel`, so this isn't a permanent decision.

---

## Step 6 — Extra drivers (optional)

*Shown for NVIDIA, and for AMD/Intel if you picked **ogc**.*

These are extra drivers that are signed so Easy Anti-Cheat accepts them:

| Driver | For |
|---|---|
| xone | Xbox controllers over USB and the Xbox Wireless Adapter |
| xpadneo | Xbox controllers over Bluetooth |
| v4l2loopback | Virtual webcam (OBS virtual camera) |
| openrazer | Razer keyboards and mice |
| wl | Older Broadcom Wi-Fi cards |
| zenergy | AMD Ryzen CPU power readings *(OGC only)* |
| nct6687d | Fan and temperature sensors on many MSI boards *(OGC only)* |

Type the numbers you want, separated by spaces (for example `1 2`). To skip them all, type `none` or just press Enter.

> 💡 Don't install these drivers from RPM Fusion or build them yourself. Those builds are signed with a key made on your PC, and Easy Anti-Cheat rejects them. fairgame blocks them for you.

---

## Step 7 — Gaming apps

The suggested apps are already ticked: **Steam**, **Gear Lever** and **GE-Proton**. Press Enter to accept them, or type the numbers you want:

| App | What it does |
|---|---|
| steam | Steam, with Proton for Windows games |
| heroic | Epic, GOG and Amazon games |
| lutris | Battle.net, EA, Ubisoft and other installers |
| bottles | Windows apps and games in managed Wine prefixes |
| protonupqt | Choose Proton/Wine versions per launcher |
| protontricks | Fixes for specific Steam games |
| gearlever | Manages AppImages, such as the Epic Games Launcher |
| ge-proton | Community Proton with extra game fixes, kept up to date |

fairgame installs an app as a normal Fedora package where one exists, and from Flathub otherwise. For Flatpak apps, it also installs Epic's helper that games inside the Flatpak need to reach Easy Anti-Cheat.

---

## Step 8 — Performance tweaks

Again, the suggested tweaks are pre-ticked: **gamemode, mangohud, gamescope, ntsync, shadercache**. Press Enter to accept them.

| Tweak | What it does |
|---|---|
| gamemode | Performance mode while a game runs. In Steam, set the launch options to `gamemoderun %command%` |
| mangohud | FPS and temperature overlay. Launch options: `mangohud %command%`. Toggle it with Right Shift + F12 |
| gamescope | Valve's game compositor, for upscaling, frame limits and HDR |
| ntsync | Faster Windows-style syncing for Wine and GE-Proton |
| shadercache | Bigger shader caches, so there's less stutter from shaders recompiling |
| splitlock | *Off by default.* Helps a few games, but turns off a mild protection |

Every tweak can be undone later with `fairgame tweaks`.

fairgame then shows a summary and asks **Continue?** Type **y**.

---

## Step 9 — Let it work, and make up a password

fairgame now:

1. Updates Fedora and adds RPM Fusion (for codecs and Steam).
2. Downloads the signed kernel and driver and checks their signatures.
3. Installs your apps and tweaks, plus Vulkan, codecs and AppImage support.
4. Adds Easy Anti-Cheat's boot settings, a daily update check, and automatic snapshots.

**If you picked an OGC kernel, or you have NVIDIA,** it pauses partway through with:

```
mokutil will ask for a one-time password (twice). Make one up — it's NOT your login password.
input password:
input password again:
```

Make up a **simple** password (for example `12345678`) and type it twice. Nothing appears on screen while you type, which is normal. **Remember it: you need it in the next step.** The blue screen in Step 10 uses an American keyboard layout, so use only letters and numbers.

> What's this for? It lets your PC trust Universal Blue, the project that signs the OGC kernel and the NVIDIA driver. You approve it once, in Step 10.

When fairgame finishes, it prints **"All set. Last steps:"**.

---

## Step 10 — Reboot and approve the key ⚠️ stay at the PC

*If you have AMD/Intel and picked **fedora**, there's no blue screen. Just reboot and go to Step 11.*

Reboot. **Stay at the PC and watch the screen.**

1. A **blue "MOK management"** screen appears, saying *Press any key to perform MOK management*. It only waits about **10 seconds**, so **press a key straight away.**
2. Choose **Enroll MOK**.
3. Choose **Continue**.
4. At *Enroll the key(s)?*, choose **Yes**.
5. Type the **password you made up** in Step 9, then press Enter.
6. Choose **Reboot**.

**Missed it?** Don't worry, nothing is broken. fairgame shows the boot menu once, so choose a **Fedora** kernel (one *without* `ogc` in its name), log in, run `fairgame update` in a terminal, and reboot again. This time, be ready to press a key.

**Forgot the password?** Run `sudo mokutil --revoke-import`, then `fairgame update --force`, and choose a new one.

---

## Step 11 — Firmware settings (only if Step 4 showed a !)

If anything in Step 4 was off, restart into your firmware settings now and turn it on, as in Step 1. Then boot back into Fedora.

---

## Step 12 — Run the readiness check

Open a terminal and run:

```bash
fairgame check
```

You want a green **✔** on every line. If any line shows a red **✘**, run:

```bash
fairgame check --fix
```

That repairs whatever it can and tells you what's left. A yellow **!** line is advice and won't stop games from working.

---

## Step 13 — Play

- **Steam:** open Steam and sign in. To use GE-Proton for a game, go to the game's **Properties → Compatibility**, tick *Force the use of…*, and choose **GE-Proton**. You may need to restart Steam once after setup before GE-Proton appears.
- **Epic Games Launcher:** open it from your app menu. If you didn't download it in Step 2, see below.
- **The first time you start an Easy Anti-Cheat game**, you may be asked for your password so Easy Anti-Cheat can install its background service. That's expected, so allow it.

---

## After setup: everyday use

| You want to… | Run |
|---|---|
| See everything at a glance, with a menu | `fairgame` |
| Update everything (Fedora, apps, Flatpaks, AppImages, GE-Proton, firmware, kernel) | `fairgame update` |
| Go back to the previous kernel and driver | `fairgame rollback` |
| Check Easy Anti-Cheat readiness | `fairgame check` |
| Add or remove apps | `fairgame apps` |
| Change tweaks | `fairgame tweaks` |
| Install the Epic Games Launcher later | download the AppImage to Downloads, then `fairgame launcher` |
| List or restore system snapshots | `fairgame snapshot` |

**Updates:** fairgame checks once a day and shows a **notification** when updates are ready. It never installs anything on its own. When you see the notification, run `fairgame update`. It takes a snapshot first, then updates everything. Firmware and BIOS updates always ask before installing.

**Use `fairgame update` instead of plain `sudo dnf upgrade`.** Plain dnf is safe, because fairgame's guards stop it from replacing the signed kernel or driver, but it won't bring in a new signed kernel. `fairgame update` does.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Missed the blue screen | Boot a **Fedora** kernel from the menu, run `fairgame update`, and reboot |
| Forgot the MOK password | `sudo mokutil --revoke-import`, then `fairgame update --force` |
| A game says anti-cheat isn't supported, or won't start | `fairgame check`, then `fairgame check --fix` |
| NVIDIA driver not working after a reboot | `fairgame check`. Make sure Secure Boot is **on** and the Universal Blue key is enrolled |
| An update broke something | `fairgame rollback` for the kernel, or `fairgame snapshot` to restore the whole system |
| Epic sign-in in the browser doesn't return to the launcher | `fairgame launcher --own` |

Still stuck? [[Open an issue](https://github.com/Fate101/Fairgame/issues)](https://github.com/Fate101/Fairgame/issues) and include the output of `fairgame check`.