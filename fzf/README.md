# fzf

Enable **fzf** in Pollen to generate the following files for your installation:

- `$XDG_CONFIG_HOME/fzf/pollen-theme.opts`

Use an fzf version supporting `FZF_DEFAULT_OPTS_FILE`. In Bash or Zsh set `export FZF_DEFAULT_OPTS_FILE="$HOME/.config/fzf/pollen-theme.opts"`. In Fish use `set -gx FZF_DEFAULT_OPTS_FILE ~/.config/fzf/pollen-theme.opts`. Each invocation reads the file. This replaces any previous options file selection, not `FZF_DEFAULT_OPTS`. Restore your previous selection to disconnect.
