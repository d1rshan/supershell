<div align="center">

<img src="demo/header.svg" alt="supershell: hold super, everything shows up" width="100%">

<br>

![Hyprland](https://img.shields.io/badge/Hyprland-0.55+-16181D?style=flat-square&logo=hyprland&logoColor=F5F5F7&labelColor=0B0D10)
![Quickshell](https://img.shields.io/badge/Quickshell-0.3+-16181D?style=flat-square&logo=qt&logoColor=F5F5F7&labelColor=0B0D10)
[![License](https://img.shields.io/badge/license-MIT-16181D?style=flat-square&labelColor=0B0D10)](LICENSE)

<a href="demo/supershell.mp4"><img src="demo/preview.webp" alt="supershell demo" width="100%"></a>

<sub><a href="demo/supershell.mp4">watch the full video with sound</a></sub>

<br><br>

[demo](demo/supershell.mp4) &nbsp;·&nbsp; [features](#features) &nbsp;·&nbsp; [install](#install) &nbsp;·&nbsp; [keybinds](#keybinds) &nbsp;·&nbsp; [layout](#layout)

</div>

---

No bar, no dock, no tray. The screen belongs to your windows until you ask for more.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#16181D','primaryTextColor':'#F5F5F7','primaryBorderColor':'#5E5F63','lineColor':'#8A8C91','edgeLabelBackground':'#0B0D10','tertiaryTextColor':'#F5F5F7'}}}%%
stateDiagram-v2
    direction LR
    hidden --> peek: hold Super
    peek --> hidden: release
    peek --> latch: Super + key
    latch --> hidden: Esc / click outside
```

## features

| | |
| --- | --- |
| **Super overlay** | Glass tiles on the focused monitor: clock, toggles, workspaces, battery, notifications |
| **Launcher + clipboard** | Apps ranked by use, and searchable clipboard history with image thumbnails |
| **Wi-Fi + Bluetooth** | Connect from the overlay, plus Do Not Disturb and caffeine toggles |
| **Live wallpapers** | Images, GIFs and videos from a wallpaper wheel; video pauses when windows cover the desktop |
| **Lock screen** | The overlay morphs into it, over your wallpaper |
| **Screen recording** | Full monitor or region, with an on-screen indicator |
| **Taildrop** | Drag files onto a device to send them over Tailscale |
| **AirPods battery** | Left, right and case levels through librepods |

One fixed, dark, monochrome palette. Set in **Inter** and **Geist Mono**.

## install

> [!WARNING]
> **The lock screen only takes a 4-character password.** It submits as soon as you type the 4th character, and checks it against your login password. If yours is longer, you won't be able to unlock. Before installing, set `pinLength` in `quickshell/lock/Lock.qml` to your password's length.

**1. Get the dependencies**

```text
hyprland (0.55+)  quickshell (0.3+)  hypridle  mpvpaper  mpv  socat
wl-clipboard  cliphist  playerctl  wireplumber  brightnessctl  networkmanager
bluez  qt6-multimedia  python  jq  imagemagick  ffmpeg
Inter  Geist Mono  Bibata cursor
```

| Optional | For |
| --- | --- |
| `hyprshot` | region screenshots |
| `hyprpicker` | colour picker |
| `gpu-screen-recorder`, `slurp` | screen recording |
| `tailscale` | Taildrop |
| `librepods` | AirPods battery |

**2. Clone and link**

```sh
git clone https://github.com/d1rshan/supershell ~/supershell
cd ~/supershell && ./install.sh
```

`install.sh` symlinks `hypr/` and `quickshell/` into `~/.config`. Existing folders are renamed to `*.bak-<timestamp>`, not deleted. Keep the clone where it is, since the links point to it.

**3. Allow the Super key to be read**

```sh
sudo usermod -aG input $USER   # then log out and back in
```

> [!NOTE]
> Members of the `input` group can read every keystroke, so any program running as you can too.

**4. Add wallpapers** to `~/Pictures/Walls`, then log into Hyprland.

## keybinds

<kbd>Super</kbd> drives the overlay. Window and app binds live on **Left Alt**, so Right Alt stays a normal Alt.

### overlay

| Keys | Action |
| --- | --- |
| hold <kbd>Super</kbd> | peek |
| <kbd>Super</kbd> + <kbd>R</kbd> / <kbd>V</kbd> / <kbd>N</kbd> | launcher / clipboard / notifications |
| <kbd>Super</kbd> + <kbd>W</kbd> / <kbd>B</kbd> | Wi-Fi / Bluetooth panel |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>W</kbd> / <kbd>B</kbd> | toggle Wi-Fi / Bluetooth |
| <kbd>Super</kbd> + <kbd>M</kbd> / <kbd>C</kbd> | Do Not Disturb / caffeine |
| <kbd>Super</kbd> + <kbd>Y</kbd> | wallpaper wheel |
| <kbd>Super</kbd> + <kbd>L</kbd> | lock |

### windows and apps

| Keys | Action |
| --- | --- |
| <kbd>Alt</kbd> + <kbd>Return</kbd> / <kbd>E</kbd> | terminal / files |
| <kbd>Alt</kbd> + <kbd>Q</kbd> | close |
| <kbd>Alt</kbd> + <kbd>T</kbd> | float |
| <kbd>Alt</kbd> + <kbd>F</kbd> / <kbd>Shift</kbd> + <kbd>F</kbd> | maximize / fullscreen |
| <kbd>Alt</kbd> + <kbd>H J K L</kbd> | focus |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>H J K L</kbd> | swap |
| <kbd>Alt</kbd> + <kbd>Ctrl</kbd> + <kbd>H J K L</kbd> | resize |
| <kbd>Alt</kbd> + left / right drag | move / resize |

### workspaces and capture

| Keys | Action |
| --- | --- |
| <kbd>Super</kbd> + <kbd>1</kbd>–<kbd>0</kbd> | switch workspace |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>1</kbd>–<kbd>0</kbd> | move window there |
| <kbd>Alt</kbd> + <kbd>Space</kbd> | scratchpad |
| 3-finger swipe | switch workspace |
| <kbd>Alt</kbd> + <kbd>S</kbd> | region screenshot to clipboard |
| <kbd>Alt</kbd> + <kbd>P</kbd> | colour picker |
| <kbd>Alt</kbd> + <kbd>R</kbd> / <kbd>Shift</kbd> + <kbd>R</kbd> | record monitor / region |

Idle: locks at 5 min, screen off at 10, suspend at 15.

## make it yours

| Change | Where |
| --- | --- |
| Terminal and file manager (`kitty`, `thunar`) | `hypr/hyprland.lua`, `quickshell/services/Apps.qml` |
| Monitor layout | `~/.config/hypr/monitors.lua` (git-ignored) |
| Colours, fonts, motion | `quickshell/theme/Theme.qml` |
| Idle timeouts | `hypr/hypridle.conf` |

## layout

```text
supershell
├── demo/            video, preview and header
├── hypr/            Hyprland, hypridle, keymap
├── quickshell/
│   ├── overlay/     the Super overlay
│   ├── lock/        session lock + morph
│   ├── popups/      toasts, OSD, recording pill
│   ├── wallpaper/   wallpaper wheel
│   ├── services/    system state and backends
│   ├── components/  shared UI pieces
│   ├── theme/       design tokens
│   └── scripts/     helper processes
└── install.sh
```

---

<div align="center">

[MIT](LICENSE) © d1rshan

</div>
