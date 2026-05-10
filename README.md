# Fastfetch Configuration

A minimalist, highly customized, and aesthetic configuration for [Fastfetch](https://github.com/fastfetch-cli/fastfetch). This setup focuses on a clean layout with categorized system information, custom symbols, and vibrant colors.

## Features

- **Categorized Layout**: Information is grouped into OS, WM, PC, and Time sections for better readability.
- **Dynamic Icons**: Uses Nerd Font symbols for a modern look.
- **Custom Scripts**: Includes logic to:
  - Clean up CPU and GPU naming (removing clutter like "11th Gen" or "Laptop GPU").
  - Calculate system age (days since installation).
  - Display the current Hyprland splash message.
- **Visual Flourish**: Custom separators and color block previews.
- **Kitty Support**: Optimized for the Kitty terminal with `icat` image support.

## Preview

The configuration produces a structured output similar to this:

```text
              

user@hostname
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 OS    ➜  Fedora Linux 41
 ├    ➜  6.11.0-mainline
 ├    ➜  2450 (dnf)
 └    ➜  bash

 WM    ➜  Hyprland
 ├ 󰉼   ➜  Adwaita
 ├ 󰀻   ➜  Papirus
 ├    ➜  JetBrainsMono Nerd Font
 └    ➜  kitty

 PC    ➜  Laptop
 ├    ➜  Intel Core i7-11800H
 ├ 󰢮   ➜  NVIDIA GeForce RTX 3060
 ├    ➜  16GiB / 32GiB
 ├ 󰓡   ➜  8GiB
 ├ 󰋊   ➜  512GB / 1TB (50%)
 └    ➜  1920x1080 @ 144 Hz

 UP    ➜  3 hours, 15 mins
 ├    ➜  2024-05-11
 └    ➜  120 days

 SH    ➜  Hyprland is cool!

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

              
```

## Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/akash01974/fastfetch.git ~/.config/fastfetch
    ```
2.  **Run Fastfetch**:
    ```bash
    fastfetch
    ```

## Requirements

- **Fastfetch**: The main tool.
- **Nerd Fonts**: Required for icons (e.g., JetBrainsMono, FiraCode).
- **Kitty Terminal**: Recommended for the `kitty-icat` logo type.
- **Hyprland**: (Optional) For the `hyprctl splash` module.

## Customization

You can edit `config.jsonc` to change the logo source or adjust the information displayed.
To use your own image as a logo, uncomment line 10 in `config.jsonc` and set the path:
```jsonc
"source": "~/.config/fastfetch/your_image.png",
```

---
Created with ❤️ by [akash01974](https://github.com/akash01974)
