# Umbriel rice

My Umbriel desktop with Waybar, Noctalia, and an ANSI-themed Foot terminal. Waybar is the top bar, Noctalia supplies the wallpaper and control center, and the dock stays off. The included Matrix wallpapers are available as a static PNG and an animated GIF.

## Install on Arch Linux

Run this from inside the folder as your regular user:

```sh
bash install.sh
```

The installer prompts for sudo, updates Arch, and installs the rice and its apps. It installs Yay from the AUR if needed, then uses it for Umbriel, the Umbriel desktop portal, and Helium. Review the package manager and AUR prompts as they appear.

Included apps are Fish, Foot, Helium, Rofi, Waybar, Noctalia, Ghostty, Kitty, Fastfetch, CMatrix, btop, Dolphin, and Neovim, plus the shell and desktop utilities used by the setup. It imports the Fish prompt and shell settings, the LazyVim config and plugin lockfile, and a small set of Helium appearance preferences on a fresh Helium profile. The package contains no history, cookies, passwords, bookmarks, extensions, or browser profiles. SDDM is installed. On a fresh machine with no display manager enabled, use `sudo systemctl enable sddm.service` before rebooting.

Run `bash install-packages.sh --list` to see the package list, or `bash install.sh --configs-only` if you already have the packages.

Use the **Umbriel** entry in your display manager to log in. The Umbriel package supplies that entry. This installer uses the standard `~/.config` location and backs up files it replaces under `~/.backups/`. It installs BlexMono Nerd Font if needed. The laptop display uses its detected preferred mode.

## Shortcuts

| Shortcut | Action |
| --- | --- |
| Super+T | Open Foot with Fish |
| Super+B | Open Helium |
| Super+D / Super+Space | Open Rofi |
| Super+Alt+Space | Open Noctalia launcher |
| Super+Ctrl+W | Pick a wallpaper, including animated GIFs |
| Super+N | Toggle night light |
| Super+V | Toggle floating |
| Super+W | Close the focused window |
| Super+L | Cycle Scrolling, Dwindle, and Master |
| Super+Shift+/ | Show the full shortcut list |
| Super+Shift+E | Log out |

Click the Arch icon to open the control center. Double-click empty space on Waybar to cycle its background modes. The installer includes the apps used by the shortcuts and bar.

Wallpaper files live in `~/Pictures/wallpapers`. Select **CMatrix-Animated** for motion. Selecting a still image switches back to Noctalia’s wallpaper renderer.

## Credits

The Umbriel config is based on the [Umbriel package example](https://github.com/noctalia-dev/umbriel). The Waybar and Rofi styles are adapted from [ViegPhunt’s dotfiles](https://github.com/ViegPhunt/Dotfiles). Upstream license notices are in `licenses/`.
