# HEV Suit sound hooks

**Make your Omarchy desktop talk like Half-Life's HEV suit: a welcome when
you log in, a warning when the battery runs low, and "power restored" when
an update finishes. The voice lines come with the
[HEV Suit theme](https://github.com/AlxWolfenstein97/omarchy-hev-suit-theme);
this repo connects them to your desktop.**

## Install

You need the [HEV Suit theme](https://github.com/AlxWolfenstein97/omarchy-hev-suit-theme)
first. It holds the sounds, and they only play while it's your current theme.
Install it with **Install > Style > Theme** in the Omarchy menu, using this address:

```
https://github.com/AlxWolfenstein97/omarchy-hev-suit-theme
```

Then paste this into a terminal:

```bash
git clone https://github.com/AlxWolfenstein97/omarchy-hev-suit-sound-hooks.git
cd omarchy-hev-suit-sound-hooks
./install-sounds.sh
```

Try it:

```bash
omarchy-sound login
```

To update later, pull and install again from the same folder:

```bash
git pull && ./install-sounds.sh
```

Want a sound for a wrong password on the lock screen too? Omarchy's lock
screen has no place to hook one in, so that needs
[Lock Sound](https://github.com/AlxWolfenstein97/omarchy-lock-sound) as well:

```bash
omarchy plugin add https://github.com/AlxWolfenstein97/omarchy-lock-sound.git --enable
```

## What you'll hear

| When | The line | Sound file in the theme |
|------|----------|-------------------------|
| You log in | Welcome, vital signs normal | `sounds/login.ogg` |
| The battery drops to 10% while unplugged | Vital signs critical | `sounds/battery.ogg` |
| `omarchy update` finishes | Power restored | `sounds/update.ogg` |
| A wrong password on the lock screen (with Lock Sound) | Biohazard detected | `sounds/denied.ogg` |

Switch to another theme and the desktop goes quiet: no clips, no stock
"ding" either. Switch back and the voice returns.

## Remove it

From the folder you cloned:

```bash
./uninstall-sounds.sh
```

That takes out the player and the three hooks. The theme and its sounds stay.
To remove Lock Sound too:

```bash
omarchy plugin remove io.github.alxwolfenstein97.lock-sound --yes
```

## Why it's a separate repo

Omarchy's theme gallery doesn't list themes that carry runnable code. So the
HEV Suit theme ships only the sound files, and the small scripts that play
them live here.

<details>
<summary><strong>How it works</strong> (for the curious)</summary>

### What it installs

| File | What it does |
|------|--------------|
| `~/.local/bin/omarchy-sound` | Plays `~/.local/state/omarchy/current/theme/sounds/<name>.ogg` with `pw-play`, in the background, if the file exists. Otherwise it does nothing. It works with any theme that has those files. |
| `~/.config/omarchy/hooks/post-boot.d/hev-sound.hook` | Runs `omarchy-sound login` when Hyprland starts. |
| `~/.config/omarchy/hooks/battery-low.d/hev-sound.hook` | Runs `omarchy-sound battery` when Omarchy's battery service warns. |
| `~/.config/omarchy/hooks/post-update.d/hev-sound.hook` | Plays `update` at the end of `omarchy update`. |

The sources are in `sound-wiring/`, to read before installing.
`uninstall-sounds.sh` removes exactly these four files.

### The update cue

Omarchy runs its post-update hooks partway through an update: after system
packages and migrations, before AUR packages and mise. So the hook notes the
`omarchy-update` process that started it and waits for it to exit before
playing, which is about when "Done, press any key" shows. Running
`omarchy hook post-update` by hand plays straight away.

### Kept working

A weekly job checks that Omarchy's newest stable release still has the
`post-boot`, `battery-low` and `post-update` hooks the sounds ride on
(`tests/app-watch.txt`), so a renamed hook shows up before the sounds go
quiet.

### Credits

- Voice: **Kerensa "Goth_Lady1987" Hayes**, from
  [GothLady's HEV Suit Voice](https://steamcommunity.com/sharedfiles/filedetails/?id=2877289836);
  the short lite pack was cut by AlxWolfenstein97. Credit and permission
  notes are on the theme's README.
- The idea of wiring sounds through Omarchy's hooks comes from
  [Shiver-dev01/omarchy-black-mesa-theme](https://github.com/Shiver-dev01/omarchy-black-mesa-theme),
  which documents the wiring; here the theme ships the clips and this repo
  ships the install.

</details>

## License

MIT for the scripts and hooks. This repo holds no audio: the clips stay with
the theme, under its credit and permission terms.
