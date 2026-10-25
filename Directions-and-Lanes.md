# Directions and lanes

*Deutsch: [Richtungen und Spuren](Richtungen-und-Spuren)*

## One-way roads

A one-way road (`oneway=yes` or `oneway=-1`) shows only its driving direction, at full
width.

## Different limits per direction

If `maxspeed:forward` and `maxspeed:backward` differ, the road is drawn as two halves:

- seen in the direction the way is drawn, the **right half is `forward`**, the **left half
  `backward`** (as in right-hand traffic),
- each half has its own colour and its own sign.

```
         backward  ← 50
  ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━▶   way direction
         forward   → 70
```

**Dual carriageways** (two one-way ways side by side): each sign moves to the outer side
of its way, so the signs of both carriageways do not overlap.

## Lanes

With `maxspeed:lanes` (on two-way roads `maxspeed:lanes:forward` /
`maxspeed:lanes:backward`), the width of the direction is cut into one stripe per lane,
each in its own colour. The sign reads e.g. `100|80|60`.

OSM lists lanes **from left to right in driving direction**. Therefore:

| Road | Lane 1 is … |
|---|---|
| two-way road | next to the centre line |
| `oneway=yes` | at the left edge |
| `oneway=-1` | at the right edge |
