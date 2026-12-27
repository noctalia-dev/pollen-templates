# Emacs

Enable **Emacs** in Pollen to generate `$XDG_DATA_HOME/pollen/emacs/pollen-theme.el`.

Add the generated theme directory to `custom-theme-load-path` in your init file, regardless of where your Emacs or Doom configuration lives:

```elisp
(add-to-list 'custom-theme-load-path
             (expand-file-name "pollen/emacs" (or (getenv "XDG_DATA_HOME") "~/.local/share")))
```

Evaluate that form, then run `M-x load-theme RET pollen RET` after each update. Emacs themes are Lisp code. Inspect the file before trusting it. To stop using it, run `M-x disable-theme RET pollen RET` and remove the path entry.
