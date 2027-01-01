# Packages and system files the ThinkPad T14s Gen 3 needs

The 2026-12-20 backup came from an Acer Nitro AN517-54. The machines differ, so
these were added or changed on the new laptop (2026-12-24).

## Added to the package list

The full, current lists are in `packages/`: `pacman-explicit.txt` (install with
`sudo pacman -S --needed - < pacman-explicit.txt`) and
`pacman-foreign-aur-or-local.txt` (AUR and locally built packages, install with `yay`).

| Package | Why |
|---|---|
| `sof-firmware` | Intel "Alder Lake P" audio needs Sound Open Firmware. Without it there is no sound card at all, only PipeWire's Dummy Output. |
| `bluez-utils` | `bluetoothctl`. `bluez` (the daemon) was installed but not the CLI tools. |
| `noctalia-greeter` | Login screen, from Arch `extra`. Replaces `greetd-tuigreet` (which stays installed as a fallback). |
| `grub-theme-minegrub-world-selection-git` | Boot menu theme (AUR). Installs `/boot/grub/themes/minegrub-world-selection/`. |
| `avahi-dinit` | The dinit service for Avahi (mDNS discovery). **lan-mouse needs it**: without it the machine neither announces itself nor sees other lan-mouse instances. Enabled at boot. |
| `wlr-randr` | Reads and sets monitor modes from the command line. Used to check the 144 Hz setting of the AOC monitor. |

## Removed from the old list

`nvidia-580xx-dkms`, `nvidia-580xx-utils`, `lib32-nvidia-580xx-utils`,
`linux-headers`: this laptop has only Intel Iris Xe graphics.
`dotnet-sdk-9.0`, `aspnet-runtime-9.0`: not wanted; they also left the repositories.

## Files under `system/`

| File | Install to | Notes |
|---|---|---|
| `usr/local/bin/start-mango` | `/usr/local/bin/start-mango` | Session command. The NVIDIA render-device selection was removed. |
| `var/lib/noctalia-greeter/greeter.toml` | `/var/lib/noctalia-greeter/` | Owner `greeter:greeter`, mode 0640. Only user, session, clock and keyboard. Appearance is deliberately absent: it is managed by Noctalia Shell's **Sync Now**, which writes `sync.toml`. Anything appearance-related in this file would override the sync. |
| `usr/local/share/wayland-sessions/mango-start.desktop` | same path | Registers "Mango (session services)" for display managers, running `start-mango`. The stock `mango.desktop` runs the compositor alone, with no session bus and no user services (no sound). |
| `usr/local/bin/noctalia-greeter-session-logged` | same path | Greeter session wrapper that logs to a file, since there is no syslog daemon. |
| `etc/default/grub` | `/etc/default/grub` | Theme, gfxterm output, and `GRUB_DISABLE_BOOTNEXT=true` so the firmware's own boot options stay out of the menu. |
| `usr/local/bin/grub-theme-patches` | same path | Re-applies the theme's two icon patches to `/etc/grub.d/` and regenerates `grub.cfg`. Run after a GRUB package upgrade. |
| `etc/udev/rules.d/59-vial.rules` | `/etc/udev/rules.d/` | Gives your user access to keyboards with Vial firmware, so the Vial app can configure them. Official rule from get.vial.today. Typing does not depend on it. |
| `etc/udev/rules.d/70-yubikey-ccid.rules`, `70-yubikey-user.rules` | `/etc/udev/rules.d/` | Access to the YubiKey for GnuPG (USB) and for FIDO/WebAuthn (hidraw). |
| `etc/udev/rules.d/99-usb-serial.rules` | `/etc/udev/rules.d/` | `ttyUSB*` devices readable by group `uucp`. |
| `etc/udev/rules.d/60-battery-charge-threshold.rules` | `/etc/udev/rules.d/` | Calls `battery-charge-threshold` at boot and on power events. See "Battery charge limit". |
| `etc/udev/rules.d/60-lan-mouse-uinput.rules` | `/etc/udev/rules.d/` | Gives the logged-in user access to `/dev/uinput`, which lan-mouse's `uinput` backend needs. Upstream's own rule. |
| `usr/local/bin/battery-charge-threshold` | same path | Writes the 80% charge limit if it is missing. See "Battery charge limit". |
| `etc/localtime` | `/etc/localtime` | Symlink to the zone file. **Without it the whole system runs on UTC**: terminals, logs, file times and browsers show the time three hours ahead, and only Noctalia looks right because it has its own timezone setting. Restore with `cp -a` (it is a symlink). |
| `etc/greetd/config.toml` | `/etc/greetd/` | Runs the greeter. |
| `etc/pam.d/greetd` | `/etc/pam.d/` | Keyring unlock at login plus the elogind session line the greeter needs. |
| `etc/elogind/logind.conf.d/10-lid.conf` | `/etc/elogind/logind.conf.d/` | Closing the lid does nothing, on battery, AC and docked. |

## Greeter state

- State directory `/var/lib/noctalia-greeter`, owned by the `greeter` account (mode 0750).
- Appearance comes from Noctalia Shell: Settings -> Security -> Noctalia Greeter -> **Sync Now**
  (asks for the password once, through Noctalia's polkit agent). It copies the wallpaper,
  palette, font and monitor layout into `sync.toml`. Until the first sync the greeter shows
  its built-in "Noctalia" scheme without a wallpaper.
- Log: `/var/log/noctalia-greeter.log`.

## Getting tuigreet back

```
sudo cp /etc/greetd/config.toml.before-noctalia-greeter /etc/greetd/config.toml
sudo dinitctl restart greetd
```

## Boot menu (GRUB)

Theme: [minegrub-world-sel-theme](https://github.com/Lxtharia/minegrub-world-sel-theme),
installed from the AUR as `grub-theme-minegrub-world-selection-git`.

The menu has three entries: **Artix Linux**, **Advanced options for Artix Linux**
and **UEFI Firmware Settings**. Each shows its own icon. The theme folder
contains an icon for Artix, and icons for the submenu and UEFI entries that the
two patches below enable.

`GRUB_DISABLE_BOOTNEXT=true` removes the seven entries GRUB otherwise lists from
this Lenovo's firmware ("ON-PREMISE", "Other CD", "IDER BOOT CDROM", "ATA HDD",
...). None of them are useful.

Background: the stock `background.png` is 1920x1080 (16:9) and this screen is
1920x1200 (16:10). It was replaced with the theme's own
`assets/background-scaled/background-2560x1600.png` (same 16:10 shape), as the
theme's README suggests. A package upgrade puts the stock 16:9 file back; to
redo it: `sudo curl -o /boot/grub/themes/minegrub-world-selection/background.png
https://raw.githubusercontent.com/Lxtharia/minegrub-world-sel-theme/main/assets/background-scaled/background-2560x1600.png`

### After a GRUB package upgrade

`pacman -Syu` replacing `grub` overwrites `/etc/grub.d/10_linux` and
`/etc/grub.d/30_uefi-firmware`. The two patched lines are lost, and those two
entries show the generic icon instead of theirs. Fix with:

```
sudo grub-theme-patches
```

It re-applies both patches (idempotent) and regenerates `grub.cfg`.

### Without the theme

Delete the `GRUB_THEME` and `GRUB_TERMINAL_OUTPUT` lines from `/etc/default/grub`
and run `sudo grub-mkconfig -o /boot/grub/grub.cfg`.

## Battery charge limit

The battery stops charging at **80%** (`/sys/class/power_supply/BAT0/charge_control_end_threshold`).
The BIOS of this model has no setting for it; it is a register in the embedded controller,
set from the OS.

The controller forgets the value on some events (for example when the charger is unplugged),
so it is re-applied by a udev rule: at boot (udev replays an "add" event for every device) and
whenever a power source reports a change. The rule calls `/usr/local/bin/battery-charge-threshold`,
which writes only if the value differs.

The logic is in a script on purpose: eudev reads `$` in a rule as its own substitution syntax,
so a shell `$(...)` inside `RUN+=` is rejected as an invalid value.

Above the limit the battery shows "Not charging". That is the feature working.

To change the limit, edit `LIMIT` in the script and `80` in the rule's comment, then run
`sudo udevadm trigger --action=change --subsystem-match=power_supply`.
To remove the limit: delete the rule and the script, run
`echo 100 | sudo tee /sys/class/power_supply/BAT0/charge_control_end_threshold`.

## YubiKey PIN without a dialog

Commits sign with one key on the YubiKey, pushes and pulls authenticate with another,
and gpg-agent caches a PIN **per key** and only for a limited time, so it used to ask
for the PIN twice per boot and again after every idle period.

Now there is no PIN dialog at all:

| File (repo) | Lives at | Role |
|---|---|---|
| `home/.gnupg/gpg-agent.conf` | `~/.gnupg/gpg-agent.conf` | Uses `pinentry-yubikey` as its prompt program; keeps a PIN until reboot. |
| `home/.local/bin/pinentry-yubikey` | `~/.local/bin/pinentry-yubikey` | Answers gpg-agent's request for the card's user PIN from `~/.gnupg/card-pin`. Any other prompt (Admin PIN, PUK, new PIN, a key passphrase) goes on to `pinentry-gnome3`. |
| `home/.local/bin/gpg-session-init` | same path | Session hook started by Mango: sets `SSH_AUTH_SOCK` for gpg-agent's ssh support. |
| `~/.gnupg/card-pin` | **not in the repo** | The PIN, mode 600. Create it yourself: `read -rs PIN; printf %s "$PIN" > ~/.gnupg/card-pin; chmod 600 ~/.gnupg/card-pin` |

The request for the card's user PIN is recognised by the prompt `PIN` together with a
description starting `Please unlock the card`, which is what gpg-agent 2.4 sends. If the
agent's language is not English the text differs, and the request falls through to the
real dialog (safe, just a dialog).

A one-dialog-at-login design that stores nothing was tried and does not work: the agent
accepts a handed-over PIN (`PRESET_PASSPHRASE`) but does not use it for card keys.

If a test of this ever hangs: an agent that is waiting on a prompt ignores
`gpgconf --kill`. Kill it by process name (`pkill -9 -x -u thiago gpg-agent`) before
trying again.

## lan-mouse (software KVM)

`lan-mouse` discovers other machines with mDNS, which on Artix needs the Avahi service from the
separate `avahi-dinit` package, enabled and started (`dinitctl enable avahi-daemon`,
`dinitctl start avahi-daemon`). lan-mouse only registers with Avahi when it starts, so restart
it after starting Avahi. Without this the other machine never sees this one.

On Mango it picks the `wlroots` emulation backend and `layer-shell` capture by itself; the warning
about the input-capture portal being unavailable is expected. Pairs are stored as fingerprints
under `[authorized_fingerprints]` in `~/.config/lan-mouse/config.toml`.

**Version and input backend:** Arch's `extra` ships 0.11.0, and even upstream's v0.12.0
release lacks the backend this machine needs. Symptom: when controlled from the desktop,
plain keys reached the laptop but **Super+anything never triggered Mango's own bindings**,
because keys sent through the wlroots virtual-keyboard path don't reach compositor bindings
(upstream PR #577 describes it). The fix is the `uinput` emulation backend, which creates a
kernel-level virtual keyboard that Mango treats like real hardware. It exists only on
upstream's `main`.

So this machine runs a local build of `main`: `lan-mouse 0.12.0.r55.gdf48bce-1`, 55 commits
after v0.12.0, made with Arch's own package recipe pinned to that commit
(`local-packages/lan-mouse-main/PKGBUILD`). Build with `makepkg -s --nocheck` and
`sudo pacman -U lan-mouse-*.pkg.tar.zst` (needs `rust`). `local-packages/lan-mouse-0.12.0/`
is the plain v0.12.0 recipe, kept for a rollback. Once Arch ships a release that includes the
uinput backend, `yay -Syu` takes over.

The backend is chosen in `~/.config/lan-mouse/config.toml` (top-level
`emulation_backend = "uinput"`; a top-level key has to sit above the first `[section]`).
It needs write access to `/dev/uinput`, granted to the logged-in user by
`etc/udev/rules.d/60-lan-mouse-uinput.rules` (upstream's own rule). The virtual device is
created the first time a client connects, so nothing shows up until the mouse is moved
onto this machine. Until a newer release exists, `pacman -Qm` lists lan-mouse as foreign.
