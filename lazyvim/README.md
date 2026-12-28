# LazyVim

Enable **LazyVim** instead of **Neovim**. Pollen looks for `$XDG_CONFIG_HOME/nvim/lazyvim.json` and generates `$XDG_CONFIG_HOME/nvim/colors/pollen-theme.lua`.

Run `:colorscheme pollen-theme` to try it. Neovim loads the Lua file to set the background mode, terminal colors and highlight groups, adjusting foreground contrast for readability. No extra plugin is required.

For startup, set `colorscheme = "pollen-theme"` in your LazyVim options. If you don't already have a theme spec, create `lua/plugins/theme.lua` in your Neovim config:

```lua
return {
  { "LazyVim/LazyVim", opts = { colorscheme = "pollen-theme" } },
}
```

Run `:colorscheme pollen-theme` again after palette changes. To remove it, revert the startup setting, switch colorschemes, disable the template and delete the generated file.
