# UNO

> Classic UNO card game for Redmi Watch 5

A full single-player (vs bots) and local 2-player multiplayer implementation of
UNO for Xiaomi HyperOS wearables. Includes all official cards: numbers, Skip,
Reverse, Draw Two, Wild, and Wild Draw Four. Pixel-art UI optimized for the
432×514 watch screen.

## Build

```sh
npm install
npm run build
```

Output: `dist/com.uno.vela.debug.<version>.rpk`

## Install

Sideload the `.rpk` via AIoT IDE or `aiot install` on a paired watch.

## Gameplay

- **Single player**: you vs 3 bots. First to empty their hand wins.
- **Local multiplayer**: pass the watch between two players.
- **UNO catch**: when a player goes down to 1 card without saying "UNO", the
  opponent has one chance to catch them and force +2 cards.
- **Wild cards**: color picker appears when you play a Wild or Wild Draw Four.

## Requirements

- Node.js >= 8.10
- [aiot-toolkit](https://www.npmjs.com/package/aiot-toolkit) ^2.0.5
- A Xiaomi Vela / HyperOS device (e.g. Redmi Watch 5)

## Asset credits

Card art and pixel UI in `src/resources/base/media/cards/` are derived from
public-domain UNO card designs.
