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
