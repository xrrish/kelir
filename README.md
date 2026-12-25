**English** · [Bahasa Indonesia](README.id.md)

# Kelir

![A shadow puppet leaps through a forest on a lit wayang screen](docs/cover.jpg)

A one-button rhythm platformer set on a wayang shadow puppet screen. You run on both sides of the cloth: the shadow side and the puppeteer's side.

> **Preview only.** This is a personal project, so the source code is private.

## What's inside

- One button: tap on the ground to jump, tap in the air to switch sides
- 36 stages in six worlds, each ending with a giant to beat
- Five powers, charged by tapping on the beat: shield, dash, slow time, twin and mace
- Music, sound and artwork generated in code, with Canvas and Web Audio

![The menu, with the six stages of the first world](docs/menu.jpg)

## The six worlds

| World | Setting | Giant |
|---|---|---|
| Alas Kembang | A flowering forest, where you learn both sides | Buta Alas |
| Segara Biru | The sea, with planks that appear in turns | Naga Segara |
| Gunung Geni | A volcano | Raja Geni |
| Rawa Kabut | A foggy swamp | Laba Ireng |
| Kraton Malam | A palace at night | Topeng Sewu |
| Kahyangan | The home of the gods | Rajawali Wesi |

## How it's tested

The physics runs without graphics or sound. A bot has to finish all 36 stages and reach every flower, including with taps that are 20 to 50 ms off the beat.

**Built with** JavaScript, Canvas and Web Audio
