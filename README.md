# Pollen templates

Community templates keep applications in sync with [Pollen Desktop](https://pollendesktop.com). Pollen generates the theme files. You decide how each app loads them.

## Use a template

In Settings, open **Community templates**, choose **Add template** and review the output paths. Follow the app’s **Setup instructions** to select the theme or add an include once.

Pollen replaces generated files when your palette changes. Keep your own settings outside those files. Automatic reload is optional. If an update changes the reload instructions, Pollen keeps generating the theme but asks for approval again before reloading the app.

Removing a template stops updates and leaves the files in place. Switch to another theme or remove the include before deleting them.

## What belongs in the catalog?

We curate the catalog for apps that complement Pollen. A good fit has a supported way to load a separate theme file, a short setup procedure and a clear way to switch back. A one-time import or manual refresh is fine.

We don’t accept templates that:

- Replace desktop features such as the launcher or compositor, or duplicate built-in desktop theming.
- Overwrite personal settings, shared stylesheets, installed extensions or files managed by a package manager.
- Install software, change browser policies, recolor installed icons or require elevated privileges.
- Discover profiles by running commands, fetch remote code or styles, or use a reload action to do anything beyond refreshing the theme.

If an app needs a plugin or an unusual setup, open an issue first. Explain how users would load the theme and switch back.

## Contribute a template

**Write a theme, not an installer.** A template must work without permission to reload the app.

- Write only dedicated theme files or fragments. Use `pollen-theme` with the app’s usual extension, such as `pollen-theme.conf` or `pollen-theme.toml`. For extensionless themes, use `pollen-theme`. Respect XDG paths.
- Never rewrite an existing app configuration, change the selected theme, insert an include or install dependencies. Put one-time steps in the app’s `README.md`.
- Keep personal preferences intact. If the app supports separate font settings, let users opt into typography independently of colors.
- Do not ship executable files, helper scripts, shell hooks, dynamic path commands or post-actions. If the app uses code for themes, limit it to theme definitions and explain what the app loads.
- Leave desktop-wide GTK, Qt and Umbriel integration to Pollen. For app-specific GTK styling, use a scoped GTK extension rather than editing `gtk.css`.

### Layout and manifest

Use one directory per app. Its name must match the catalog ID. Include `template.toml`, the input files and a `README.md`. See [Alacritty](alacritty/) for a simple import or [Kitty](kitty/) for an optional reload.

```toml
[catalog.kitty]
name = "Kitty"
category = "terminal"

[templates.kitty]
input_path = "kitty.conf"
output_path = "$XDG_CONFIG_HOME/kitty/themes/pollen-theme.conf"
reload = { process = "kitty", signal = "SIGUSR1" }
```

Use one `[templates.<id>]` entry per render. Unknown fields invalidate the manifest.

| Field | Use |
| --- | --- |
| `input_path` | File relative to the app’s directory in this repository. |
| `input_path_modes` | Instead of `input_path`, use `{ dark = "dark.css", light = "light.css" }` for separate sources. |
| `output_path` | Static destination, or an array of destinations for the same content. |
| `requires_path` | Skip the entry unless the specified path exists. |
| `gtk_extension` | For app-scoped CSS, use `"gtk3"` or `"gtk4"` instead of `output_path`. Omit `requires_path` and `reload`. |
| `reload` | Optional signal or command, described below. |

Write the input in the app’s native format. For example, in Kitty:

```conf
foreground {{colors.terminal_foreground.default.hex}}
background {{colors.terminal_background.default.hex}}
```

Pollen also exposes `font.family`, `font.monospace`, `font.size` (logical pixels), `font.size_pt` (points), `icon_theme`, `cursor.theme`, `cursor.size` and `gtk.theme`. Use the units the app expects.

### Automatic reload

Prefer native file watching. Otherwise use only a documented reload mechanism that is safe for running instances. If none exists, document how to refresh manually.

```toml
# Choose one form, not both.
reload = { process = "kitty", signal = "SIGUSR1" }
reload = { process = "example", command = ["example", "reload"] }
```

Signals require an exact process name and must be `SIGUSR1`, `SIGUSR2` or `SIGHUP`. Check that **every** matching process handles the signal, including helpers. An unhandled signal can terminate the app.

Pollen asks for approval before running a reload command. Once approved, the command runs with the user’s permissions. Pollen cannot limit it to refreshing colors, so reviewers check what the command does.

Set `process` to the app’s process name so Pollen runs the reload command only while the app is running. Omit `process` only when the command cannot launch the app.

Pass arguments literally. Pollen does not start a shell. Do not invoke interpreters, edit files, restart processes or perform unrelated work.

Pollen requests a reload only after a successful render changes an output. A failed reload leaves the generated theme in place.

### Test and submit

From the repository root, preview both modes without writing to your app’s configuration or requesting a reload:

```sh
preview=$(mktemp -d) || exit 1
for mode in dark light; do
  pollen-theme --builtin Pollen --default-mode "$mode" \
    --render "kitty/kitty.conf:$preview/$mode.conf"
done
printf 'Preview files: %s\n' "$preview"
```

`--render` tests the input file only. **Treat `pollen-theme --config` as trusted execution:** it writes to the manifest’s destinations and can run commands without the Settings approval step.

Submit one app per pull request. Include the app version tested and screenshots of both modes where supported. Check that applying twice leaves the app’s own settings untouched and that the theme works with automatic reload disabled. Document the generated paths, setup, refresh and removal steps in the app’s README.
