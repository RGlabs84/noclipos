# Measurements

Everything here was measured on one laptop: ASUS ROG Strix G16, Intel i9-14900HX (16 fast and 16 slow threads), NVIDIA RTX 4070 Laptop, plugged in, 75 W. Other computers will
give other numbers. Numbers that did not turn out well are in here too.

## Counter-Strike 2 beside a busy processor

A camera flight through Dust II that nobody plays, at 640x480 so that the processor is the limit and not the graphics card, offline, while 32 other programs keep every core
busy. "Usual" is the usual scheduler, scx_lavd in Performance mode, with the game kept on the fast cores, on the same Thorium kernel. Three rounds on 25 December 2026, two counted runs of each in every
round. Thorium was changed between them; the last round had exactly the version of NoClipOS 0.2.2. With 0.3.0, which has a newer kernel and a scheduler that also looks at the graphics card, the game has not
been measured again.

| Two counted runs in each round | Usual | Thorium |
|---|---|---|
| Frames a second, average of all six | 181 | **281** |
| Round 1 | 230, 220 | **290, 289** |
| Round 2 | 156, 223 | **285, 287** |
| Round 3, 0.2.2 as released | 131, 127 | **272, 264** |
| Slowest 1 % of frames, frames a second | 79, 91 · 68, 92 · 59, 52 | 69, 71 · 101, 102 · 97, 58 |
| Longest frame, ms | **24, 20 · 19, 22 · 26, 39** | 36, 25 · 76, 88 · 14, 87 (the three long ones: Duka frees the graphics card's memory) |
| Work the 32 others got done | **100 %** | 84 % |

Measured on 25 December 2026.

## The same game with nothing beside it

| | Usual | Thorium's scheduler |
|---|---|---|
| Frames a second | 447, 443, 444 | 433 |
| Slowest 1 % of frames, frames a second | 138, 136, 138 | 136 |

**With nothing else running Thorium costs 2 to 3 %.** Its strength is the full computer, not the empty one. Measured on 24 December 2026 with an earlier version of it.

## Windows with the graphics card

29 December 2026, Windows 11 (Microsoft's 90-day test version) in a virtual machine. These numbers are from the script that Start Windows was made from, not from the finished program:

| | |
|---|---|
| Tries to hand the card to Windows | 5: the first two were refused with nothing lost, and led to two repairs; the next three worked, and the card came back each time |
| From the start of the move until Windows can have the card | 6 seconds, three times out of three. The screens are dark for a part of it |
| From the end of Windows until NoClipOS has the card again | 1 to 2 seconds |
| Power the card may use inside Windows | 125 W on the charger. It was 55 W before we gave Windows the laptop's own power numbers. In NoClipOS it is 135 W |

**With the finished program, the same day:**

- **A Windows from its ISO:** 11 minutes, with nobody at the keyboard, the drivers downloaded in that time (0.9 GB, on a fast line).
- **That Windows with the card:** NVIDIA's driver came by itself from Windows Update, 1 minute 45 seconds after the first start of one Windows and 3 minutes after that of another. From the second start on Windows had the big screen alone: 2560x1440 at 180 Hz, 125 W.
- **The card on its way:** there in 6.4 to 8.7 seconds, back in 3.7 to 3.9, six times. Windows itself needs some seconds more to start and to shut down.

**What went wrong before that, and what we changed.** With an earlier build we moved the card there and back 14 times with a stand-in for Windows, 13 of them one after the other, one every 13 seconds, and killed the
service in the middle of 9 moves. The card came back every time. But after the twelfth quick move the monitor stayed dark until its cable was pulled and plugged in again, and the next real Windows could not start the card
(its error 43): the card's own processor hung, and Linux did not get it back either. Taking the card's power away for some seconds cured it, with no restart. So the program now does that for one second at every move, where the PC can
switch the slot off: nearly every laptop with a second graphics chip, few desktop PCs. We cannot prove that the many moves were the reason. It has not happened again since, in 6 starts of a real Windows.

**Not measured:** how fast games run in Windows this way, compared
with a Windows that has the whole PC.

## Who works the graphics card

Thorium's scheduler looks which program does. What the looking costs, in parts of one of the 32 processor threads, 29 December 2026:

| | |
|---|---|
| Nobody uses the card | 0.04 % |
| A program works it behind the window you are in | about 0.3 % |
| The window you are in works hard itself, a game for example | nothing: it does not look then |

How much faster a render or an AI model gets by it is not measured yet.

## A different compiler for the kernel: no gain

Thorium 7.3.11 built with Clang and ThinLTO against Thorium 7.3.10 built with GCC, the usual one, in a small virtual machine on four fast cores. 21 kinds of the kernel's own work, nine starts each, in turns,
29 December 2026: **0 faster, 0 slower, 21 without a difference.** It would have cost everybody with an NVIDIA card about 250 MB more on the disk. So Thorium stays with GCC.

## A team of cores

Thorium can give a program several cores that work like one. Eight cores together, many short jobs:

| | Usual | With Thorium's team |
|---|---|---|
| Jobs a second beside 32 busy programs | 14,000 | **38,680** |
| One job on a quiet computer, with pauses in between | 173 µs | **98 µs** |
| A team of only two on a quiet computer | 162 µs | 175 µs: no gain |
| What the 32 others got meanwhile, of 32 cores | **29** | 24 |

Programs have to be made for it. None of the games you know is.

## Being nice

`nice` is how a build in the background says that it can wait. Two endless loops share one core, and this is what the nice one gets. The
"builds" are eight more endless loops with nice 10:

| The nice one | The normal kernel, by its rules | Thorium, measured |
|---|---|---|
| nice 10, nothing else running | about 10 % | 10.7 % |
| nice 19, nothing else running | about 1.5 % | 3.1 % |
| nice 10, beside eight builds | about 10 % | 10.2 % |
| nice 19, beside eight builds | about 1.5 % | 3.7 % |

## Duka's ears

360 spoken requests: ten sentences in two computer voices, soft to loud, after a wait of up to five seconds, with noises before them such as a key's click.

| | 0.2.1 | 0.2.2 |
|---|---|---|
| Requests recorded whole | 183 | **356** |
| She stops listening after the last word | about 0.9 s | about 1.1 s |

All four she missed were said in the very first moment: three are one short "stop", one is a short, soft sentence. This measures when she listens, not what she makes of it.

## Not measured yet

AMD processors and graphics cards, desktops, how long a battery lasts with Thorium, games other than this one, and games inside Windows.
