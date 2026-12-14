# Countdown

**Live: https://avshyz.github.io/countdown/** · [storybook](https://avshyz.github.io/countdown/storybook.html)

A winter train trip as a low-poly diorama. Before departure you see a small corner of Berlin and a countdown to **07:36**. When the train leaves, Berlin slides away and Weimar comes up, with a countdown to the arrival at **09:50**.

![Berlin by day](docs/berlin-day.png)
![Berlin at night](docs/berlin-night.png)
![The ride](docs/ride.png)
![Weimar](docs/weimar-day.png)

One HTML file. Every shape is made from primitives in code and every texture is painted on a canvas at load. It fetches two things: Three.js from jsDelivr and the Nunito font from Google Fonts.

## What it does

- **Berlin**, until 07:36: the TV Tower, four kinds of pastel Plattenbau (one with a tiled frieze), an old stucco townhouse squeezed between them, the KitKatClub in a black corner house, a Späti, a U-Bahn entrance with two bicycles locked to its railing, a photo booth, Golda Deluxe (a sabich stand), graffiti sprayed on four gable ends, the Späti, the photo booth and the U-Bahn stairwell (one handwritten line turns up on several walls, and once more in Weimar), a Christmas market hut, orange street bins, pink water pipes along the back street, an advertising column and a snowman. A saloon, a taxi, a Trabant, a van, a pickup with firewood or snow in its bed and a yellow double-decker drive the road; the bus calls at its stop. Snow lies differently on each: none on one that has been driven, patches or a thick uneven cover on the others. The countdown runs to the departure.
- **One hour before**: the train pulls in to Gleis 1 (once, on your first visit in that hour, or live at 06:36). After that it waits at the platform.
- **07:36**, or your first visit after it: the crossing goes yellow, then red, the traffic queues at the stop lines, the barriers drop, the train leaves, and the two islands change places: Weimar fades in as it slides up, then Berlin fades out.
- **Weimar**, from then on: the end of the line, with a buffer stop, half-timbered houses, smoking chimneys, golden ginkgo trees, a white Bauhaus cube with the school's three forms on a plinth, a Thuringian bratwurst stand, a trotting horse and carriage, a tractor and an estate car carrying a Christmas tree home, and the Goethe and Schiller monument on its cobbled square. The countdown runs to 09:50.
- **09:50**, or your first visit after it: the train pulls in at Weimar. After that it stands there.
- Day and night follow your own clock, using Berlin's sunrise and sunset for the date. The platform clocks show the real time, to the second, even in a preview. Clouds drift, snow falls, the camera orbits slowly; drag to turn, scroll or pinch to zoom, and the sky follows: it slides as you turn, rises and falls with the tilt, and comes closer as you zoom in.
- The club keeps night hours. By day its windows are dark and nobody is there. As it gets dark the doorman and a queue turn up one by one, the windows and the light on the pavement drift through the colours together, specks of light float about the door and notes rise from the roof.
- Four hooded crows strut about on the ground, peck, cock their heads, shake off the snow, and move from spot to spot, flying over trees and wires rather than through them. At the food stands one of them takes the table, outside the club the snowman's hat, at the monument Schiller's head. During the ride they cross from Berlin to Weimar in one flight and carry on there.
- The tab title carries the time left, for example "7d 17h 25m to departure", then "1h 20m to arrival". A short loading screen covers the first moment.
- On a phone the browser's bars take the sky's colour. Added to the Home Screen it opens without them, full screen.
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
| `&spot=3` | start the crows at another of their places |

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

- `index.html`: 2111 lines, 256743 bytes.
- 144 meshes across both islands, one island drawn at a time: 199 draw calls and about 234,000 triangles per frame in Berlin with the train, six vehicles and the crows in view; 147 calls and about 305,000 triangles in Weimar; 310 calls at the midpoint of the ride, when both islands are on screen and one is fading.
- Shadows are baked: the shadow map is redrawn only while the train, the barriers or the islands move, and vehicles carry a painted shadow. Before that change the same views took 193 and 119 calls, 330,000 and 513,000 triangles. Night light on the ground is painted too: wedges from doors and windows, pools under lamps.
- On phones and tablets (narrow screen or coarse pointer) the lamp point lights are left out of the shaders and the shadow map is 1024 pixels. This path was exercised only in headless Chrome at phone size, not on a real phone.
- 2.1 ms per frame (median; 2.6 at the 95th percentile) at 1920x1080 at 2x, and 1.9 (2.8) at 390x844 at 3x; frame limiter off, headless Chrome on an Apple M5 Pro. A desktop GPU hides most of the saving; the point of the baked shadows is the phone.
- Collision check: eight live departures started at different moments in the traffic, every frame sampled. No vehicle was on the rails while the train was on the road; the closest came to 2.2 units. (Last run on the page before the new car bodies; not re-run since.)
- Crow check: over 45 seconds in each town the flock pecks, walks and moves between spots without passing through a tree's crown; across a departure it is in the air for every frame of the ride (329 frames sampled) and lands in Weimar.
- Edge check: 45 seconds of traffic, every frame sampled. Every vehicle faced the way it drove, none hung over the island's edge, and each one that left did so with its hop (19 exits seen). (Last run on the page before the new car bodies; not re-run since.)
- Built in one long session with Claude Code (Claude Fable 5.2): 15 rounds of render, critique and fix, 11 critic subagents in the first five. Rounds 6 to 15 were steered by the person it was built for and were not scored by critics.
- Checked in headless Chrome only. Not tested in Safari, Firefox or on a real phone.

## Credits

- [Three.js](https://threejs.org) r160 (MIT), loaded from jsDelivr: core, OrbitControls, OutlineEffect, BufferGeometryUtils.
- [Nunito](https://fonts.google.com/specimen/Nunito) (SIL Open Font License), loaded from Google Fonts.
- No models, images or sounds.
- The prompts that produced it are in [docs/PROMPT.md](docs/PROMPT.md).

This is a fan-made toy scene. It is not affiliated with Deutsche Bahn or BVG.
