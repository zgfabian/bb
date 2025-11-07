---
title: "Emacs dired ricing"
tags: [emacs, dired]
language: en
layout: post
---


# Dired config in Emacs

`Dired (C-x d)` is a file manager in Emacs.
My setup has the following features:

* Dual-panes and interactions ([dwim](https://en.wikipedia.org/wiki/DWIM) copy, move) between the panes.

I am using a convenience function (`(dual-dired)`) binded to `C-c d` combo[^1].

* Hide/show file properties

{: .box-warning :}
By pressing `)` key, which is the default .

* Hide/show dotfiles

{: .box-warning :}
Using a custom `C-.` binding.

* Icons with all-the-icons

{: .box-warning :}
Installed `all-the-icons-dired` package.


* Excerpt from `init.el`:

```emacs-lisp
      (use-package dired
        :config
        ;; stop proliferating buffers
        (setq dired-kill-when-opening-new-dired-buffer t)
        ;; default target other window for file operations (copy, move)
        (setq dired-dwim-target t)
        ;; confirm recursive deletion or copy
        ;; 'top means ask every time
        ;; 'always means no asking
        (setq dired-recursive-copies 'top)
        (setq dired-recursive-deletes 'top)
        :hook
        (dired-mode . dired-hide-details-mode) ;;
        (dired.mode . dired-omit-mode) ;; hide dotfiles, etc
        )

      (setq dired-omit-files "^\\...+$")
      (global-set-key (kbd "C-.") 'dired-omit-mode)

      (use-package all-the-icons-dired
        ;; :ensure t
        :config
        (setq all-the-icons-scale-factor 1)
        (setq all-the-icons-dired-monochrome nil)
        :hook
        (dired-mode . all-the-icons-dired-mode)
        )

      (defun dual-dired ()
      "Open 2 dired buffers side by side."
      (interactive)
      (let ((original-window (selected-window)))
        (dired "~")
        (split-window-right)
        (other-window 1)
        (dired "~")
        (select-window original-window)))
    ;; Bind the function to a key combination
    (keymap-global-set "C-c d" 'dual-dired)
```
<br>

[^1]: `C-c d` means hold the `CONTROL` key while typing the character `c`. *Release* it, then press character `d` on your keyboard.
