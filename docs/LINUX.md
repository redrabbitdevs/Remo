# Linux

The Linux app is the same Electron shell as the Windows app (`apps/desktop`), built for x64 and
arm64 (Raspberry Pi 4/5, ARM laptops).

| Package | For | Install |
|---|---|---|
| `Remo-<version>-linux-amd64.deb` / `-arm64.deb` | Ubuntu, Debian, Mint, Pop!_OS, Raspberry Pi OS | `sudo apt install ./Remo-<version>-linux-amd64.deb` |
| `Remo-<version>-linux-x86_64.rpm` | Fedora, RHEL, openSUSE | `sudo dnf install ./Remo-<version>-linux-x86_64.rpm` |
| `Remo-<version>-linux-x86_64.AppImage` / `-arm64.AppImage` | any distribution | `chmod +x Remo-*.AppImage && ./Remo-*.AppImage` |

The `.deb` is recommended on Ubuntu 24.04 and newer: it installs an AppArmor profile that
Electron's sandbox needs there. If an AppImage refuses to start on those systems with a sandbox
error, either use the `.deb`, or start it with `--no-sandbox`.

After installing, start **Remo** from the application menu or run `remo`.

## Discovery and firewalls

Discovery sends a UDP broadcast to port 30050 and adapters reply to **UDP port 30000**. With a
firewall enabled, allow that port, for example:

```bash
sudo ufw allow 30000/udp                                   # Ubuntu / ufw
sudo firewall-cmd --permanent --add-port=30000/udp && sudo firewall-cmd --reload   # Fedora / firewalld
```

Adding a unit by IP address works without this.

## Tray and start at login

Remo keeps running in the system tray when its window is closed (Quit from the tray menu). GNOME
needs the "AppIndicator and KStatusNotifierItem Support" extension to show tray icons.
Settings → Start at login writes `~/.config/autostart/remo.desktop`.

## Building

```bash
sudo apt install rpm          # only needed for the .rpm
npm ci && npm run dist:linux  # apps/desktop/release/*.AppImage, *.deb, *.rpm
```
