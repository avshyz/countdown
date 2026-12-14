# Countdown

**Live: https://avshyz.github.io/countdown/** · [storybook](https://avshyz.github.io/countdown/storybook.html)

A winter train trip as a low-poly diorama. Before departure you see a small corner of Berlin and a countdown to **07:36**. When the train leaves, Berlin slides away and Weimar comes up, with a countdown to the arrival at **09:50**.

![Berlin by day](docs/berlin-day.png)
![Berlin at night](docs/berlin-night.png)
![The ride](docs/ride.png)
![Weimar](docs/weimar-day.png)

One HTML file. Every shape is made from primitives in code and every texture is painted on a canvas at load. It fetches two things: Three.js from jsDelivr and the Nunito font from Google Fonts.

## What it does

- **Berlin**, until 07:36: the TV Tower, four kinds of pastel Plattenbau (one with a bear mural, one with a tiled frieze), an old stucco townhouse squeezed between them, a Kita, a Späti, a U-Bahn entrance, a photo booth, Golda Deluxe (a sabich stand), street art on three gable ends, a Christmas market hut, orange street bins, pink water pipes along the back street, an advertising column and a snowman. Cars, a taxi, a van and a yellow double-decker drive the road; the bus calls at its stop. The countdown runs to the departure.
- **One hour before**: the train pulls in to Gleis 1 (once, on your first visit in that hour, or live at 06:36). After that it waits at the platform.
- **07:36**, or your first visit after it: the crossing goes yellow, then red, the traffic queues at the stop lines, the barriers drop, the train leaves, and the two islands change places: Weimar fades in as it slides up, then Berlin fades out.
- **Weimar**, from then on: the end of the line, with a buffer stop, half-timbered houses, smoking chimneys, golden ginkgo trees, a white Bauhaus cube, a Thuringian bratwurst stand, a trotting horse and carriage and a tractor on the road, and the Goethe and Schiller monument on its cobbled square. The countdown runs to 09:50.
- **09:50**, or your first visit after it: the train pulls in at Weimar. After that it stands there.
- Day and night follow your own clock, using Berlin's sunrise and sunset for the date. The platform clocks show the real time, to the second, even in a preview. Clouds drift, snow falls, the camera orbits slowly; drag to turn, scroll or pinch to zoom, and the sky follows: it slides as you turn, rises and falls with the tilt, and comes closer as you zoom in.
- Four hooded crows poke about on the ground and move from spot to spot, flying over trees and wires rather than through them. At the food stands one of them takes the table, in the Kita yard the snowman's hat. During the ride they cross from Berlin to Weimar in one flight and carry on there.
- The tab title carries the time left, for example "7d 17h 25m to departure", then "1h 20m to arrival". A short loading screen covers the first moment.
- What you have already seen is remembered in the browser (localStorage). With reduced motion switched on in the system nothing animates: you see where things stand.

## Storybook

[storybook.html](storybook.html) lists every state and transition, each started at a pretend moment, with switches for day or night and a phone-sized frame. It never changes what a real visitor has stored.

The same previews work by hand on `index.html`:

| Parameter | Effect |
|---|---|
| `?now=2026-12-22T07:35:50%2B01:00` | pretend it is this moment; the clock keeps running from there |
| `&parked=1` | as a return visit in the last hour: the train is already at the platform |
| `&scene=weimar` | as someone who already saw the departure |
| `&arrived=1` | as someone who has seen the whole trip |
| `&mode=day` or `&mode=night` | pin the sky |
| `&still=1&seq=depart:11.6` | freeze a sequence at that second: `arrive`, `depart`, `slide` or `weimar` |

## Change it

All in `index.html`:

- `DEPART` and `ARRIVE`: the two times. The date lines in the overlay are plain strings in `stepClock`.
- `WINDOW`: how long before departure the train pulls in.
- `ICE_STRIPE`: the band colour. The classic red here; `0x1e3fa8` gives blue.

## Run it

Open it through any static server (ES modules do not load from `file://`):

```bash
python3 -m http.server 8000
```

## Numbers

Measured on 14 December 2026 unless marked as an estimate.

- `index.html`: 1847 lines, 206761 bytes.
- 123 meshes across both islands, one island drawn at a time: 177 draw calls and about 220,000 triangles per frame in Berlin with the train, six vehicles and the crows in view; 132 calls and about 303,000 triangles in Weimar; 276 calls at the midpoint of the ride, when both islands are on screen and one is fading.
- Shadows are baked: the shadow map is redrawn only while the train, the barriers or the islands move, and vehicles carry a painted shadow. Before that change the same views took 193 and 119 calls, 330,000 and 513,000 triangles. Night light on the ground is painted too: wedges from doors and windows, pools under lamps.
- On phones and tablets (narrow screen or coarse pointer) the lamp point lights are left out of the shaders and the shadow map is 1024 pixels. This path was exercised only in headless Chrome at phone size, not on a real phone.
- 2.2 ms per frame (median; 2.9 at the 95th percentile) at 1920x1080 at 2x, and 1.8 (2.9) at 390x844 at 3x; frame limiter off, headless Chrome on an Apple M5 Pro. Measured two rounds earlier, before the street art, the snow mounds and the more detailed vehicles; not re-measured on this page. A desktop GPU hides most of the saving; the point of the baked shadows is the phone.
- Collision check: eight live departures started at different moments in the traffic, every frame sampled. No vehicle was on the rails while the train was on the road; the closest came to 2.2 units. (Run two rounds earlier; the traffic logic has not changed since.)
- Crow check: over 45 seconds in each town the flock pecks, hops and moves between spots without sinking below the ground or passing through a tree's crown; across a departure it is in the air for every frame of the ride (329 frames sampled) and lands in Weimar.
- Edge check: 45 seconds of traffic, every frame sampled. Every vehicle faced the way it drove, none hung over the island's edge, and each one that left did so with its hop (19 exits seen). (Run two rounds earlier.)
- Built in one long session with Claude Code (Claude Fable 5.2): 14 rounds of render, critique and fix, 11 critic subagents in the first five. Rounds 6 to 14 were steered by the person it was built for and were not scored by critics.
- Checked in headless Chrome only. Not tested in Safari, Firefox or on a real phone.

## Credits

- [Three.js](https://threejs.org) r160 (MIT), loaded from jsDelivr: core, OrbitControls, OutlineEffect, BufferGeometryUtils.
- [Nunito](https://fonts.google.com/specimen/Nunito) (SIL Open Font License), loaded from Google Fonts.
- No models, images or sounds.
- The prompts that produced it are in [docs/PROMPT.md](docs/PROMPT.md).

This is a fan-made toy scene. It is not affiliated with Deutsche Bahn or BVG.
