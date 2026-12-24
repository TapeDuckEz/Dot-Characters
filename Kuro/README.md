# Kuro (Chisa)

![Idle animation](animations/idle.gif)

A companion inspired by Kuchiba Chisa from *Wuthering Waves*.

[Add to ChatGPT](https://chatgpt.com/s/sharepet_6b2c131bf2d48191b04ab1df8dee5e98) · [Installation](../README.md#installation) · [Установка](../README.md#установка)

The exported sprite sheet and GIF previews have cleaned transparency edges; the artwork and frame timing are unchanged.

## Files

- [Portrait](image%283%29.png)
- [Sprite sheet v2](spritesheet-extended.png)
- [Pet manifest](pet.json)
- [All states](Kuro-all-states.gif)
- [Look directions](Kuro-look-loop.gif)

### Animation previews

[idle](animations/idle.gif) · [running-right](animations/running-right.gif) · [running-left](animations/running-left.gif) · [waving](animations/waving.gif) · [jumping](animations/jumping.gif) · [failed](animations/failed.gif) · [waiting](animations/waiting.gif) · [running](animations/running.gif) · [review](animations/review.gif)

`frames/` contains individual frames; `source-strips/` contains the generated artwork; `previews/` contains additional previews.

Sprite sheet: 1536 × 2288 px, 8 × 11 cells (192 × 208 px). The application decides when each state plays and how long each frame is displayed. The idle preview uses a shorter blink (250 ms instead of 390 ms); the floating Windows pet can still play it more slowly because its idle timing is controlled by the client. Source strips are the original artwork, not the updated atlas.

## Credits

Original character: KURO GAMES. [Fan-work guidelines](https://wutheringwaves.kurogames.com/p/en/produce.html). Artwork generated with AI; unofficial fan art for personal use.
