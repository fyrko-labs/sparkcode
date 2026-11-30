---
id: 0003
slug: linux-desktop-keybinding-context
date: 2026-11-30
title: Resolve Linux desktop shortcut defaults on the client
status: Accepted
tags: [keybindings, desktop, linux]
supersedes: []
superseded_by:
---

## Context

A single environment can serve a Linux desktop client, a Mac and a browser. The environment stores their shared shortcut rules. Only the client receiving a keystroke knows its platform and whether a terminal or rich-text editor has focus.

## Decision

Express the Linux desktop exceptions in the default rules using `isLinuxDesktop`, `terminalFocus` and `richTextComposerFocus`. Evaluate those conditions on the client. On server startup, migrate saved rules that match the previous defaults so existing installations receive the new behavior and user overrides retain their precedence.

## Alternatives considered

Selecting defaults from the server OS would give a Mac connected to a Linux host the Linux bindings. Intercepting a particular key in a window listener can protect a widget, but also suppresses an explicit user binding such as settling a thread from its composer.

## Consequences

The desktop client and the environment that supplies its bindings both participate in the upgrade. A server running the earlier version continues to supply its saved rules until it is updated.
