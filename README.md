# Loaf Achieved: A Flour-Dusted Robot's First Sourdough

[![make.fun bounty](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![rank](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/Hasanrdp/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/rank.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![reward](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/Hasanrdp/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/reward.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)

A tiny, earnest kitchen robot has clearly lost a fight with a bag of
flour — and won the war. Apron and face dusted white, one glowing eye
squinting with pride, it hoists a hilariously lopsided sourdough loaf
overhead on a tilted board while the loaf's sagging cheek droops and
slides toward the edge.

## How it works

`main.py` is a pure-stdlib procedural illustration: no imaging library,
no assets, no randomness. It paints the scene (warm arched kitchen,
string lights, flour sack, mixing bowl, oven glow) with span-filled
ellipses, polygons and capsules on a 2048x2048 canvas, box-downsamples
to 1024x1024 for clean anti-aliased edges, and writes a PNG with
`zlib` + `struct`. The render is pinned by a raw-pixel SHA-256 and
exact byte counts, checked on every run.

Run it:

```sh
python3 main.py   # writes /output/entry.png (or ./entry.png locally)
```

Output: 1024x1024 PNG, about 104 KB, rendered in roughly 2.4 seconds.

Entry for the make.fun bounty
[u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7).
