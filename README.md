<!-- README schema v3 -->
<!-- README schema v3.1 -->
<!-- README schema v4 -->
# 🕹️ NoClipOS

![ᚱ NOCLIPOS · CHOOSE YOUR CLASS](https://img.shields.io/badge/NOCLIPOS-CHOOSE_YOUR_CLASS-0e7490?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNMyAxM1YxTDggNEwzIDdMOCAxMyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjN2FiMmMxIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B) ![VERSION · 0.2.1](https://img.shields.io/badge/VERSION-0.2.1-8b1e1e?style=for-the-badge&labelColor=1b1b1b) ![BASE · ARCH LINUX](https://img.shields.io/badge/BASE-ARCH_LINUX-1f4e79?style=for-the-badge&labelColor=1b1b1b) ![STATUS · EARLY](https://img.shields.io/badge/STATUS-EARLY-b8860b?style=for-the-badge&labelColor=1b1b1b)

| 💿 **1.3 GB** | 🎮 **5** | 📦 **159** | 🪟 **Yes** |
|---|---|---|---|
| installer | classes to pick | apps in Setup | keeps your Windows |

*You were told the wall was solid. You typed one word, and walked through it.*

### A gaming OS that installs itself around what you do.

Pick a class, and the installer downloads the apps that go with it. Steam and Proton are always there, three games of ours are on the desktop, and Duka does what you tell her.

It installs next to Windows or on its own disk, takes a snapshot before every update, and lets you go back from the start menu when an update goes wrong. Website: https://noclip.rossgilsonlabs.dev

![NoClipOS desktop with code rain, four desktop icons and a floating taskbar](https://raw.githubusercontent.com/RGlabs84/noclipos/v0.2.1/screenshots/01-desktop.jpg)

*The first start: your games, the live background, the icon taskbar.*

---

![ᛞ NEW IN 0.2.1 · SHUT THE DOOR](https://img.shields.io/badge/NEW_IN_0.2.1-SHUT_THE_DOOR-8b1e1e?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNMSAyVjEyTDkgMlYxMkwxIDIiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2JmODM4MyIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPjwvc3ZnPg%3D%3D)

**A security fix, so update.** Installing from the 0.2.0 ISO left the system settings folder open to every program on the computer. The update closes it by itself. Installs from before 0.2.0 were never affected.

**Icon taskbar in every theme.** NoClip Look now has a switch between icons and icons with window titles, and changing colours keeps auto-hide on. **Use live background**, on the same page, changes only the wallpaper.

![NoClip Look settings page with presets, colours and the taskbar choice](https://raw.githubusercontent.com/RGlabs84/noclipos/v0.2.1/screenshots/02-noclip-look.png)

*Taskbar: icons, or icons with window titles.*

**Duka's microphone is in the volume menu** from the first login, and she opens on your main screen.

![Volume menu listing the Duka microphone among the input devices](https://raw.githubusercontent.com/RGlabs84/noclipos/v0.2.1/screenshots/03-volume-menu.png)

*The Duka microphone, listed like any other.*

**Notifications stay on the screen and fade**, even when an app asks for them to stay. Critical ones wait for you.

![Three notifications stacked in the bottom right corner of the desktop](https://raw.githubusercontent.com/RGlabs84/noclipos/v0.2.1/screenshots/04-notifications.png)

*Whole, even with the taskbar hidden. The top two fade, the critical one stays.*

- **Print Screen takes a screenshot** with the app you picked in Setup.
- **The installer names each disk step** instead of showing an empty bar, and the clock is right from the first start next to Windows.

---

![ᚾ BEFORE YOU INSTALL · READ THIS](https://img.shields.io/badge/BEFORE_YOU_INSTALL-READ_THIS-b8860b?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNNSAxVjEzTTIgNUw4IDkiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2Q3YmM3OCIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPjwvc3ZnPg%3D%3D)

| You need | |
|---|---|
| PC | 64-bit with UEFI, Secure Boot off |
| Memory and disk | 8 GB of memory, 40 GB of free disk or more |
| USB stick | 2 GB or more |
| Internet | during the install: about 3.5 GB plus your apps |

**It changes your disk. Back up what you cannot lose first.** To keep Windows: shrink a drive in Disk Management, turn off Fast Startup, save your BitLocker recovery key, then pick *Replace a partition* in the installer and click the free space. *Erase disk* removes everything on that drive.

Download the newest ISO from [Releases](https://github.com/RGlabs84/noclipos/releases), check it against `SHA256SUMS`, and write it to the stick with balenaEtcher or Rufus.

![Installer stage with download progress, speed and an overall percentage](https://raw.githubusercontent.com/RGlabs84/noclipos/v0.2.1/screenshots/05-installing.jpg)

*It downloads the newest system while it installs.*

---

![ᚲ I · CLASSES](https://img.shields.io/badge/I-CLASSES-0e7490?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNOCAyTDMgN0w4IDEyIiBmaWxsPSJub25lIiBzdHJva2U9IiM3YWIyYzEiIHN0cm9rZS13aWR0aD0iMi40IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48L3N2Zz4%3D)

| Class | You get |
|---|---|
| **Gamer** | every store, mods, emulators, music, capture |
| **Game Dev** | engines, 3D, art, audio, debuggers, AI help |
| **Coder** | editors, languages, containers, AI agents |
| **Creator** | paint, photo, vector, video, music |
| **Streamer** | capture, edit, talk to your people |

![Class select screen with five classes and Gamer picked](https://raw.githubusercontent.com/RGlabs84/noclipos/v0.2.1/screenshots/06-class.jpg)

*Five classes. Pick one or several.*

Pick one or several, then add or remove any app. Apps come from Arch first, then the AUR (built without root after a risk scan), then Flathub. Proprietary apps are downloaded from their makers.

![Loadout screen listing game launchers with five of them equipped](https://raw.githubusercontent.com/RGlabs84/noclipos/v0.2.1/screenshots/07-loadout.jpg)

*What Gamer brings, and what you can add.*

---

![ᚨ II · DUKA](https://img.shields.io/badge/II-DUKA-0e7490?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNMyAxM1YxTTMgMUw4IDVNMyA1TDggOSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjN2FiMmMxIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B)

Press Meta and Space and talk: *open Steam*, *play Tanks Anyway*, *volume down*, *make it red*. Speech is understood on your own machine. Her brain is a model you pick in Setup, the DLNE network, or nothing: the built-in commands work without one.

![Duka's command bar over a dimmed desktop with a typed command](https://raw.githubusercontent.com/RGlabs84/noclipos/v0.2.1/screenshots/08-duka.png)

*Talk, or type.*

---

![ᛉ III · SNAPSHOTS](https://img.shields.io/badge/III-SNAPSHOTS-0e7490?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNNSAxM1YxTTUgNkwxIDJNNSA2TDkgMiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjN2FiMmMxIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B)

A snapshot is taken before every update, and the start menu can boot any of them. A bad update is one menu pick away from undone.

---

![ᛊ IV · YOUR COLOURS](https://img.shields.io/badge/IV-YOUR_COLOURS-0e7490?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNNyAxTDIgNkw4IDhMMyAxMyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjN2FiMmMxIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B)

One theme sets the taskbar, the live background and every colour. Pick a preset in **NoClip Look** (System Settings), change it by hand, or tell Duka.

![NoClipOS desktop with red code rain and a red taskbar orb](https://raw.githubusercontent.com/RGlabs84/noclipos/v0.2.1/screenshots/09-red.jpg)

*The same desktop, seconds after "make it red".*

---

![ᚠ THE TOOLBOX · FIRST TEN MINUTES](https://img.shields.io/badge/THE_TOOLBOX-FIRST_TEN_MINUTES-2e5e3a?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNMyAxM1YxTTMgNUw4IDFNMyA5TDggNSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjOGNhNjkyIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B)

| Do this | To get |
|---|---|
| Meta + Space | Duka |
| Print Screen | a screenshot |
| NoClip Setup | more apps, Duka's brain, her voice |
| System Settings, NoClip Look | colours, taskbar, live background |

<details>
<summary><b>The package repository, for people who want to look inside</b></summary>

The release `repo-x86_64` is not a download: it is the signed pacman repository the installer and every installed system read. A copy on the studio's server answers when GitHub does not.

```ini
[noclip]
SigLevel = Required DatabaseRequired
Server = https://github.com/RGlabs84/noclipos/releases/download/repo-$arch
Server = https://noclip-repo.rossgilsonlabs.dev/noclip/os/$arch
```

Everything is signed with the NoClipOS key, fingerprint `A517 2474 B0AB 096C 18D9  62C2 9D76 BBB4 3CCB B5B6`.

</details>

---

![ᛗ COMPATIBILITY · WHAT RUNS IT](https://img.shields.io/badge/COMPATIBILITY-WHAT_RUNS_IT-2e5e3a?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNMSAxM1YxTDkgN005IDEzVjFMMSA3IiBmaWxsPSJub25lIiBzdHJva2U9IiM4Y2E2OTIiIHN0cm9rZS13aWR0aD0iMi40IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48L3N2Zz4%3D)

| Hardware | |
|---|---|
| NVIDIA | GTX 16 and RTX 20 series and newer, open driver. Older cards are not supported yet |
| AMD and Intel graphics | work out of the box |
| ASUS laptops | get the ASUS tools |
| Weak integrated graphics | fine, but Duka's own model can be slow |

The installer itself types in the US keyboard layout. The installed system uses the one you pick.

---

![ᛟ CREDITS · THE HOMESTEAD](https://img.shields.io/badge/CREDITS-THE_HOMESTEAD-c9a227?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNMiAxM0w4IDZMNSAyTDIgNkw4IDEzIiBmaWxsPSJub25lIiBzdHJva2U9IiNlMWNiODgiIHN0cm9rZS13aWR0aD0iMi40IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48L3N2Zz4%3D)

Made by a game dev at [Raven Iron Games](https://ravenirongames.com) and [RG://LABS](https://rossgilsonlabs.dev). Built on Arch Linux, KDE Plasma, linux-zen, Steam and Proton, Limine, Calamares, llama.cpp, whisper.cpp and Piper: thank you.

Problems and ideas: [Issues](https://github.com/RGlabs84/noclipos/issues). Every version's changes are in `CHANGELOG.md`.

<details>
<summary><b>ᛟ The runes on this page</b></summary>

| Rune | Means | Seals |
|---|---|---|
| ![ᚱ Raidho](https://img.shields.io/badge/-RAIDHO-0e7490?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNMyAxM1YxTDggNEwzIDdMOCAxMyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjN2FiMmMxIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B) | the ride, the road |  |
| ![ᛞ Dagaz](https://img.shields.io/badge/-DAGAZ-8b1e1e?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNMSAyVjEyTDkgMlYxMkwxIDIiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2JmODM4MyIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPjwvc3ZnPg%3D%3D) | dawn, a new day |  |
| ![ᚾ Nauthiz](https://img.shields.io/badge/-NAUTHIZ-b8860b?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNNSAxVjEzTTIgNUw4IDkiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2Q3YmM3OCIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPjwvc3ZnPg%3D%3D) | need, what must be |  |
| ![ᚲ Kenaz](https://img.shields.io/badge/-KENAZ-0e7490?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNOCAyTDMgN0w4IDEyIiBmaWxsPSJub25lIiBzdHJva2U9IiM3YWIyYzEiIHN0cm9rZS13aWR0aD0iMi40IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48L3N2Zz4%3D) | the torch, light in the dark |  |
| ![ᚨ Ansuz](https://img.shields.io/badge/-ANSUZ-0e7490?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNMyAxM1YxTTMgMUw4IDVNMyA1TDggOSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjN2FiMmMxIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B) | Odin's word, a message |  |
| ![ᛉ Algiz](https://img.shields.io/badge/-ALGIZ-0e7490?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNNSAxM1YxTTUgNkwxIDJNNSA2TDkgMiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjN2FiMmMxIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B) | the elk, protection |  |
| ![ᛊ Sowilo](https://img.shields.io/badge/-SOWILO-0e7490?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNNyAxTDIgNkw4IDhMMyAxMyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjN2FiMmMxIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B) | the sun, victory |  |
| ![ᚠ Fehu](https://img.shields.io/badge/-FEHU-2e5e3a?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNMyAxM1YxTTMgNUw4IDFNMyA5TDggNSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjOGNhNjkyIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B) | cattle, wealth earned |  |
| ![ᛗ Mannaz](https://img.shields.io/badge/-MANNAZ-2e5e3a?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNMSAxM1YxTDkgN005IDEzVjFMMSA3IiBmaWxsPSJub25lIiBzdHJva2U9IiM4Y2E2OTIiIHN0cm9rZS13aWR0aD0iMi40IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48L3N2Zz4%3D) | humankind, the folk |  |
| ![ᛟ Othala](https://img.shields.io/badge/-OTHALA-c9a227?style=for-the-badge&labelColor=1b1b1b&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xIC0xIDEyIDE2Ij48cGF0aCBkPSJNMiAxM0w4IDZMNSAyTDIgNkw4IDEzIiBmaWxsPSJub25lIiBzdHJva2U9IiNlMWNiODgiIHN0cm9rZS13aWR0aD0iMi40IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48L3N2Zz4%3D) | the homestead, heritage |  |

</details>
