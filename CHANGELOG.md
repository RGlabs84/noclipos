# Changelog

## [0.3.1] - 2026-12-29

- **Thorium Kernel: programs that are tied to some fast cores (`taskset`) no longer wait beside free ones** while a game or a render has the fast cores. Found with a game server of our own. On a
  full laptop a step got 8 % quicker, and it was woken late less than half as often; with more room it gains more. By our calculations the game or the render loses less than half a percent.
- **Start Windows after an update, before the restart: the graphics card stays with Linux now.** An update can replace the Linux that is running; until the restart it cannot load any driver. In 0.3.0 the
  card left its driver then and found no other one: it was gone, and so was every screen on it, until the restart. Now the window asks you to restart first.
- Known, and not new: while Windows has the card, an update of Linux means the card comes back only with the next restart. The window says so.

## [0.3.0] - 2026-12-29

- **Start Windows.** A new icon. The first time you choose your own Windows ISO, and NoClipOS makes a Windows from it by itself. From then on the icon starts it.
  - On a PC with an NVIDIA card beside another graphics chip, Windows gets the card while it runs, and NoClipOS gets it back when you shut Windows down. When the card goes over, programs that
    cannot stay open are named first. On every other PC Windows runs in a window, and the icon tells you why.
  - For the card you need one screen plugged into it and one on the other chip (a laptop's own usually is), and on a laptop a second keyboard: its own stays with NoClipOS.
  - You need your own Windows licence: we ship no Windows and no key. Some online games with strict anti-cheat do not run in any virtual machine.
  - On an Intel PC with an NVIDIA card beside another graphics chip, new installs start Linux with `intel_iommu=on iommu=pt`: without it the card cannot be handed over. Updated systems are asked first. The way
    back: `sudo noclip-kernel share-card off`, then restart.
  - Programs inside Windows reach the internet, but nothing that listens only on your own computer.
  - Between Linux and Windows the card is without power for a second, both ways, where the PC can switch its slot off (most laptops with a second graphics chip). A card that hangs is brought back that way
    without a restart, and if Windows' driver does not start the card, the window says so and what to do.
  - A Windows you already have beside NoClipOS is never touched. Setup tells you before the install whether your PC can lend its card.
  - Duka can do it too: "start Windows", "shut down Windows". A sentence with Windows in it never switches off, restarts or locks this computer.
- **Super cores by use (Thorium Kernel, power mode Performance).** Whatever really works your graphics card gets the fast cores by itself, usually within 10 seconds, also when its window is not in
  front: a render, a local AI model, a game on the second screen. It gives them back about 10 seconds after it stops. The window you are in comes first, and Windows with a graphics card of its own counts
  as the window you are in. A laptop's sleeping graphics card is left asleep. Not tried yet on AMD's and Intel's own graphics cards.
- **The login screen runs without an X server.** The old one stayed behind your desktop, and could take the whole session down when a graphics card was announced again (a dock, or the card coming
  back from Windows). It counts from the next restart. To go back: a file `/etc/sddm.conf.d/90-x11.conf` with the two lines `[General]` and `DisplayServer=x11`.
- **With several screens, the login screen on your main screen has the keyboard at once.**
- **The keyboard light should come back when a sleep is stopped on its way** (not seen on a real keyboard yet). If the light went dark together with a sleep, or because KDE's power service died while it was dimming, nothing lit it again.
  A light you switched off yourself stays off.
- **Duka no longer opens by herself when you log out and in again.** Without a restart in between, her bar opened at the log-in and listened to the microphone for 8 seconds. Now it opens on the desktop
  only when you call her. The sound itself stayed on your own computer, but a sentence spoken in that moment was taken as a request.
- **Duka understands "please" and "thanks" at the end of a command.** The full stop that ends every heard sentence got in the way, so "volume up, please" went to her model instead of being done at once.
- **The installer's line about the disk** no longer covers the first line of the next step on a busy computer.

## [0.2.2] - 2026-12-25

- **Security: GhostHost nodes. NoClipOS could give away the key to your nodes.** In 0.2.0 and 0.2.1 any machine on your network that said it was a
  GhostHost node was sent your claim key, readable for everybody on that network. Now NoClipOS talks to your nodes over an encrypted connection that
  opens only to a machine that already holds your key. **This needs GhostHost 0.1.14 or newer on the node;** an older one is shown as "Update
  needed" and is told nothing. If NoClipOS 0.2.0 or 0.2.1 ran with your key, change the key on your nodes (`ghost-ctl newkey <address of every node>`, ghost-ctl 0.1.14 or newer), then run
  `noclip-ghost import-token`. You are only affected if you have a GhostHost node and its key is in your wallet.
- **Security: the GhostHost app in our package store was the old one,** which sends the key to your nodes unencrypted. It is GhostHost 0.1.21 now, with the widget. If you installed
  `ghosthost-fleet`, this update replaces it.
- **Setup shows the kernel that really starts next.** It asked as an ordinary user, who may not look into the boot folder, and always got the normal kernel for an answer.
- **The installer can make room next to Windows.** Pick "Install alongside" and drag the divider. It first checks Windows' drive, and leaves it
  alone, saying why and what to do, when Windows is only asleep (Fast Startup), locked with BitLocker, due for a disk check, damaged or too full.
- **The Runic Kernel is now called the Thorium Kernel** (`linux-thorium`). If you installed Runic, the update swaps it and keeps your choice of kernel.
- **Thorium Kernel (prototype): the way back works.** "Back to the normal kernel" left Thorium as the default, and just installing it made it the
  default too. Now only choosing Thorium does that, and the update repairs a menu that is in that state.
- **Thorium Kernel (prototype): it brings its own scheduler and thread director now.** Still off unless you turn it on (Setup, Duka tab, or `sudo noclip-kernel use thorium`).
  - In the power mode **Performance** the program whose window you are in gets the fast cores as soon as it works hard, and everything else moves to the slow ones. No
    list of games: it goes by what you are doing. In the other power modes, and on the normal kernel, all is as before.
  - **Teams of cores:** a program made for it can use several cores like one big one, and Thorium keeps them together and ready. `thorium-run --on ex:1 -- program` gives any
    program a pair of fast cores that no other such program gets. `thorium-director status` shows who has what.
  - What we measured, on one laptop (Intel i9-14900HX): Counter-Strike 2 with every core busy with other work ran at 281 frames a second instead of 181, the average of
    three rounds on one day (264 to 290 with Thorium, 127 to 230 with the usual scheduler); the other work got 84 % done of what it did before. With nothing else running
    Thorium cost 2 to 3 % of the frames. A team of eight cores did 2.8 times as many short jobs beside a busy machine.
  - Not known yet: AMD processors, other laptops, how long a battery lasts with it (on battery the cores keep their deep sleep). If its scheduler ever fails, the usual one
    takes over by itself.
  - Thorium's programs are free to use on NoClipOS and have a licence of their own; the part inside the kernel is GPL, with its source in the package.
- **The installer waits when the network drops**, also at its very first download, and says in plain words why it stopped.
- **Duka makes room by looking, not by rule.** She sees how much memory a game, or any other program, needs on the graphics card, and learns what each
  game takes. If there is room she stays where she is; if not, she moves to a small model on the processor's efficiency cores; if there is no room
  there either, she does the simple things and says so. Setup downloads that small model (1.2 GB) along on PCs with a graphics card and 12 GB of memory or more.
- **Duka answers sooner.** Her model starts loading when you open her bar, and what she has to know about your PC is read once and kept, not read
  again at every start. New: **Stay ready** in Setup's Duka tab keeps her loaded (off unless you turn it on; she rests on battery).
- **Duka hears whole sentences.** Two faults cut them up on every computer. The sound comes in pieces of an eighth of a second, and she took the pause between two pieces
  for silence and wrote silence into your sentence, so "Open Spotify" could arrive as "Oh". And the filter that cleans up your voice got slower the longer the computer
  ran, until parts of a sentence were lost beside a busy processor. The microphone test in Setup did not show it.
- **Duka closes when she is done,** after volume, colours, Wi-Fi and the like too, not only after opening something. She stays for a question or an answer you have to read.
- **Duka hears the first word, and waits for you.** She said "Listening" about half a second before her microphone was awake, so "Open Spotify" arrived as "Spotify".
  Now the bar says "One moment…" until she really hears. And she no longer stops listening because of a key click or a creaking chair while you take a breath: in our
  test with 360 spoken requests she used to get 183 whole, now 356. If she hears a noise and no words, she goes on listening.
- **Duka hears you in a virtual machine.** There more than half of every sentence was missing, so whoever tried NoClipOS in one had a Duka who understood nothing.
- **Closing Duka and opening her again right away works.** The second time she heard nothing while she was still busy with your last sentence, and a late answer could close the bar
  you had just opened. When you close her, her microphone goes off at once.
- **Duka speaks with a woman's voice by default** (Cori). A voice you picked yourself stays; the old one, Northern English Male, is still in Setup's Duka
  tab and is the lighter choice for a slow PC.
- **Duka's brain is one Rust worker now** (`duka-braind`). Her language model, hearing and voice run in it. Switching between the local model, DLNE and Off applies at once, a server address of your own is never overwritten, and when her
  model crashes or stalls she says so and recovers on the next request. On a computer without a graphics card she can answer now: the first
  question is finished in the background instead of being thrown away after 8 seconds each time.
- **Duka understands free sentences again with the Qwen 3.5 models.** They thought out loud until their time was up and never got to the answer.
- **The installer sees NVIDIA cards.** It said there was no graphics card and suggested Duka's weakest model, because the driver is not on the stick.
- **Setup recommends the best of the small models we tested at Duka's job,** Qwen3.5 4B (43 of 50 requests right in our test), not the biggest one that fits; without a
  graphics card Qwen3.5 2B instead of the weakest one.
- **Duka can use DLNE.** She was built without support for secure connections, so choosing DLNE never worked in 0.2.0 and 0.2.1.
- **Duka tells you about a new NoClipOS within about an hour**, on battery too; it took up to 6 hours.
- **ASUS laptops with an Intel processor: the power limit you pick in ASUS' tool now really applies.** The firmware could keep the
  processor far below it. On battery and on USB-C chargers the firmware decides, as before. `noclip-cpu-limit status` shows both values.
- **What you pick in the wallpaper or orb settings stays** when you change colours or themes, unless the theme really differs there.
- **Handoff:** you can name your device (`noclip-session name`), and Handoff only listens on the network while you have a paired device or are
  pairing.
- **Your Wi-Fi password is no longer visible to other programs** while the installer connects.
- **A wrong orb shader or speed is refused with a reason** instead of breaking the theme.
- **Boot menu:** a typo in `limine-globals.keep` is reported, and every boot setting NoClipOS changes has a documented way back.
- **Desktop defaults update with the system** and never overwrite files you edited.
- **Setup shows your real Duka shortcut**, and several confusing labels are fixed.

## [0.2.1] - Shut the Door (2026-12-22, ISO and repo)

- **Security: 0.2.0 installs left `/etc` open.** On a computer installed from the 0.2.0 ISO, any program could change files in
  `/etc` without a password. The update closes them by itself and says so; what is in the files is not touched. Systems
  installed before 0.2.0 do not have the problem. No package with such files can be published any more.
- **The clock is right from the first start next to Windows.** The installer now sets the hardware clock itself; before,
  the time was hours off until the network corrected it.
- **Icon taskbar in every theme.** RG://LABS showed window titles and there was no way back. NoClip Look has a new
  **Taskbar** choice: icons, or icons with window titles.
- **Changing colours or presets keeps auto-hide.** It used to switch it off.
- **"Use live background"** in NoClip Look changes only the wallpaper; the taskbar and colours stay.
- **The Duka microphone is in the volume menu** from the first login, like any other microphone, and stays there.
- **Duka opens on your main screen**, and moves when you plug in, unplug or change it.
- **Notifications stay on the screen and fade.** They no longer hang over the edge beside a wide or hidden taskbar, and one
  whose app asks never to expire fades too (it stays in the list). Critical ones wait for you.
- **Print Screen takes a screenshot** with the app you picked in Setup. A shortcut of your own is kept.
- **The keyboard light is on** after a new install, at the middle level; after that your choice is kept, off included.
- **The installer names what it is doing to the disk** instead of an empty bar.
- **The code rain in the installer** shows its letters again; half of them were empty boxes.
- **Runic Kernel (prototype)** is now based on Linux 7.3.9.
- **Duka's voices and models are fixed to exact versions**, so a change at their source can no longer break a download.

## [0.2.0] - Next to Windows (2026-12-20, ISO and repo)

- **NoClipOS installs next to Windows.** Two ways: on the same drive (make room from Windows first: Disk Management,
  Shrink Volume; then pick "Replace a partition" and click the free space), or on a second drive ("Erase disk" on that drive only). The installer
  says how before the disk page when it finds Windows, including Fast Startup and the BitLocker recovery key.
  Windows' files and its own boot entry are never changed: on a shared drive NoClipOS reuses Windows' EFI partition
  for Limine's small files only (it never replaces the firmware's fallback loader there), and keeps kernels and
  snapshot kernels on its own 4 GiB `/boot` partition. The boot menu then lists NoClipOS and Windows, shows for 5
  seconds and starts whatever you picked last; a menu setting you change yourself is kept. NoClipOS keeps the clock
  in local time when Windows is there, so neither system shows the wrong time after a switch.
- **New install layout (every new install):** EFI partition at `/efi` (512 MiB on an empty drive), kernels on a
  FAT32 `/boot` (XBOOTLDR), Btrfs root. Installed systems keep their layout.
- **GhostHost nodes on your desktop.** NoClipOS finds the GhostHost servers on your network (new `noclip-ghostd`,
  CLI `noclip-ghost`). Ask Duka "how are my servers", "any alerts on my servers", "what is waiting for my approval" or
  "restart the valheim server on node-a" (she asks "yes?" first for stop and restart, and the node may still hold the
  change for you). Duka never approves anything herself: held changes wait for you in the new **Nodes** panel applet,
  where you approve or reject them. Claim keys live in the KDE wallet. The **GhostHost Node Fleet** app (`ghosthost-fleet`
  in [noclip]) is the full controller.
- **The installer no longer preselects "Erase disk".**
- **Settings can go back to their defaults, and edited presets keep getting updates.** NoClip Look (System Settings)
  has a "Reset to defaults" row for the island, the live background, the Duka orb, and layout and sizes; each asks
  first and leaves the rest as you have it (new D-Bus method `ResetSection`, CLI `noclip-theme reset`). Setup's Duka
  tab has RESET TO DEFAULTS (press twice) for when she talks, her voice, the microphone and the update mode; start-up
  and kernel stay as you picked them. A preset you edited used to miss every later theme update: now each update
  reaches every setting you never changed, and the ones you did change stay yours (copies from earlier versions:
  anything that differs from the current preset counts as yours).
- **Full upgrade** to current Arch: every NoClipOS and AUR package in [noclip] rebuilt, Rust and .NET dependencies
  updated. The installer carries a fix for this month's KPMcore, which would otherwise have formatted `/boot` and
  the root as ext4 (found in the 0.2.0 install tests, `docs/VM-TEST-0.2.0.md`).
- **Every NoClipOS tool is Rust now.** The Python programs (session tools, installer helpers, build and splash tools)
  were rewritten in Rust; NoClipOS no longer needs Python.
- **Runic kernel (prototype, opt-in).** `linux-runic` in [noclip]: a kernel built for current CPUs (x86-64-v3) with
  the slow-path options cut. Setup's Duka tab turns it on, and back off, under KERNEL; the stock kernel stays
  installed and in the boot menu either way. See `docs/RUNIC-KERNEL.md`.
- **Fewer surprises in Setup.** SKIP setup, UPDATE ALL and changing the update mode ask for a second press; a Duka
  session config with a missing line starts the login screen instead of failing; NVIDIA boot options are only set
  when an NVIDIA card is found.

## [0.1.20] - 2026-11-22, repo

- **Screens on different scales no longer make games click in the wrong place.** With two screens on different scales
  (say a laptop panel at 105% and a monitor at 100%), Plasma tells X11 programs, which includes most games, that the
  100% screen is bigger than it is, so a click lands off target, further off toward the bottom-right. The new
  `noclip-scale-guard` (Plasma autostart) looks at login, after a wake and when a screen is plugged in. When the
  screens differ, it switches System Settings > Display > Legacy applications (X11) to "Scaled by the system" once and
  says so in a notification. Every screen keeps the scale you chose; X11 programs look slightly softer on a fractional
  scale; the setting applies after you log out and back in once. Each set of screens is handled once
  (`~/.local/state/noclip/screen-scale`), so a choice you make later in System Settings stays.
  Optional: with `match-scales = yes` in `~/.config/noclip/scale-guard.conf`, it instead puts every screen on the main
  screen's scale at once, when that is a whole number (1x, 2x), and lays the screens out again so none overlap; it
  falls back to the setting above otherwise. `noclip-scale-guard --check` shows what it would do and changes nothing.

## [0.1.19] - 2026-11-21, repo

- **Every screen gets KWin's "prefer accuracy" colour setting, once.** KWin starts every screen on "prefer efficiency
  and performance"; on the owner's laptop "prefer accuracy" is what made the panel look right. `noclip-undim` now
  switches each screen to "prefer accuracy" the first time it sees it: at login, after a wake, or when a monitor is
  plugged in. KWin keeps the setting with that screen, so an external monitor keeps it whether or not it is connected
  at the next boot. Each screen is done once (`~/.local/state/noclip/screen-accuracy`), so if you change it back in
  System Settings, your choice stays.

## [0.1.18] - 2026-11-21, repo

- **The keyboard light comes back on after waking from sleep, and stays on at the next boot.** Plasma's idle dim also
  switches the keyboard light off, and Plasma keeps the level to go back to only in memory. When `noclip-undim`
  (0.1.17) restarted Plasma's power manager to clear a stuck screen dim, that level was lost: the keyboard stayed
  dark, and a shutdown soon after saved it as off, so the next cold boot came up dark too. Now, after such a restart,
  a keyboard light that reads 0 gets back the level it had before it went dark (from `noclip-kbd-light-watch`'s
  record), set through UPower like Plasma's own slider. A light you switched off yourself just before a stuck dim
  comes back on with it.

## [0.1.17] - 2026-11-21, repo

- **Screens no longer stay dim after waking from sleep.** On Plasma 6.8.3, Plasma's power manager (PowerDevil) dims
  every screen to 30% just before the idle suspend, and after the wake it never undid that dim: the brightness slider
  said 100% while the laptop panel and any external monitor stayed dark (the laptop backlight read 31 of 100).
  Turning the monitor off and on did not help. The new `noclip-undim` (Plasma autostart) checks every screen a few
  seconds after each wake and each screen Plasma adds, and when one is still dimmed it restarts PowerDevil, which
  clears the dim. It restarts it at most once a minute and leaves a Plasma without this bug alone.
  `noclip-undim --check` shows what it would do and changes nothing.

## [0.1.16] - 2026-11-21, repo

- **Your wallpaper, colour scheme, Plasma style and panel edits now survive a reboot.** `noclip-themed` used to apply
  the whole theme at every login. That switched every desktop back to the code rain, re-applied the NoClip colour
  scheme and rebuilt the island panel, so choices made in Plasma came back as the defaults after each boot. Now it
  keeps a record (`~/.local/state/noclip/theme-applied`) and applies only the parts whose theme content changed. A
  colour change recolours the code rain but leaves a wallpaper you picked yourself alone. Only choosing a background
  scene in NoClip switches back to the code rain. Accounts themed by an earlier version are recorded as already
  applied, so the update itself resets nothing. To re-apply everything, delete that file and log in again.
- **Switching modes no longer changes your start-up session or turns autologin back on.** Steam's "Switch to
  Desktop", "Return to Duka Mode" and Duka's mode commands are now one-time: the next boot starts the session you
  chose in Setup, not the one you last switched to. If you turned autologin off, a switch takes you to the login
  screen with the other mode already selected. The `plasma-*-persistent` names still change the start-up session, as
  on SteamOS.
- **Privacy: a muted microphone stays muted.** The Duka microphone (your default input) used to be unmuted by
  `noclip-duka-mic` at every login and whenever any app opened a microphone, and by Duka before every listen. Now only
  its level is kept at 100%, and the mute is yours. If you ask Duka something while muted, she says "Your microphone
  is muted. Unmute it, or type instead."
- **Steam shortcuts you delete stay deleted.** `noclip-steam-shortcuts` used to re-add, at every login, any preloaded
  game it could not find by its Exe, and to add a second copy of one whose target you changed. Now each entry is added
  at most once per Steam account (`~/.local/state/noclip/steam-shortcuts/<account>.json`). On the update, an account
  that already had NoClipOS shortcuts keeps the ones you removed removed, and a newly shipped game is still added once.
- **Boot menu settings are defaults, not forced.** Kernel updates, splash changes and snapshot syncs used to rewrite
  `timeout`, `quiet`, `terse`, `interface_branding` and `interface_help_hidden` in `/boot/limine.conf`. Now any value
  you change or delete is kept: NoClipOS records what it wrote and updates only keys still holding its own value. To
  stop NoClipOS touching them at all, create an empty `/etc/noclip/limine-globals.keep` (or list the keys to keep).
  Updated systems get the new hook from noclip-core while their `/etc` copy is the untouched original.
- **Setup no longer comes back at every login after a failed install.** "Close Setup" on the failure page now
  finishes first-run Setup (so Duka mode's Steam is no longer held back) and keeps your picks in
  `~/.config/noclip/retry-selection.json`. Open NoClip Setup (or "Change my loadout") from the app menu and it starts
  on the ready check with them; a successful install clears them.
- **The panel colour step no longer overrides your own sRGB choice.** KWin saves "sRGB" the same way whether it is
  its default or your pick, so on systems installed before 0.1.15 `noclip-panel-color` switched a chosen sRGB to EDID
  after the update. Now it switches only on accounts where KWin's screen settings were first written this boot (a
  new account); an updated account just records its panels. A firmware or kernel change to the same panel's EDID no
  longer switches it again, and `--check` says why it acts or not.
- **Performance mode survives a reboot.** The CPU scheduler mode now follows the saved power profile (Performance =
  Gaming, Power saver = PowerSave, Balanced = the configured default), set by a root service
  (`noclip-perf-sync.path`) at boot and whenever the profile changes, including from Plasma's battery applet. Before,
  the scheduler went back to Auto at every boot while the power profile stayed on Performance, and switching it from
  Duka asked for an admin password, or failed silently in Duka mode.
- **Choosing a Duka model keeps your own `llm.conf` lines.** `SetModel` used to rewrite all of `/etc/noclip/llm.conf`,
  dropping a hand-set `NOCLIP_GPU=` and any comments. Now it replaces only `MODEL_ID`, `MODEL`, `CTX` and `NGL`.

## [0.1.15] - 2026-11-21, repo

- **Laptop screens look brighter and crisper.** KWin starts every screen on its sRGB colour profile. On a laptop that
  left the built-in panel dim and soft: on the owner's laptop, switching it to the panel's own profile (EDID) made it
  "def brighter and more crisp". At the start of a Plasma session, `noclip-panel-color` now gives each built-in panel
  (eDP, LVDS, DSI) its EDID profile, once per panel, and only when the EDID carries believable colour data (valid
  checksum, red, green, blue and white where a real panel puts them). External monitors and panels with a blank EDID
  stay on sRGB. A choice made later in System Settings is never undone. `noclip-panel-color --check` shows what it
  would do.
- **The keyboard light no longer comes up dark on every boot.** systemd saves the keyboard light at shutdown and puts
  it back at boot, but Plasma switches the light off on the way down, so the saved level was always 0. A keyboard light
  that is off at shutdown is no longer saved, so the last lit level comes back. Screens and other lights are saved as
  before.
- **ASUS laptops: firmware adaptive brightness is switched off at boot.** It dims the panel below what the system
  asks for, and Linux has no light-sensor driver to brighten it again on these laptops, so the screen stayed dark at
  100%. A udev rule matches only ASUS's firmware device; a value saved with asusctl still wins, because asusd starts
  later.

## [0.1.14] - 2026-11-20, repo

- **Changing colours no longer asks for your password, and can no longer lock you out.** The rule that lets the
  login screen take your colours without a password was never loaded: its file had `--` inside an XML comment,
  which makes the file invalid, and polkit skips invalid files without a word. pkexec then asked for the admin
  password on every colour change, and three dismissed prompts locked the account for 10 minutes (pam_faillock), so
  even the right password failed. The file is fixed, a test now checks every installed XML file for this, and
  noclip-themed stops asking for the rest of the session after one refusal. Under pkexec, `noclip-theme` now runs
  only the login-colours command.
- **Duka understands colours.** "Make it red", "change colors to polar blue and neon orange" (the second colour
  goes to the second accent and the island rim), "set colors to #ff3040", "use the Raven theme", "reset the
  colours", "save this as my theme Sunset". "Theme color" or "change the colours" on their own open NoClip Look.
  About 50 colour names with neon, dark, light and polar/ice modifiers. The same `theme` tool is offered to Duka's
  brain. New commands: `noclip-theme recolor`, `use`, `reset-colors`, `save-as`, `delete`.
- **Presets of your own.** NoClip Look has "Save as new preset…": the current look (colours, background, island) is
  kept under your name and becomes the active theme, so later changes go into your preset and never into Raven
  Iron, RG://LABS, Night Glass or DLNE. Your presets are marked "Yours" and have a delete button. On D-Bus:
  `SaveAs`, `DeleteTheme`, `ListCustomThemes`.
- **Duka's brain answers in about a second, not never.** noclip-llama ran at SCHED_IDLE priority, which starved the
  model's CPU threads whenever anything else was busy: prompts read at under 1 token/s and every request passed the
  8 s timeout. Measured on an RTX 4070 laptop: a short request went from 19.5 s to 0.5 s (prompt 0.9 → 64 tokens/s,
  writing 9 → 62 tokens/s). It now runs at normal priority with nice 10, and still never during a game.

## [0.1.13] - 2026-11-18, repo

- **NoClip Look in System Settings.** Colours & Themes now opens with "NoClip Look" (new package noclip-settings,
  pulled in by noclip-look): preset cards with their real colours, an accent picker and a background-darkness slider
  that restyle the desktop as you go, every one of the 17 colours under "Fine-tune every colour" with "Reset to theme
  colours", and the live background scene and speed. The quick colours come from one ramp (`SetRamp`, new in
  os.noclip.Theme1 with `GetThemePalette`, `ListThemeNames` and `ResetColors`): always a dark theme, text kept
  readable (4.5:1, muted text and accents 3:1). `noclip-theme ramp '#ff3040'` previews a ramp without writing it.
- **Five new live backgrounds** beside the code rain, all in the theme's colours: Neon circuit (DLNE traces with
  travelling light pulses and chips), Synthwave grid, Ember drift (Raven Iron sparks over blade-cut panels), Aurora
  and Warp. Pick one in NoClip Look or with `background.style` in theme.toml; `background.speed` (0.25-2.0) sets the
  pace of any of them. One shader each, as light as the rain.
- **The wallpaper pauses when a window covers it.** It never stopped animating, so with nothing running plasmashell
  used 17% of a core drawing a desktop no one could see. It now stops while a maximized or fullscreen window covers
  its screen, and runs at 20 fps at most on battery.
- **NoClipOS no longer looks like a light theme in System Settings.** Its Global Theme had no preview images, so the
  theme list showed a blank, bright card for it; it now shows the island over the code rain.

## [0.1.12] - 2026-11-18, repo

- **Duka hears you again.** Her "Duka microphone" is a virtual input, so its own volume slider is pure attenuation
  applied after her noise and gain processing. Something (an app's automatic gain control, a stray slider) had left it
  at 19%, -43 dB: whisper got a peak of 18 out of 32768, and every request since 2026-11-17 ended "I didn't hear
  anything", while dictation in other apps (which read the real microphone) worked at the same voice level.
  - duka-voiced puts the Duka microphone back to 100% and unmuted before every listen (and logs when it had to),
    checks the mute of the microphone it really records instead of the system default, hears quieter voices (the
    lowest level it counts as speech is now -46 dBFS, was -38), lifts quiet recordings before transcribing, and logs
    the room and loudest levels when it hears nothing.
  - `noclip-duka-mic list` shows the Duka microphone's own level; `apply` restores it.
- **"Duka microphone" shows in the volume applet.** Plasma hides virtual inputs by default, so it was missing from
  the input list. `noclip-duka-mic plasma` (run at login) turns on "Show virtual devices" once per applet; turning it
  off again sticks. In Setup, the toggle now says "Use the Duka microphone".
- **Apps Duka opens are normal apps.** They used to start as children of duka-routerd and inherited its service: the
  no-new-privileges flag (no `sudo` or password prompt worked in anything Duka opened, VS Code's terminal included),
  the OOM score of Duka's slice (killed first when memory runs low), and part of its cgroup (killed when the router
  restarted). They now start as their own units in app.slice, like apps from the launcher. The same for apps and
  games noclip-sessiond opens from another device.
- **pkexec works from Duka's services.** `LockPersonality=yes` in a user unit silently turns on no-new-privileges, so
  "Duka mode" / "desktop mode" by voice could not work, and the login screen never took the theme's colours
  (`pkexec must be setuid root` at every login). Removed from duka-routerd and noclip-themed (noclip-sessiond, which listens on the network, keeps it).
- **Audio threads get realtime priority.** rtkit was never installed, so PipeWire and WirePlumber ran their audio
  threads at normal priority ("RTKit ServiceUnknown" at every login). noclip-core now depends on it, and the ISO
  ships it: fewer crackles and HDMI resyncs under game or build load.
- **Duka's bar draws on the integrated GPU** (`WGPU_POWER_PREF=low`): it held 34 MiB on the NVIDIA GPU and kept it
  awake, and each frame crossed GPUs to reach KWin.
- `noclip-bench` turns core dumps off for the games it runs (101 Xonotic dumps had piled up to 4 GB).
- All NoClipOS packages move to 0.1.12.

## [0.1.11] - 2026-11-18, repo

- **AUR apps never get stuck behind their own package.** One app often sits in the AUR under several names (`gale`
  built from source, `gale-bin` repackaged from the release, sometimes `-appimage`), each kept by someone else. Gale
  1.24.0 came out on 2026-11-17 and `gale-bin` stayed at 1.23.3: Gale said "update available", Duka said "up to date",
  and `yay -S gale` ran into gale-bin's files. Now NoClip looks at every released flavour of an AUR app (never `-git`)
  that points at the same upstream page:
  - **Installing** (Setup, and the first-boot app picks) builds the newest flavour, so a fresh install never starts
    out of date.
  - **Updates** list the newer flavour as the app's update ("Gale 1.23.3 -> 1.24.0"). Installing it builds the new
    flavour, removes the old one (plain `pacman -R`: if anything needs it by name, nothing changes), installs the new
    one, and puts the old one back from its last build if the new one will not install.
  - **Setup** counts a swapped flavour as the app being installed, and removing the app removes whichever flavour is
    there.
  (noclip-pkgd: `aur::flavours`, `fresher_flavour`, `prefer_fresher`; `Upd.replaces`; `Snapshot::installed_flavour`.)
- All NoClipOS packages move to 0.1.11; no other changes.

## [0.1.10] - 2026-11-15, repo

- **Games run on the fast cores.** On CPUs with two kinds of cores (Intel P-cores + E-cores, AMD Zen 5 + Zen 5c),
  Duka keeps a running game on the fast ones. Measured on an i9-14900HX laptop with Xonotic: a game that landed on
  the E-cores ran ~25% slower (536-546 FPS against 695-727 on the P-cores). With a build loading every core, the game
  got 7% more FPS (318 against 296), 22% better 1% lows (55 against 45) and 55% better 0.1% lows (29 against 19);
  with nothing else running it is unchanged. Steam, Proton and Wine games are covered; a game you limited yourself
  (taskset, a launcher option) is left alone; CPUs with one kind of core are untouched. Turn it off with
  `game_cores = false` in `~/.config/noclip/duka.toml`. (duka-routerd, `gamecores.rs`.)
- All NoClipOS packages move to 0.1.10; no other changes.

## [0.1.9] - 2026-11-15, repo

- **Pick what to update.** Duka's update bubble now says what is waiting, and "Install now" opens a list: the system
  updates (Arch packages, every one listed with its old and new version; they install together, because updating
  only some of them can break the system), then AUR apps and Flathub apps, each with its own tick box. Ticking an AUR
  app includes the system updates, since AUR apps are built against an up-to-date system. What you leave unticked
  stays waiting. (noclip-pkgd: `UpdateSelected`, `noclip-pkgctl update --system --aur NAME --flatpak APP`; the
  pending list carries every item.)
- **Duka's bubble moved off the island**: it sits centred in the empty space to the left of the island, level with
  it, 20% bigger, and nothing covers it any more. Size and placement are orb settings (`bubbleScale`,
  `bubblePlacement`). New updates show up within 2 minutes instead of 10.
- **Notifications match**: NoClipOS draws its own notification popups (new package noclip-notifications, KDE's
  notifications applet under the id `os.noclip.notifications`), centred in the empty space to the right of the
  island, 20% bigger. History, Do Not Disturb, file transfers and replies are unchanged. If Plasma is updated before
  this package is rebuilt for it, KDE's own notifications take over by themselves.
- **No more silent updates**: until this computer had its NoClipOS licence, the Duka check timer installed every
  update on its own, with no prompt. It now only fetches the licence (`DukaLicence`); updates wait for your pick.
  The update at the end of an install is unchanged.

## [0.1.8] - 2026-11-15, repo

- **0.1.7 is proven on real hardware** (test 4): a full Erase-disk install from the `v0.1.7-m1` ISO on a hybrid
  Intel + NVIDIA laptop, booting with the splash every time.
- **Flathub apps start right away on the first boot.** NoClipOS leaves NetworkManager-wait-online off (it slows every
  boot), so the network counted as "online" before the connection had an address; the first Flathub attempt failed on
  DNS and waited three minutes for its retry. `noclip-loadout-finish` now waits (up to 2 minutes) until Flathub itself
  answers, and retries every minute instead of every three. (noclip-core: `/usr/lib/noclip/noclip-wait-online`.)
- **Installer splash** (source only, ships with the next ISO): the live installer also ends the boot splash with a
  plain `plymouth quit`, as 0.1.7 does before the login screen.
- All NoClipOS packages move to 0.1.8; no other changes.

## [0.1.7] - 2026-11-15, ISO `v0.1.7-m1` + repo

- **Boot-splash hang fixed for real.** 0.1.6-2 ended the splash before the login screen started its display server,
  but kept the splash's last frame on screen while doing it, and the display server still froze while checking the
  graphics (6 of 6 boots with the splash hung on a hybrid Intel + NVIDIA laptop). The splash now hands the screen back
  completely before the login screen starts; every boot since has reached the desktop, warm and cold.
  (noclip-core: `noclip-splash-handoff --before-sddm` uses a plain `plymouth quit`.)
- Everything from the 0.1.6-2 repo updates below, now in the installer download too.
- All NoClipOS packages (core, setup, look, installer) move to 0.1.7.

### Repo updates between 0.1.6-2 and 0.1.7 (2026-11-15)

- **noclip-installer 0.1.6-3:** KDE's file indexer (Baloo) is off by default. It read every file in the home folder in
  the background and made the desktop hitch. Turn it on in System Settings > Search.
- **noclip-look 0.1.6-2:** the code-rain wallpaper ran its animations at the screen's full refresh rate (165 Hz on a
  gaming laptop), which made KWin drop frames. It now runs on one capped clock: 30 fps by default, 5 to 60 in the
  wallpaper settings.
- noclip-core 0.1.6-3 was built (the splash fix above) but never published; it became 0.1.7.

## [0.1.6-2] - 2026-11-15, ISO `v0.1.6-2-m1` + repo

- **Boot-splash hang, first attempt.** On 0.1.4 and 0.1.6 the splash stayed up while the login screen started, and
  on some computers the login screen froze. The splash now ends before the login screen's display server starts.
  *Correction:* this was not enough on the hybrid Intel + NVIDIA test laptop; see 0.1.7.
- **First boot goes to Desktop mode,** not Duka mode: Steam's first-run update showed a black screen for about 75 s.

## [0.1.6] - 2026-11-15, ISO `v0.1.6-m1`

- Every app is available in the installer again (it no longer asks the offline USB stick what it can install).
- The installer updates itself from `[noclip]` right after you get online.
- One missing app no longer stops the install; Setup offers it again at first login.
- Tests check the files the installer and Setup hand each other.

## [0.1.4] - 2026-11-15, ISO `v0.1.4-m1`

- Installer class cards no longer flicker; clicks land where you click.
- No everyday app is forced on you: pick at least one of each kind, simple to power-user. 159 apps in new sections.
- New boot splash (rune rain, Duka's orb, NOCLIPOS) that stays up through login, and a new shutdown screen.
- The splash screens update with the rest of the system.

## [0.1.3] - 2026-11-15, ISO `v0.1.3-m1`

- Installs over Wi-Fi: the installer opens on its Wi-Fi page instead of waiting for a cable.
- Duka settings in NoClip Setup (brain, voice, microphone, shortcut, updates, start mode).
- Echo and noise cancelling microphone by default, with level setting and a mic test.
- Duka announces updates from her orb.
- Pick your browser; Firefox is no longer built in.
- The system calls itself NoClipOS with its version.

## [0.1.1] - 2026-11-14, ISO `v0.1.1-m1`

- Loadout picking walks through every app section and ends with a review.
- Install progress split into four phases.
- Duka's voice and model run on the dedicated GPU on two-GPU laptops (well under a second instead of ~11 s).
- Start menu on the island taskbar (tap Meta).
- Duka mode starts on the GPU that drives the screen, or drops to Desktop mode instead of a black screen.

## [0.1.0] - 2026-11-14, ISO `v0.1.0-m1`

First public build, M1 prototype: network installer with classes and loadouts, Duka voice assistant, Duka mode and
Desktop mode, Steam with Proton, itch.io and Raven Iron Games' titles, snapshots before every update with rollback
from the boot menu, and drivers fitted to the hardware.
