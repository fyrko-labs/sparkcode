---
date: 2026-11-30
slug: linux-desktop-editing-shortcuts
title: Preserve editing and shell shortcuts on Linux desktop
tags: [linux, desktop, keybindings, terminal]
related: [0003-linux-desktop-keybinding-context]
---

## Background

An Ubuntu desktop user reported conflicts with everyday keys including Ctrl+E. In the composer, inline-code formatting competed with moving to the end of a line. In a chat terminal, window shortcuts intercepted Bash editing keys and the default tmux prefix.

## Implementation notes

The native Electron window has to forward held Ctrl+W as well as the initial press so a shell can delete several words. The provider sign-in terminal participates in shortcut focus detection even though it has no chat drawer or right-panel owner.

See [ADR 0003](../decisions/0003-linux-desktop-keybinding-context.md) for how desktop defaults and saved overrides interact. The [user guide](../user/keybindings.md#reserved-shortcuts) lists the replacement terminal bindings.

## Verification

The focused regression run covered 225 tests in 13 files, including Chromium editor input, Electron key handling and saved-rule migration. The Ghostty encoder produced the expected terminal control bytes for Ctrl+B/D/E/J/N/O/W. A native Ubuntu graphical session remains the outstanding end-user check.
