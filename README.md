<p align="center"><img src="images/noclipos.png" width="120" alt="NoClipOS"></p>

<h1 align="center">NoClipOS</h1>

<p align="center"><b>A gaming OS that installs itself around what you do. It can live next to your Windows.</b></p>

<p align="center"><a href="https://github.com/RGlabs84/noclipos/releases/latest"><b>Download</b></a> · <a href="#start-windows">Start Windows</a> · <a href="#first-start">First start</a> · <a href="https://noclip.rossgilsonlabs.dev">Website</a> · <a href="skills/noclipos/SKILL.md">Skill for AI agents</a> · <a href="CHANGELOG.md">What is new</a></p>

![The NoClipOS desktop](images/desktop.jpg)

NoClipOS is a Linux system for people who play games and people who make them. You pick a class, such as Gamer or Game Dev, and the installer downloads the apps that go
with it. Steam and Proton are always there, three games of ours are on the desktop, and Duka does what you tell her.

**It was made by a game dev who wanted one computer for playing and working, and an undo button for its updates.**

## Start Windows

**New in 0.3.0: one icon, and your own Windows runs.** The first time you choose your Windows ISO, and NoClipOS makes a Windows from it by itself, in a virtual machine. After that the icon starts
it.

- **With your graphics card, where the PC can.** Windows has the whole card while it runs and shows on the screen that is plugged into it. You shut Windows down, and NoClipOS has the card again.
- **In a window on every other PC.** There it has no 3D graphics: good for programs, not for big games.

**What you need:**

| | |
|---|---|
| **For Windows** | a Windows 11 ISO from Microsoft (64-bit) and your own licence: we give you neither · 64 GB of free disk · 8 GB of memory or more · virtualization switched on in the BIOS · internet at the first time |
| **For the card as well** | an NVIDIA card beside another graphics chip, such as the one in the processor · one screen plugged into the card, one on the other chip (a laptop's own usually is) · on a laptop, a second keyboard and a mouse |

**What does not work:** some online games with strict anti-cheat refuse every virtual machine; for those, install Windows next to NoClipOS. AMD and Intel cards stay with NoClipOS, and Windows runs in
a window. When the card goes over, some programs have to close, a browser for example: they are named first.

So far the card has been handed over on one laptop only. A Windows that is already on your disk is not touched.

## Why it is different

**It is set up for you, not for everybody.** Five classes, 155 apps, and you can change the list before anything is downloaded.

**Windows stays installed.** Pick *Install alongside* and drag the divider. The installer looks at Windows' drive first. When Windows is only asleep, locked with BitLocker
or due for a disk check, it leaves the drive alone and tells you what to do. It has made one real Windows smaller so far, on our own laptop, after Windows had checked its disk, and that Windows started
afterwards. One is not many: back up first.

**You can go back.** On btrfs, the default, a snapshot is taken before every update of the system. Pick one in the start menu, look around, and choose *Restore* to keep it.

**The program you are in goes first.** Thorium is our own build of the Linux kernel with a scheduler of our own. In the power mode Performance it gives the fast cores to
the window you are using, and builds and downloads move out of its way. A program that keeps your graphics card busy gets them too, a render for example, also when its window is not in front. It
knows no list of games. It is a prototype, and off until you turn it on.

**You can talk to it.** Press Meta + Space and say *open Steam*, *volume down* or *make it red*. Your voice is turned into text on your own
computer.

**It makes room for the game.** Duka sees how much graphics memory a game needs. She moves to the processor, or steps aside, and comes back afterwards.

## What it can do

| | |
|---|---|
| **Classes** | Gamer, Game Dev, Coder, Creator, Streamer. Pick one or several, and change the list |
| **Games** | Steam with Proton from the first start, Heroic, Lutris, itch, and mods, and emulators to add. *Duka mode* starts straight into Steam Big Picture for the couch (not yet tried on a real computer) |
| **Making games** | Godot, Unity, Blender, Krita, RenderDoc, Rider, VS Code, .NET and more |
| **Apps** | From Arch first, then the AUR (built without root after a risk scan), then Flathub. Proprietary apps come from their makers |
| **Duka** | Opens apps, starts games, changes settings and colours, answers out loud. Her brain is a model on your computer, the DLNE network, or nothing |
| **Colours** | One theme sets the taskbar, the live background and every colour. Change it by hand or tell Duka |
| **Several computers** | Pair two of them with a six-digit code and send the Firefox page or the game you are on across |
| **Servers** | [GhostHost](https://github.com/RGlabs84/GhostHost) machines at home, in a widget you can add to the desktop |

![Pick your class](images/class.jpg)

## Measured, not promised

| | |
|---|---|
| Counter-Strike 2 while 32 other programs keep every core busy | **281** frames a second with Thorium, **181** with the usual scheduler (average of three rounds on one laptop, Intel i9-14900HX, with 0.2.2; the other work got 84 % done) |
| The same game with nothing beside it | Thorium costs **2 to 3 %** of the frames |
| Making a Windows from its ISO, on that laptop | **11** minutes, with nobody at the keyboard |
| Handing the graphics card to Windows, and back, on that laptop | about **7** and **4** seconds |
| Requests in computer voices that Duka records from the first word to the last | **356 of 360**, soft and loud, with clicks and pauses before them |
| Requests her recommended model gets right | **43 of 50** (Qwen3.5 4B) |
| Automatic tests every version has to pass | **more than 1,300**, and whole installs and updates in virtual machines |
| NoClipOS's own packages, built twice and compared | **8 of 8** identical |

How we measured, with the numbers that did not turn out well: [measurements](MEASUREMENTS.md).

## Tested on

NoClipOS is made for any 64-bit PC with UEFI. This is what it has really run on so far, and it is a short list:

| | |
|---|---|
| **Computers** | ASUS ROG Strix G16 (Intel i9-14900HX, NVIDIA RTX 4070 Laptop), next to Windows, every day · virtual machines (KVM) |
| **Graphics** | NVIDIA with the open driver: GTX 16 and RTX 20 series and newer. AMD and Intel drivers are in, and Intel's draws the laptop's desktop |
| **Not yet** | AMD processors and graphics cards · desktops, also for Start Windows with the card · NVIDIA cards older than the GTX 16 series (not supported) |

**It runs on something that is not in this list, or it does not? [Tell us](https://github.com/RGlabs84/noclipos/issues), and it goes in.**

## First start

**It changes your disk. Back up what you cannot lose first.** *Erase disk* removes everything on that drive.

**You need:** a 64-bit PC with UEFI, Secure Boot off · 8 GB of memory or more · 64 GB of free disk or more · a USB stick of 2 GB or more · internet during the install,
about 3.5 GB plus your apps.

1. Download the ISO and `SHA256SUMS` from [the newest release](https://github.com/RGlabs84/noclipos/releases/latest), and check it:
   `sha256sum -c --ignore-missing SHA256SUMS`
2. Write it to the stick with balenaEtcher or Rufus (DD mode). On Linux: `sudo dd if=<the ISO> of=/dev/sdX bs=4M conv=fsync status=progress`. **Check the name twice.**
3. To keep Windows: turn off Fast Startup. If you use BitLocker, save your recovery key, turn BitLocker off, and wait until it has finished.
4. Start the PC from the stick. It opens straight into the installer.
5. Pick your class, your apps and Duka's brain, then the disk: *Install alongside*, a drive of its own, or *Erase disk*.
6. Restart when it says it is done, and play.

![It downloads the newest system while it installs](images/installing.jpg)

## Good to know

- It is early. One person makes it, and it has run on one real computer so far.
- The installer types in the US keyboard layout. The installed system uses the one you pick.
- Start Windows is new. It was tested with Microsoft's 90-day test version of Windows 11, not yet with the ordinary one or with Windows 10.
- Duka's own model can be slow without a graphics card. The built-in commands work without any model.
- **Do not install from the 0.2.0 ISO.** It left the system settings open to every program. An update closes them.
- **Do you have GhostHost machines? Update to 0.2.2 or newer.** Older versions could give their key away on your network. The changelog says what to do.

## The package repository

The release `repo-x86_64` is not a download. It is the signed pacman repository that the installer and every installed system read. Everything in it is signed with the
NoClipOS key, fingerprint `A517 2474 B0AB 096C 18D9  62C2 9D76 BBB4 3CCB B5B6`.

## Terms

Free to use, at home and in a business. This page has the downloads; the source is not public, and changed versions may not be published: [LICENSE](LICENSE.txt). Arch
Linux, the Linux kernel, KDE Plasma, Steam and the other programs keep their own licences: [THIRD-PARTY.md](THIRD-PARTY.md).

Found a security problem? [SECURITY.md](SECURITY.md). Anything else: open an [issue](https://github.com/RGlabs84/noclipos/issues).

<p align="center">Made by Ross Gilson / RGlabs</p>
