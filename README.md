# dwlb-geometry

Fork of [dwlb](https://github.com/kolunmi/dwlb), a status bar for the dwl Wayland compositor.

This fork extends dwlb to export bar geometry and colors to a temp file on every render, allowing external tools to read the bar's layout and integrate visually with it.

## What was changed

### `write_bar_geometry()` in `dwlb.c`

A new static function was added that writes to `/tmp/dwlb-geometry` on every frame render:

```
<middle_x> <middle_width> <bar_height> <bg_color> <fg_color>
```

Example output:

```
436 767 30 0x282a36 0xf8f8f2
```

- `middle_x` - pixel offset where the title section starts
- `middle_width` - width of the title section in pixels
- `bar_height` - total bar height in pixels
- `bg_color` - background color of the title section (active: `middle_bg_color_selected`, inactive: `middle_bg_color`)
- `fg_color` - foreground text color (`active_fg_color`)

The bg color is selected based on `bar->sel` - if this monitor is the active one, it writes `middle_bg_color_selected` (your highlight color). Otherwise it writes `middle_bg_color` (your inactive background). This means external tools can always read the correct color for the current monitor state.

### Color format

Pixman stores colors as 16-bit per channel. The values are shifted right by 8 bits to produce standard 8-bit hex colors (`0xRRGGBB`) that can be parsed by other tools.

### Call site

`write_bar_geometry()` is called inside `draw_frame()`, right after the middle section background is drawn and before the final composite. This ensures the geometry file is always up to date when wmenu or any other tool reads it.

## Configuration

All colors are defined in `config.h`. Copy `config.h` from dotfiles and adjust to your theme:

```c
static pixman_color_t middle_bg_color          = HEX_COLOR(0x282a36ff); // inactive title bg
static pixman_color_t middle_bg_color_selected = HEX_COLOR(0xbd93f9ff); // active title bg
static pixman_color_t active_fg_color          = HEX_COLOR(0xf8f8f2ff); // title text color
```

## Installation

```bash
cp config.h from dotfiles
make clean && make
sudo make install
```

Restart dwl after installation so the new binary is picked up.

## Dependencies

- dwl with the IPC patch (for tag and window title updates)
- pixman, wayland-client, fcft

## Compatible tools

- [wmenu-dwlb](link-to-wmenu-dwlb) - reads the geometry file to position and color itself
