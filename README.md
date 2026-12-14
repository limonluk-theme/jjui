<p align="center">
    <img src="https://limonluk.com/icon-gece.svg" width="80" alt="Limonluk logo: a lemon slice with six coloured segments" />
    <h2 align="center">Limonluk for jjui</h2>
</p>

<p align="center">A soft, dusky colour scheme where every ANSI colour is the colour its name says.<br><b>Gece</b> for the night, <b>Sabah</b> for the morning.</p>

[jjui](https://github.com/idursun/jjui) is a terminal UI for the [Jujutsu](https://github.com/jj-vcs/jj) version control system.

## Usage

1. Copy the themes into jjui's themes folder, next to its `config.toml`:

   ```sh
   mkdir -p ~/.config/jjui/themes
   cp themes/limonluk-gece.toml themes/limonluk-sabah.toml ~/.config/jjui/themes/
   ```

   This path works on macOS and Linux. If you set `JJUI_CONFIG_DIR` or `XDG_CONFIG_HOME`, use that folder instead. `jjui --config` opens the config file in `$EDITOR`, and `themes/` goes beside it.

2. Select them in `config.toml`:

   ```toml
   [ui.theme]
   dark = "limonluk-gece"
   light = "limonluk-sabah"
   ```

   Or use one for both: `theme = "limonluk-gece"` under `[ui]`.

## Why use this instead of the default theme?

jjui's default theme uses your terminal's ANSI colours, so with a Limonluk terminal theme it already looks close. This port pins every colour to the exact Limonluk values, so jjui looks right in any terminal. It also uses Limonluk's neutrals for selections and panels instead of ANSI grey, and puts dark text on coloured labels so they read well in both variants.

## Building

```sh
python3 build.py template.toml --ext .toml --out themes
```

## Credits

There is no Rosé Pine port for jjui, so this one starts from jjui's own built-in default theme by ibrahim dursun and the jjui contributors, recoloured with the Limonluk palette. Limonluk itself is adapted from [Rosé Pine](https://rosepinetheme.com); please consider supporting [the Rosé Pine project](https://github.com/rose-pine).
