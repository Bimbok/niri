<div align="center">

# Niri Configuration

Personal [Niri](https://github.com/YaLTeR/niri) scrollable-tiling Wayland compositor configuration replicating a Hyprland Material You setup with Tide Island shell integration.

![Wayland](https://img.shields.io/badge/Display-Wayland-b7c4ff?style=flat-square&labelColor=171821)
![Format](https://img.shields.io/badge/Config-KDL-e3bada?style=flat-square&labelColor=171821)
![Renderer](https://img.shields.io/badge/Renderer-Vulkan-b7c4ff?style=flat-square&labelColor=171821)

[Overview](#overview) | [Palette](#color-palette) | [Installation](#installation) | [Window Rules](#window-and-layer-rules) | [Keybindings](#keybindings) | [Customization](#customization)

---

## Overview

A clean, keyboard-driven configuration built around Niri's native scrolling columns, spring animations, glass-style blur, and Quickshell IPC bindings for Tide Island.

| Area | Configuration |
| :---: | :---: |
| **Layout** | 12px gaps, single-column and overflow centering, `0.5` default column width (`0.33333` / `0.5` / `0.66667` presets) |
| **Decorations** | `prefer-no-csd`, 16px rounded corners, 2px gradient borders, soft drop shadows, left-aligned tab indicators |
| **Blur** | 3 passes, offset `2.0`, noise `0.02`, saturation `1.1` on `kitty`, `kitty-float`, `tide-island`, and `debug-panel` |
| **Animations** | Damped springs for workspaces, scrolling, movement, resize, and overview; expo/quad easing for open, close, and screenshot UI |
| **Input** | US keyboard layout with numlock, touchpad tap-to-click and natural scrolling, focus follows mouse |
| **Displays** | `eDP-1` (`1920x1080@60.001`, scale `1.0`, `x=0 y=0`) and `HDMI-A-1` (`1280x720@60`, scale `0.8`, `x=1920 y=0`) |
| **Autostart** | `awww-daemon`, `hypridle`, and `~/.config/hypr/Scripts/battery_notify.sh` |
| **Screenshots** | Saved to `~/Pictures/Screenshot/Niri/Screenshot-from-%Y-%m-%d %H-%M-%S.png` |

---

## Repository Structure

| File | Description |
| :---: | :---: |
| `config.kdl` | Active Niri configuration with Tide Island include and updated screenshot path |
| `config.kdl.bak` | Previous snapshot of the custom configuration |
| `config.kdl.backup` | Original stock Niri default configuration |

---

## Color Palette

| Role | Value | Notes |
| :---: | :---: | :---: |
| **Background** | `#171821` | Compositor backdrop color |
| **Active Accent (Primary)** | `#b7c4ff` | Border gradient start, active tab indicator |
| **Active Accent (Tertiary)** | `#e3bada` | Border gradient end (45 deg) |
| **Insert Hint** | `#b7c4ff55` | Column drop target indicator |
| **Inactive Border** | `#45464f70` | Semi-transparent outline variant |
| **Inactive Tab** | `#45464f` | Unfocused grouped window tab |
| **Urgent** | `#ffb4ab` | Urgent border and tab indicator |
| **Shadow** | `#00000045` | Active shadow (`#00000030` inactive) |

---

## Dependencies

| Category | Packages / Tools |
| :---: | :---: |
| **Core** | `niri`, `quickshell` with Tide Island at `/usr/share/tide-island` |
| **Session & Wallpaper** | `awww-daemon`, `hypridle`, `xdg-desktop-portal-gtk` |
| **Applications** | `kitty`, `nautilus`, `helium-browser`, `discord`, `localsend`, `fyzenor` |
| **System & Media** | `wpctl`, `brightnessctl`, `playerctl`, `loginctl`, `pavucontrol`, `blueman-manager` |

---

## Installation

Back up any existing configuration, clone the repository into `~/.config/niri`, and validate the file before reloading.

</div>

```bash
mv ~/.config/niri ~/.config/niri.old
git clone https://github.com/Bimbok/niri.git ~/.config/niri
niri validate -c ~/.config/niri/config.kdl
```

<div align="center">

Niri reloads `config.kdl` automatically on save, or you can apply it explicitly.

</div>

```bash
niri msg action load-config-file
```

<div align="center">

---

## Window and Layer Rules

| Match | Rule | Dimensions |
| :---: | :---: | :---: |
| All windows | Rounded corners (`16px`), clipped to geometry | Default |
| `tide-island`, `debug-panel` (layers) | Background blur enabled | Layer |
| `^kitty(-float)?$` | Background blur enabled (`noise 0.02`, `saturation 1.1`) | Default |
| `^discord$` | Floating | `1300 x 800` |
| `^org\.pulseaudio\.pavucontrol$` | Floating | `1200 x 700` |
| `^blueman-manager$` | Floating | `1200 x 700` |
| `kitty-float` | Floating | `1200 x 700` |
| `xdg-desktop-portal-gtk` | Floating | `1200 x 700` |
| `hyprland-share-picker` | Floating | `1200 x 700` |
| `tide-island-config-app` | Floating | `1700 x 900` |
| `firefox$` (`Picture-in-Picture`) | Floating | Default |

---

## Keybindings

`Mod` refers to the Super key on bare metal (Alt inside nested sessions).

### Applications

| Binding | Action |
| :---: | :---: |
| `Mod + Q` | Launch Kitty terminal |
| `Alt + Q` | Launch quick floating Kitty (`kitty-float`) |
| `Mod + E` | Launch Nautilus file manager |
| `Mod + Z` | Launch Helium browser |
| `Mod + A` | Launch Discord |
| `Mod + D` | Launch Fyzenor inside Kitty |
| `Alt + W` | Launch LocalSend |
| `Mod + C` | Close focused window |
| `Mod + M` / `Mod + Shift + E` / `Ctrl + Alt + Delete` | Quit Niri |

### Window, Column, and Layout Management

| Binding | Action |
| :---: | :---: |
| `Alt + Tab` | Focus previous window |
| `Mod + Up` | Focus window up |
| `Mod + Alt + H / J / K / L` (or Arrows) | Focus column left/right, window down/up |
| `Mod + Ctrl + H / J / K / L` (or Arrows) | Move column left/right, window down/up |
| `Mod + Shift + V` | Toggle floating |
| `Mod + Alt + V` | Switch focus between floating and tiling |
| `Mod + Shift + F` | Fullscreen window |
| `Mod + Ctrl + M` | Maximize window to edges |
| `Mod + Ctrl + F` | Expand column to available width |
| `Mod + Shift + W` | Toggle column tabbed display |
| `Mod + P` / `Mod + Shift + P` | Cycle column width preset forward / reverse |
| `Mod + Minus` / `Mod + Equal` | Shrink / grow column width by 10% |
| `Mod + Shift + Minus` / `Mod + Shift + Equal` | Shrink / grow window height by 10% |
| `Mod + [` / `Mod + ]` | Consume or expel window left / right |
| `Mod + ,` / `Mod + .` | Consume into / expel from column |
| `Mod + Ctrl + C` / `Mod + Shift + C` | Center focused column / all visible columns |

### Workspaces

| Binding | Action |
| :---: | :---: |
| `Mod + 1..0` | Focus workspace 1 to 10 |
| `Mod + Shift + 1..0` | Move focused window to workspace 1 to 10 |
| `Mod + Ctrl + 1..0` | Move focused column to workspace 1 to 10 |
| `Mod + Page_Down` / `Mod + Page_Up` | Focus workspace down / up |
| `Mod + Shift + Page_Down` / `Mod + Shift + Page_Up` | Move column to workspace down / up |
| `Mod + Scroll Down / Up` | Focus workspace down / up (150ms cooldown) |
| `Mod + Ctrl + Scroll Down / Up` | Move column to workspace down / up (150ms cooldown) |

<details>
<summary><strong>Tide Island Shell Bindings</strong></summary>

<br>

| Binding | Action |
| :---: | :---: |
| `Mod + R` | Toggle app launcher |
| `Mod + V` | Toggle clipboard |
| `Mod + X` | Toggle control center |
| `Mod + N` | Toggle notification center |
| `Mod + J` | Toggle media player |
| `Mod + W` | Toggle wallpaper picker |
| `Mod + B` | Toggle weather |
| `Mod + Escape` | Toggle power menu |
| `Mod + Tab` | Toggle overview |
| `Mod + Right` / `Mod + Left` | Swipe right / left |
| `Mod + Down` / `Mod + T` | Show clock / timer |
| `Mod + O` | Toggle file shelf |
| `Mod + F` | Toggle island |
| `Mod + H` | Toggle island style |
| `Mod + K` | Toggle calendar |
| `Mod + I` | Toggle privacy panel |
| `Mod + U` | Toggle glance |
| `Mod + G` | Toggle screen recorder |
| `Mod + Shift + G` | Toggle screen recorder microphone |
| `Mod + F10` | Save replay |

</details>

<details>
<summary><strong>Screenshots, Session, and Media Keys</strong></summary>

<br>

| Binding | Action |
| :---: | :---: |
| `Print` | Full screen screenshot |
| `Mod + Print` | Focused window screenshot |
| `Mod + Shift + Print` | Interactive screenshot |
| `Mod + Shift + L` | Lock session (`loginctl lock-session`) |
| `Mod + Slash` / `Mod + Shift + Slash` | Show Niri hotkey overlay |
| `Mod + Shift + Escape` | Toggle keyboard shortcuts inhibitor |
| `XF86AudioRaiseVolume` / `XF86AudioLowerVolume` | Adjust volume by 5% (capped at 1.0) |
| `XF86AudioMute` / `XF86AudioMicMute` | Toggle sink / source mute |
| `XF86MonBrightnessUp` / `XF86MonBrightnessDown` | Adjust brightness by 5% |
| `XF86AudioNext` / `XF86AudioPrev` | Next / previous media track |
| `XF86AudioPlay` / `XF86AudioPause` | Play / pause media |

</details>

---

## Customization

Before using this setup on another machine, check the following machine-specific entries in `config.kdl`:

| Entry | Action |
| :---: | :---: |
| **Monitors** | Adjust output names, modes, scaling, and positions to match `niri msg outputs` |
| **External include** | Line 498 includes a user-specific Tide Island shortcut file; update the path or comment it out |
| **Battery script** | Autostart invokes `~/.config/hypr/Scripts/battery_notify.sh`; remove or replace if missing |
| **Environment** | `WLR_RENDERER "vulkan"` and `__GL_*` flags target the host GPU setup; adjust as needed |

Example changes for monitors and the Tide Island include:

</div>

```kdl
output "eDP-1" {
    mode "1920x1080@60.001"
    scale 1.0
    position x=0 y=0
}

// Replace with your own username or comment out with //
include "/home/<your-user>/.config/tide-island/niri-shortcuts.kdl"
```

<div align="center">

---

[Niri Wiki](https://niri-wm.github.io/niri/Configuration:-Introduction) | [KDL Specification](https://kdl.dev)

</div>
