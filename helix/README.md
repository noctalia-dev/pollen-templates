# Helix

Enable **Helix** in Pollen to generate `$XDG_CONFIG_HOME/helix/themes/pollen-theme.toml`.

Set `theme = "pollen-theme"` at the top level of `helix/config.toml`, before any section headers. Run `:config-reload` to apply changes. Optional automatic reload sends `SIGUSR1` to `hx`; if your binary is named `helix`, use the manual command.
