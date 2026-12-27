# Rio

Enable **Rio** in Pollen to generate `$XDG_CONFIG_HOME/rio/themes/pollen-theme.toml`. The theme sets terminal colors, cursor, tabs, selection, search matches and hints. It leaves fonts unchanged.

In `~/.config/rio/config.toml`, replace the existing top-level `theme` setting or add this line before the first section header:

```toml
theme = "pollen-theme"
```

Reopen Rio if the palette does not refresh. To stop using the theme, restore your previous `theme` setting or remove the line before deleting the generated file.
