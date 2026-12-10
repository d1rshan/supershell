# supershell

Barless Hyprland + Quickshell rice. Hold **Super**, everything shows up. Let go, it's gone.

<!-- screenshots/overlay.png -->

## Dependencies

`hyprland` (0.55+) · `quickshell` (0.3+) · `hypridle` · `mpvpaper` · `mpv` · `socat` · `wl-clipboard` · `cliphist` · `playerctl` · `wireplumber` · `brightnessctl` · `networkmanager` · `bluez` · `qt6-multimedia` · `python` · `jq` · `imagemagick` · `ffmpeg` · Inter · Geist Mono · Bibata cursor

Default apps are `kitty` and `thunar`. To use your own, change them in `hypr/hyprland.lua` and `quickshell/services/Apps.qml`.

Optional: `hyprshot` · `hyprpicker` · `gpu-screen-recorder` · `tailscale` · `librepods`

Your user needs to be in the `input` group for the Super overlay:

```sh
sudo usermod -aG input $USER
```

## Install

```sh
git clone https://github.com/d1rshan/supershell ~/supershell
cd ~/supershell && ./install.sh
```

Put wallpapers in `~/Pictures/Walls`.

## Keybinds

Super runs the overlay. Window binds are on Left Alt (Right Alt stays normal).

| Key | Action |
| --- | --- |
| hold `Super` | overlay |
| `Super + R / V / N` | launcher / clipboard / notifications |
| `Super + W / B` | wifi / bluetooth |
| `Super + Y` | wallpapers |
| `Super + L` | lock |
| `Super + 1-0` | workspace |
| `Alt + Return / E` | terminal / files |
| `Alt + Q` | close |
| `Alt + F` | maximize |
| `Alt + H J K L` | focus |
| `Alt + S` | screenshot |
