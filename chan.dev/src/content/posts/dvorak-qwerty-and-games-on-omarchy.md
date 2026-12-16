---
title: Dvorak, QWERTY, and games on Omarchy
date: 2026-12-16
publishDate: 2026-12-16
description: "Omarchy switches Dvorak and QWERTY from the bar, but Xwayland games read the first layout in the keymap. Reorder the layouts while a game has focus."
tags: [tools]
references:
  - https://omarchy.org/
  - https://wiki.hypr.land/Configuring/Basics/Variables/#input
---

I've typed Dvorak since 2009.  
It's the only layout my hands know for writing and code.

Games are the exception.

Every game ships with WASD.  
On Dvorak that's `,` `a` `o` `e`, scattered across two rows.  
And it's never just WASD. It's every key around it, in every game.

So I have two options.  
Rebind every game I play.  
Or type QWERTY when I play.

I type QWERTY when I play.  
Which means switching layouts on the way in, and switching back on the way out.

I want the computer to do that part.  
QWERTY in games, Dvorak everywhere else, without thinking about it.

[Omarchy](https://omarchy.org/) gets most of the way there by default.  
The last bit took one surprise.

## two layouts

Omarchy keeps your layouts in `~/.config/omarchy/keyboard-layouts`.  
Add QWERTY as a second one:

```ini
XKBLAYOUT=us,us
XKBVARIANT=dvorak,
```

Run `hyprctl reload`.

The first layout is the default.  
It's also the one Hyprland matches shortcuts against, whichever layout is active.

With two layouts, a keyboard widget shows up in the bar.  
Click it, or press <kbd>Super</kbd> + <kbd>I</kbd>, to switch.

## EN and EN

The widget labels a layout by language.  
Dvorak is English. QWERTY is English.  
So it says `EN`, and then it says `EN`.

Omarchy lets you fork a built-in widget:

```bash
omarchy plugin clone omarchy.keyboard-layout
```

That copies it into `~/.config/omarchy/plugins/` and points the bar at your copy.  
The original stays installed and untouched.

In the copy, I named the two layouts myself:

```js
var OWN_LABELS = { "English (US)": "QW", "English (Dvorak)": "DV" }
```

Now the bar says `DV` or `QW`.

## the surprise

Omarchy already tags game windows with `game`.  
So the plan was simple: when a `game` window takes focus, select the second layout.

The bar flipped to `QW`.  
The game kept typing Dvorak.

Selecting a layout doesn't change the keymap.  
It changes which _group_ of the keymap is active.  
Wayland apps respect that.  
Games running through Xwayland and Proton read the first group and stop.

You can see it by asking Xwayland what the physical Q key is:

```bash
xkbcomp -xkb :0 - | grep -A3 "key <AD01>"
```

With Dvorak first, it's `apostrophe`.  
With Dvorak first and QWERTY _selected_, it's still `apostrophe`.

## reorder, don't select

So Game Mode doesn't select QWERTY.  
It rebuilds the keymap with QWERTY first while a game has focus, and puts Dvorak back after.

The heart of it, trimmed, in `~/.config/hypr/`:

```lua
local in_game = false

hl.on("window.active", function(window)
  local game = window ~= nil and o.has_tag(window, "game")
  if game == in_game then
    return
  end
  in_game = game

  hl.config({
    input = {
      kb_layout = "us,us",
      kb_variant = game and ",dvorak" or "dvorak,",
    },
  })
end)
```

Now Xwayland says the Q key is `q`.

One side effect.  
Shortcuts follow the first layout, so they move to QWERTY positions while a game has focus.  
I'm fine with that. In a game, I want the keys to be where the keycaps say they are.

## why not QWERTY first, always?

I thought about it.  
Make QWERTY the first layout and select Dvorak for everything else.

But every reset lands on the first layout.  
Login, a config reload, a keyboard reconnecting.  
I'd rather a game occasionally get Dvorak than my editor occasionally get QWERTY.

Dvorak is home.  
QWERTY is where I visit.
