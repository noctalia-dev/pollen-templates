# rhun

Enable **rhun** in Pollen to generate `$XDG_CONFIG_HOME/rhun/themes/pollen-theme.theme`. In rhun, press **Ctrl+K Ctrl+T** and select **Pollen**. To use it in both modes, set these keys in the `[ui]` section of your rhun config:

```ini
dark_theme = pollen-theme
light_theme = pollen-theme
```

If colors don't update, reselect the theme or restart rhun. To remove it, switch both modes to another theme, disable the template and delete the generated file.
