# Alacritty

Enable **Alacritty** in Pollen to generate `$XDG_CONFIG_HOME/alacritty/themes/pollen-theme.toml`.

In `alacritty.toml`, add `"~/.config/alacritty/themes/pollen-theme.toml"` to the `import` list under `[general]`. If you have no imports yet:

```toml
[general]
import = ["~/.config/alacritty/themes/pollen-theme.toml"]
```

Local color settings override the import. Alacritty watches imported files when live config reload is enabled.
