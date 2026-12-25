# Measurements

Everything here was measured on one laptop: ASUS ROG Strix G16, Intel i9-14900HX (16 fast and 16 slow threads), NVIDIA RTX 4070 Laptop, plugged in, 75 W. Other computers will
give other numbers. Numbers that did not turn out well are in here too.

## Counter-Strike 2 beside a busy processor

A camera flight through Dust II that nobody plays, at 640x480 so that the processor is the limit and not the graphics card, offline, while 32 other programs keep every core
busy. "Usual" is the usual scheduler, scx_lavd in Performance mode, with the game kept on the fast cores, on the same Thorium kernel. Three rounds on 25 December 2026, two counted runs of each in every
round. Thorium was changed between them; the last round had exactly the released version.

| Two counted runs in each round | Usual | Thorium |
|---|---|---|
| Frames a second, average of all six | 181 | **281** |
| Round 1 | 230, 220 | **290, 289** |
| Round 2 | 156, 223 | **285, 287** |
| Round 3, the released version | 131, 127 | **272, 264** |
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

AMD processors and graphics cards, desktops, how long a battery lasts with Thorium, and games other than this one.
