# colorctl

A minimal shell script for switching color themes across your Linux desktop stack.

## Supported apps

- **i3** — window border colors
- **polybar** — color palette section
- **kitty** — full terminal color scheme (live-reloaded across all running instances)
- **starship** — color palette section
- **picom** — shadow color

## Installation

1. Copy `colorctl` to somewhere on your `$PATH`:

   ```sh
   cp colorctl ~/.local/bin/colorctl
   chmod +x ~/.local/bin/colorctl
   ```

2. Create the themes directory and drop in at least one theme file:

   ```sh
   mkdir -p ~/.config/colorctl/themes
   ```

3. Include the generated i3 config in your i3 config:

   ```
   include ~/.config/colorctl/i3.conf
   ```

4. If you previously used the [Dracula theme plugin](https://draculatheme.com/) for polybar/starship, run the one-time migration:

   ```sh
   colorctl setup
   ```

   This renames the `[dracula]`/`[palettes.dracula]` sections to `[colorctl]`/`[palettes.colorctl]` in place.

5. Apply a theme:

   ```sh
   colorctl set dracula
   ```

## Usage

```
colorctl setup            # one-time migration from dracula plugin
colorctl set <theme>      # apply theme and reload all apps
colorctl list             # list available themes
colorctl current          # print active theme name
colorctl reload           # re-apply current theme (e.g. after config edits)
```

## Theme files

Themes live in `~/.config/colorctl/themes/<name>` and are sourced as shell scripts.

### Variables

| Variable | Role |
|---|---|
| `CC_THEME_BACKGROUND` | Main background |
| `CC_THEME_FOREGROUND` | Main foreground / text |
| `CC_THEME_CURRENT` | Selection / current line highlight |
| `CC_THEME_COMMENT` | Dimmed / comment color |
| `CC_THEME_PRIMARY` | Accent color (focused borders, active tabs) |
| `CC_THEME_SECONDARY` | Secondary accent |
| `CC_THEME_ALERT` | Red / urgent / error |
| `CC_THEME_CYAN` | Cyan |
| `CC_THEME_GREEN` | Green |
| `CC_THEME_ORANGE` | Orange |
| `CC_THEME_YELLOW` | Yellow |
| `CC_THEME_COLOR0`–`CC_THEME_COLOR15` | 16-color ANSI palette (for kitty) |

### Example — Dracula

```sh
CC_THEME_BACKGROUND=#282a36
CC_THEME_FOREGROUND=#f8f8f2
CC_THEME_CURRENT=#44475a
CC_THEME_COMMENT=#6272a4
CC_THEME_PRIMARY=#bd93f9
CC_THEME_SECONDARY=#ff79c6
CC_THEME_ALERT=#ff5555
CC_THEME_CYAN=#8be9fd
CC_THEME_GREEN=#50fa7b
CC_THEME_ORANGE=#ffb86c
CC_THEME_YELLOW=#f1fa8c

CC_THEME_COLOR0=#21222c
CC_THEME_COLOR1=#ff5555
CC_THEME_COLOR2=#50fa7b
CC_THEME_COLOR3=#f1fa8c
CC_THEME_COLOR4=#bd93f9
CC_THEME_COLOR5=#ff79c6
CC_THEME_COLOR6=#8be9fd
CC_THEME_COLOR7=#f8f8f2
CC_THEME_COLOR8=#6272a4
CC_THEME_COLOR9=#ff6e6e
CC_THEME_COLOR10=#69ff94
CC_THEME_COLOR11=#ffffa5
CC_THEME_COLOR12=#d6acff
CC_THEME_COLOR13=#ff92df
CC_THEME_COLOR14=#a4ffff
CC_THEME_COLOR15=#ffffff
```

## App config requirements

### polybar

Add a `[colorctl]` section to `~/.config/polybar/config.ini` with the color keys you want managed:

```ini
[colorctl]
background = #282a36
foreground = #f8f8f2
current    = #44475a
comment    = #6272a4
purple     = #bd93f9
pink       = #ff79c6
red        = #ff5555
cyan       = #8be9fd
green      = #50fa7b
orange     = #ffb86c
yellow     = #f1fa8c
```

Reference these in your bar/module configs as `${colorctl.background}` etc.

### starship

Add a `[palettes.colorctl]` section to `~/.config/starship/starship.toml` and set `palette = "colorctl"`:

```toml
palette = "colorctl"

[palettes.colorctl]
background = "#282a36"
foreground = "#f8f8f2"
current    = "#44475a"
comment    = "#6272a4"
purple     = "#bd93f9"
pink       = "#ff79c6"
red        = "#ff5555"
cyan       = "#8be9fd"
green      = "#50fa7b"
orange     = "#ffb86c"
yellow     = "#f1fa8c"
```

### kitty

Add to `~/.config/kitty/kitty.conf`:

```
include no-preference-theme.auto.conf
```

colorctl will overwrite `~/.config/kitty/no-preference-theme.auto.conf` on each theme change and live-reload all running kitty instances via their Unix sockets (requires `allow_remote_control yes` and `listen_on unix:/tmp/kitty-$PPID` or similar in your kitty config).

### picom

colorctl updates the `shadow-color` line in `~/.config/picom/picom.conf` using the `CC_THEME_PRIMARY` color.

## Security note

Theme files are sourced as shell scripts. Only use themes from sources you trust.
