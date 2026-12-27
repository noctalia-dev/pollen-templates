# Neovim

Enable **Neovim** in Pollen to generate the following files for your installation:

- `$XDG_CONFIG_HOME/nvim/lua/pollen-theme.lua`

Install `RRethy/base16-nvim` yourself. After the plugin loads, add `require('pollen-theme').setup()` to your Lua configuration. Review the generated Lua before loading it. Restart Neovim to refresh. Remove the setup call to disconnect.
