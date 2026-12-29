# Programs of others in NoClipOS 0.3.0

NoClipOS is Arch Linux with programs of our own on top. Nearly everything on your disk was made by other people. It stays under its own licence, and NoClipOS's licence does
not reach it. **Thank you, all of you.**

## Unchanged, from Arch Linux

The Arch packages on the install image are unchanged, and the installer downloads the rest from Arch's own servers: the Linux kernel (linux-zen), KDE Plasma, PipeWire, Mesa,
Steam and so on. On an installed system `pacman -Qi <package>` names the licence of each, and `/usr/share/licenses` holds the texts.

- Their build recipes and sources: <https://gitlab.archlinux.org/archlinux/packaging/packages>
- Older versions: <https://archive.archlinux.org>

## Changed or built by us, under the licence they came with

| Program | Licence | What we did |
|---|---|---|
| `linux-thorium` 7.3.11.zen1 | GPL-2.0 | the Linux kernel with the zen patches and our settings |
| the part of `noclip-thorium` that runs in the kernel | GPL-2.0 | ours; its source is in the package, in `/usr/share/noclip-thorium/source` |
| `noclip-notifications` | GPL-2.0 or GPL-3.0 | made from KDE Plasma's notification applet |
| `calamares`, the installer's base | GPL-3.0 | four patches: it leaves Windows' drive safe, says why it stops, and has our colours |
| `whisper-cpp-noclip` | MIT | whisper.cpp with a small model, built for Duka's hearing |
| `ghosthost-fleet` | GhostHost Free Use Licence | GhostHost's own public release, unchanged |

**Their source:** `noclipos-sources-0.3.0.tar.zst`, beside the downloads, holds our changes and build recipes for the first four, and says where the unchanged rest is.

## In our package store, unchanged, from their makers or the AUR

| Program | Licence | Its source |
|---|---|---|
| `yay` 13.1.0 | GPL-3.0 | <https://github.com/Jguer/yay/tree/v13.1.0> |
| `limine-snapper-sync` 1.33.2 | GPL-3.0 | <https://gitlab.com/Zesko/limine-snapper-sync/-/tree/1.33.2> |
| `limine-mkinitcpio-hook` 1.41.1 | GPL-3.0 | <https://gitlab.com/Zesko/limine-entry-tool/-/tree/1.41.1> |
| `xpadneo` 0.10.5 | GPL-2.0 and GPL-3.0 | <https://github.com/atar-axis/xpadneo/tree/v0.10.5> |
| `ckbcomp` 1.250 | GPL-2.0 | <https://salsa.debian.org/installer-team/console-setup/-/tree/1.250> |
| `piper-tts` 2023.11.14 | MIT; espeak-ng in it GPL-3.0 | <https://github.com/rhasspy/piper/tree/2023.11.14-2>, <https://github.com/rhasspy/espeak-ng> |
| `supergfxctl` 5.2.7 | MPL-2.0 | <https://gitlab.com/asus-linux/supergfxctl/-/tree/5.2.7> |
| `itch` 26.22.0 | MIT | <https://github.com/itchio/itch/tree/v26.22.0> |

**Our offer**, for this table and the one before: for three years after a release,
anyone can have the complete source of the GPL and LGPL parts in it from us, for no more than the cost of sending it. Open an
[issue](https://github.com/RGlabs84/noclipos/issues) and name the version.

## Voices, fonts and models

- Duka's voices are Piper voices: Cori (public domain) and Northern English Male (CC BY-SA 4.0). The credits are in `/usr/share/licenses/noclip-voices`.
- Fonts under the SIL Open Font License: Alegreya Sans, JetBrains Mono, DotGothic16, Cinzel, VT323 and others in Setup. Their texts come with them.
- Language models are not part of NoClipOS. Setup downloads the one you pick from its maker, under the maker's licence.
- Windows is not part of NoClipOS: you bring the ISO and the licence. Start Windows downloads the drivers it needs in a virtual machine from the virtio-win project, at Fedora, under that project's licences.

## Libraries used for our programs

516 Rust libraries (a part of them only for building and testing) and 29 .NET libraries, under licences such as MIT, Apache 2.0 and BSD. Their texts are in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

## The packages by name

**On the install image** (45, and what they need): `base`, `linux-zen`, `mkinitcpio`, `mkinitcpio-archiso`, `sudo`, `less`, `nano`, `linux-firmware`, `sof-firmware`, `amd-ucode`, `intel-ucode`, `wireless-regdb`, `networkmanager`, `iw`, `reflector`, `curl`, `arch-install-scripts`, `btrfs-progs`, `dosfstools`, `e2fsprogs`, `exfatprogs`, `ntfsprogs`, `cryptsetup`, `gptfdisk`, `parted`, `efibootmgr`, `plymouth`, `cage`, `xorg-xwayland`, `qt6-wayland`, `mesa`, `vulkan-radeon`, `vulkan-intel`, `noto-fonts`, `ttf-jetbrains-mono`, `calamares`, `ckbcomp`, `noclip-core`, `noclip-setup`, `noclip-installer`, `openssh`, `usbutils`, `pciutils`, `smartmontools`, `nvme-cli`

**On an installed system, before your apps** (182, and what they need): `base`, `base-devel`, `git`, `mkinitcpio`, `arch-install-scripts`, `sudo`, `linux-firmware`, `sof-firmware`, `amd-ucode`, `intel-ucode`, `wireless-regdb`, `iw`, `less`, `nano`, `vim`, `man-db`, `man-pages`, `rsync`, `unzip`, `zip`, `7zip`, `wget`, `openssh`, `usbutils`, `nvme-cli`, `smartmontools`, `qemu-guest-agent`, `linux-zen`, `linux-zen-headers`, `ntsync-autoload`, `btrfs-progs`, `dosfstools`, `e2fsprogs`, `exfatprogs`, `xfsprogs`, `ntfsprogs`, `cryptsetup`, `gptfdisk`, `parted`, `efibootmgr`, `snapper`, `snap-pac`, `limine`, `inotify-tools`, `libnotify`, `zram-generator`, `pacman-contrib`, `reflector`, `git-lfs`, `github-cli`, `htop`, `btop`, `fastfetch`, `tmux`, `tree`, `jq`, `ripgrep`, `fd`, `fzf`, `wl-clipboard`, `sqlite`, `plymouth`, `mesa`, `lib32-mesa`, `vulkan-icd-loader`, `lib32-vulkan-icd-loader`, `vulkan-radeon`, `lib32-vulkan-radeon`, `vulkan-intel`, `lib32-vulkan-intel`, `vulkan-validation-layers`, `vulkan-tools`, `egl-wayland`, `dkms`, `nvidia-open-dkms`, `nvidia-utils`, `lib32-nvidia-utils`, `nvidia-settings`, `nvidia-prime`, `switcheroo-control`, `pipewire`, `lib32-pipewire`, `pipewire-alsa`, `pipewire-pulse`, `pipewire-jack`, `wireplumber`, `rtkit`, `alsa-utils`, `networkmanager`, `modemmanager`, `bluez`, `bluez-utils`, `power-profiles-daemon`, `plasma-desktop`, `plasma-nm`, `plasma-pa`, `bluedevil`, `powerdevil`, `kscreen`, `kde-gtk-config`, `breeze-gtk`, `kde-cli-tools`, `kwallet-pam`, `polkit-kde-agent`, `xdg-desktop-portal`, `xdg-desktop-portal-kde`, `qt6-wayland`, `xorg-xwayland`, `sddm`, `sddm-kcm`, `xdg-user-dirs`, `xdg-desktop-portal-gtk`, `kdeplasma-addons`, `kinfocenter`, `plasma-disks`, `plasma-browser-integration`, `kwalletmanager`, `kio-admin`, `sshfs`, `ffmpegthumbs`, `kdegraphics-thumbnailers`, `flatpak`, `fwupd`, `cups`, `cups-pdf`, `print-manager`, `networkmanager-openvpn`, `wireguard-tools`, `gst-plugins-good`, `gst-plugins-bad`, `gst-plugins-ugly`, `gst-libav`, `noto-fonts`, `noto-fonts-cjk`, `noto-fonts-emoji`, `ttf-liberation`, `ttf-dejavu`, `ttf-jetbrains-mono`, `steam`, `gamescope`, `mangohud`, `lib32-mangohud`, `gamemode`, `lib32-gamemode`, `clang`, `lldb`, `gdb`, `valgrind`, `strace`, `cmake`, `ninja`, `meson`, `python-pip`, `python-pipx`, `vulkan-headers`, `shaderc`, `glslang`, `spirv-tools`, `sdl2-compat`, `llama-cpp`, `ggml-vulkan`, `asusctl`, `rog-control-center`, `supergfxctl`, `scx-scheds`, `scx-tools`, `xpadneo-dkms`, `bluez-obex`, `noclip-core`, `noclip-setup`, `noclip-look`, `noclip-settings`, `noclip-windows`, `whisper-cpp-noclip`, `piper-tts-bin`, `noclip-voices`, `capall`, `itch-bin`, `raveniron-tanks-anyway`, `raveniron-roadblock-rodeo`, `raveniron-where-the-raven-flies`, `yay-bin`
