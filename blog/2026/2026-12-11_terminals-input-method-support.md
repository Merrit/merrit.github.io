---
title: "Terminal support for input methods"
tags: [kde, plasma-keyboard]
---

Seems as though terminals don't support input methods accessing surrounding
text, and fixing it would be a whole can of worms.

<!-- truncate -->

As I understand it, there are several issues here. Keeping it simple we'll just
give these examples:

- The shell prompt may be sent as part of `surrounding_text`, which is
  definitely not correct. Even worse could be making sure there is no
  interference from right-hand/trailing prompt components, autocomplete
  suggestions, etc.
- The actual terminal won't be able to report surrounding text for anything
  running in it, like a text editor. Communication with the running terminal
  application would be needed, which isn't trivial.

There are other potential issues as well, such as handling multi-line input,
dealing with different character encodings, and ensuring consistent behavior
across various terminal emulators — its a lot.

It turns out the landscape of terminal support is a bit fragmented, and there
isn't just one simple place to add support (like a Wayland protocol) which could
then be used by everyone. Support would have to be added to kitty, ghostty,
neovim, ncurses, readline, etc...

We were hoping to make plasma-keyboard features like long-press symbols and text
expansion work in terminals, however the lack of support for surrounding text
pretty much prevents that.

We considered using preedit instead, which most terminals support, but this
would mean no longer forwarding keyPress/keyDown events to applications, which
quite a lot of them seem to rely on being able to see.

I've made notes of my findings in this issue:
https://invent.kde.org/plasma/plasma-keyboard/-/work_items/88

It also seems as though the GNOME folks have been butting against this same
issue for quite some time: https://gitlab.gnome.org/GNOME/vte/-/work_items/2065

Given that adding support for surrounding text seems like a very complex and
fragmented project that could well take _years_, we'll likely have to accept
that these features don't work in terminals for the time being.
