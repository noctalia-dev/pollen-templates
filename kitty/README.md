# Kitty

Enable **Kitty** in Pollen to generate `$XDG_CONFIG_HOME/kitty/themes/pollen-theme.conf`.

Add this line after any other color settings in `kitty.conf`:

```conf
include themes/pollen-theme.conf
```

Reload Kitty with `Ctrl+Shift+F5`. Optional automatic reload sends `SIGUSR1` to running `kitty` processes.
