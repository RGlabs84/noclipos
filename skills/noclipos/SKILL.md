---
name: noclipos
description: Work on a NoClipOS computer. Use when asked to install or remove apps, update the system, undo an update, change the kernel or the power mode, look into slow games, sound or Duka's microphone, start the person's own Windows in a virtual machine, or change how the desktop looks on NoClipOS.
---

# Working on NoClipOS

NoClipOS is Arch Linux with KDE Plasma on Wayland, PipeWire, Steam, and its own programs, most of them named `noclip-*`, `duka-*` or `thorium-*`. Check first that you are on it:
`grep ^ID= /etc/os-release` says `ID=noclipos` or names it.

## Rules that come first

1. **Never touch the Windows side.** It is often on the same disk. Do not mount it for writing, resize it, or change its start entry.
2. **Nothing that erases without a person's yes for that very thing:** disks, partitions, snapshots, home folders, saves of games.
3. **Never update parts of the system.** `pacman -Sy <package>` breaks Arch systems. Whole updates only.
4. **Ask before you restart, log out or switch the screen mode.** Somebody may be in a game.
5. **Do not edit files in `/usr`.** The next update overwrites them. Settings of your own go into `/etc` or `~/.config`.
6. **Say what you saw, not what you expect.** After every change run the command that shows it.

## Look first

| Question | Command |
|---|---|
| Which version? | `pacman -Q noclip-core` |
| Is something broken? | `systemctl --failed`, `systemctl --user --failed`, `journalctl -b -p err` |
| Which kernel, which one starts next? | `noclip-kernel status` (with `sudo` it also reads the start menu itself) |
| Which power mode? | `powerprofilesctl get` |
| Which scheduler decides? | `cat /sys/kernel/sched_ext/root/ops` |
| What are the updates? | `noclip-pkgctl check` |
| What does Duka hear? | `noclip-duka-mic list` |
| Which screens? | `kscreen-doctor -o` |

## Apps and updates

- The easy way for a person is **NoClip Setup** (`noclip-setup`). For you: `noclip-pkgctl install`, `remove`, `update`, `pending`. `noclip-pkgctl help <command>` shows the options.
- On btrfs, the default, a snapshot is taken before and after every change of system packages: `sudo snapper -c root list`. Flatpak apps and the files at home are not in it.
- **To undo an update:** restart, pick the snapshot in the start menu and choose Restore. That is the safe way, and a person can do it without you.

## Kernel and speed

- The normal kernel is `linux-zen` and stays installed. The other one is Thorium, a prototype: `sudo noclip-kernel use thorium`, and back with `sudo noclip-kernel use zen`. Each needs a restart.
- On Thorium, the power mode **Performance** (`powerprofilesctl set performance`) turns on Thorium's own scheduler: the program whose window is in front gets the fast cores
  once it works hard. Every other mode uses scx_lavd. Do not start `scx_loader` by hand while Thorium's runs; it will not start, on purpose.
- Work that is not urgent: start it with `nice -n 10`.
- `thorium-run --on ex:1 -- <program>` gives a program two fast cores of its own. `thorium-director status` shows who has what.

## Start Windows (since 0.3.0)

The person's own Windows in a virtual machine, made from their ISO. The icon *Start Windows* is the way for a person. This is not the Windows that may be installed next to NoClipOS (rule 1).

- `noclip-windows check` says what this PC can do, as JSON, and changes nothing: `mode` is `card` or `window`, and `card.reason` and `card.fix` say why and what helps.
- `noclip-windows status`, `noclip-windows start`, `noclip-windows stop`. **Ask before `start`:** with the graphics card, programs such as a browser or Steam close (`card.closes` names them) and the
  screens go dark for a few seconds.
- `noclip-windows remove --yes` deletes that Windows with all its files: rule 2.
- Never move the graphics card by hand (`driver_override`, `rmmod nvidia`). If it is stuck, `noclip-windows check` says so; a restart of the PC cures it.
- Its settings are in `~/.config/noclip/windows.toml`, its disk is in `~/.local/share/noclip-windows`.

## Duka

- Her services are `duka-shell`, `duka-routerd`, `duka-braind` and `duka-voiced`, all of the user: `systemctl --user status duka-routerd`.
- She does not hear well? `noclip-duka-mic list` shows the microphone, `noclip-duka-mic test` records for a moment and says if the level is right, `noclip-duka-mic autolevel`
  sets it. What her microphone delivered stands in `journalctl --user -u duka-voiced`: numbers and words, never the sound.
- Her settings are in `~/.config/noclip/duka.toml`. Setup's Duka tab writes the same file.

## Looks

`noclip-theme` changes colours, taskbar and live background: `noclip-theme --help`. A person finds it all in System Settings, *NoClip Look*. The whole programming interface is in
`/usr/share/doc/noclip/dbus-api.md`.

**Trust the programs' own help over this document** when the two differ.
