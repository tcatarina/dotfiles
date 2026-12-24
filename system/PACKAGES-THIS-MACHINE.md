# Packages and system files the ThinkPad T14s Gen 3 needs

The 2026-12-20 backup came from an Acer Nitro AN517-54. The machines differ, so
these were added or changed on the new laptop (2026-12-24).

## Added to the package list

| Package | Why |
|---|---|
| `sof-firmware` | Intel "Alder Lake P" audio needs Sound Open Firmware. Without it there is no sound card at all, only PipeWire's Dummy Output. |
| `bluez-utils` | `bluetoothctl`. `bluez` (the daemon) was installed but not the CLI tools. |
| `noctalia-greeter` | Login screen, from Arch `extra`. Replaces `greetd-tuigreet` (which stays installed as a fallback). |
| `polkit` | Already present; used by the greeter's optional appearance sync. |

## Removed from the old list

`nvidia-580xx-dkms`, `nvidia-580xx-utils`, `lib32-nvidia-580xx-utils`,
`linux-headers`: this laptop has only Intel Iris Xe graphics.
`dotnet-sdk-9.0`, `aspnet-runtime-9.0`: not wanted; they also left the repositories.

## Files under `system/`

| File | Install to | Notes |
|---|---|---|
| `usr/local/bin/start-mango` | `/usr/local/bin/start-mango` | Session command. The NVIDIA render-device selection was removed. |
| `usr/local/share/wayland-sessions/mango-start.desktop` | same path | Registers "Mango (session services)" for display managers, running `start-mango`. The stock `mango.desktop` runs the compositor alone, with no session bus and no user services (no sound). |
| `usr/local/bin/noctalia-greeter-session-logged` | same path | Greeter session wrapper that logs to a file, since there is no syslog daemon. |
| `etc/greetd/config.toml` | `/etc/greetd/` | Runs the greeter. |
| `etc/pam.d/greetd` | `/etc/pam.d/` | Keyring unlock at login plus the elogind session line the greeter needs. |
| `var/lib/noctalia-greeter/greeter.toml` | `/var/lib/noctalia-greeter/` | Owner `greeter:greeter`, mode 0640. Default user, session, palette, wallpaper path. |
| `etc/elogind/logind.conf.d/10-lid.conf` | `/etc/elogind/logind.conf.d/` | Closing the lid does nothing, on battery, AC and docked. |

## Greeter state

- State directory `/var/lib/noctalia-greeter`, owned by the `greeter` account (mode 0750).
- The wallpaper is a copy of `~/Pictures/Wallpapers/nixos-wallpaper.png` at
  `/var/lib/noctalia-greeter/wallpaper.png` (the greeter cannot read the home directory).
- Log: `/var/log/noctalia-greeter.log`.

## Getting tuigreet back

```
sudo cp /etc/greetd/config.toml.before-noctalia-greeter /etc/greetd/config.toml
sudo dinitctl restart greetd
```
