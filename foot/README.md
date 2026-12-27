# foot

Enable **foot** in Pollen to generate `$XDG_CONFIG_HOME/foot/themes/pollen-theme`.

Add this line under `[main]` in `foot.ini`:

```ini
include=~/.config/foot/themes/pollen-theme
```

Open a new Foot instance to load the palette. If you use the server, it needs to read the updated config too.
