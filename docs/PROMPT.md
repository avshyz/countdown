# The prompt

Built with Claude Code (model: Claude Fable 5.2) using the `/cook` skill, in one session on 14 December 2026.
One reference image was attached at the start (a night view of the original Japanese version). A photo of a blue-banded ICE was shown later in chat as the train reference.

## 1. Opening brief

> Build a single self-contained HTML file: an interactive low-poly 3D diorama of a rural Japanese railway station in spring, using Three.js (ES modules from a CDN). No external models or images. Generate all geometry from primitives in code and paint textures (grass, signs) on `<canvas>`.
>
> Style: a floating diorama block (grass top, layered earth and stone sides) on a soft pastel sky gradient. MeshToonMaterial with a 3-step gradient map, dark ink outlines (OutlineEffect), soft directional shadows, bright saturated palette.
>
> Scene: a single railway track across the block, running into green tunnel hills with concrete portals at both ends. Concrete platform with a yellow tactile strip, a shelter with a corrugated roof, benches, a hanging clock, a small station building with a teal gable roof and a station sign, a station name board, vending machines, bins, lamps, fence. A road crossing the track with a level crossing: striped poles, crossbuck, red flashing lamps, barrier arms; road markings. Utility poles with sagging wires, overhead catenary, small village houses, a vegetable patch, bushes, and cherry trees with puffy pink blob crowns and fallen petals painted on the grass.
>
> Animation: a two-car commuter train comes out of one tunnel, stops at the platform, then departs into the other; clipping planes hide it inside the tunnels. Loop every ~32 s. Crossing lamps blink and the arms lower before the train passes, then rise. ~460 instanced sakura petals drifting in the wind. Slow auto-orbit camera; OrbitControls for drag and zoom.
>
> UI (English): bottom-left title with a small caption; bottom-right glass toolbar with Day / Night, Orbit on/off, and Train. Night mode: dark sky with stars, lit windows, lamp point lights with additive glow sprites, glowing crossing lamps and train headlights.
>
> Technical: merge static meshes by material into a few dozen draw calls; use a seeded random so the scene is identical on every load; responsive down to phone width; respect prefers-reduced-motion.
>
> This should be hosted on GitHub Pages.

Intake answers: hard cap of 3 hours, scene only with the prompt's UI, two fresh critics per round.

## 2. First change of direction

> We don't need this UI element. Day and night dictated by time of day at the user.
>
> I want a running timer till Tue 22 Dec • 07:36. The train doesn't come until that date and we have a running clock till then.
>
> When the user logs in for the first time in the span of two hours before the departure, he sees the train go to the Gleis. On the time of departure, or the first time that the user logs in after the departure time, he sees the train leave the Gleis.
>
> The initial prompt was to set the scene in the Japanese countryside but I want to set it in Berlin. Houses can remain the same, but the Japanese should be replaced with German. The train should look more like the ICE trains in Germany. Instead of sakura trees make trees that look more like German trees. More suggestions?

## 3. Second change of direction

> Let's make the trees slightly covered with snow and the grass as well. Let's make the houses a bit more like the German countryside. And also let's add a cartoonish version of the TV Tower in the back.

## 4. Third change of direction

> Font Nunito. "until the train leaves Berlin". We're supposed to arrive at Weimar at 09:50.
>
> Before departure we need a scene of Berlin, in the style of this: TV Tower, Plattenbau (but in a cute way), urban scene. One hour before departure the train arrives at the platform. At the time of departure the train departs, and then we transition to another scene, Weimar, which looks like the German countryside we've had here, but with no TV Tower and instead the Schiller and Goethe statue.
>
> The Weimar scene should look just like the scene we've had until now. It's perfect other than the double signage saying the same thing.
>
> The back of the hill should be just a hill slope, on both sides. The trees that stand on the tunnel should not be there. The tunnel mouth looks weird.
>
> The clouds will look better with flat bottoms and the bumps only on top. I want them to be moving a bit.
>
> Add a storybook for me to check all of the states and transitions.

A photo of the Goethe and Schiller monument in Weimar was shown in chat as the reference for the statue.

## 5. Fourth change of direction

> Make the mounds more sloped at their back, and add more curves to the back of the mounds. More details on the Schiller and Goethe monument. Weimar is an end station, it doesn't need the mound on the right side. Maybe more diversity in the Plattenbau blocks? More models?
>
> How about animating the scene a bit more? Cars and buses driving and so on, but when the train leaves it shouldn't crash into these.
>
> (About the tall striped block:) this one is ugly.

## 6. Details that belong to the two towns

Asked which city-specific details to add, the picks were:

> Berlin: pink water pipes, a photo booth, an Altbau house, a U-Bahn entrance, a Currywurst stand, orange street bins, a Christmas market stall.
>
> Weimar: a Bauhaus cube, a ginkgo tree, a Bratwurst stand, a horse carriage, a cobbled square.

Followed, after seeing them, by:

> Also remove that vegetable garden from Weimar, and make the gas pipe in Berlin more in the back. The orange garbage bins in Berlin are more rounded. Add an exit animation to the cars when they drive off. The mound should be more elongated. The Currywurst stand is blocked by a lamp; also remove one of the bins (the one blocking the entrance). The ginkgo tree doesn't look like a ginkgo tree, and change all of the trees in Weimar to look like ginkgo trees. There is a lamp right in front of the tree. Make the in-scene clocks mirror the time right now. Trees go into the house. Look how weird the mound looks from the back: it should be more pencil-shaped, a bit, but way more elongated. Maybe the skybox should react to the tilt, zoom and so on of the person using the scene.

And last:

> Light should not just come from nothing; it should come from windows, doors and so on. Use baked-in shadows so performance doesn't suffer. Make the mound less long: it has a flat part and then the pencil curve; make it just the pencil curve, right now it is far too dominant in the scene. After that, optimise performance for mobile; baked-in shadows among other things.
>
> About the mound: make its outline more like an ease-out curve (easeOutCubic); no need for it to protrude out of the scene.

After it went live:

> This part of the road (the level crossing) swallows cars. Light should also fall from these windows (the lit ground-floor windows of the blocks). Something is weird about the cars' shadows on the bump.
>
> In the transition Weimar just pops in; I want it to fade in. Also don't forget a loading screen, and an exit animation for Berlin.
>
> Change the title to something like "so-and-so to departure".

Then a longer list:

> Can we animate the horse's movement? There's something weird about the model of the ICE: part rounded, part squared (reference photos of ICE trains attached). The display's texture is cut by the pole. Snow is hiding the baked shadow.
>
> Those "paths" look so weird: the paved areas have nice textures and then come these paths, and they look like they've been plastered on one another. We want these transitions to be more organic.
>
> Also, every city has to have a flock of crows: three or four small crows. They stand in a place, scavenge, rummage through things on the ground, and then move to the next spot in the city. During the transition to Weimar they fly "with us" to Weimar, and repeat this behaviour there.

And after that merge:

> Make the snow covering the mounds look more realistic, it's too square now. The U-Bahn stairs are flat; they should lead downstairs. The change you made (to the snow patches) looks bad. There are so many garbage bins in Berlin: remove some, keep about three. One of the crows' spots is the Currywurst stand in Berlin and the sausage stand in Weimar: they're around it, but one of them is on the table itself. Put more detail and polygons into the car models. The ICE windows should be curved (compare the sides in the reference photo); the doors should light up too, and the windows. More detail on the horse and the passengers, make it look cooler. Any chance of light spilling from the train? And improve the raven model.
>
> (With pictures of low-poly cars and faceted low-poly birds:) this is the style of low-poly cars I want for reference, and birds: apply it to the crows.

Then, with pictures of Berlin street art, a U-Bahn entrance and a hooded crow:

> Change the Currywurst stand to Golda Deluxe (it's a sabich store), and some of the buildings should have artistic graffiti on their side. It looks like the crows fly to Weimar to a static point in the sky and then to their spot: make it more natural. Make the foot of the U-Bahn stairs look like it opens to something rather than just a wall. There are weird sticks poking out of the statues: fix. In the ravens' rotation one of them lands on the head of the snowman. Make the windscreen the same colour as the rest of the train's windows. The crows fly through trees in some of the cities: fix. The light spilling from the train should also be on the railroad itself. The ribbon on the ICE should be red, not blue. Remove the flat snow texture; make tiny 3D snow mounds. The crows' bills need work, and they are usually less curved. Notice that crows have this grey body.

Then, with a picture of a set of low-poly model cars, and close-ups from the page:

> In the ravens' route in Weimar, one of the stops would be for one of them to sit on the head of Schiller. Make the cars more like this. The snow on the cars looks artificial: all of them with the same dome. The light should also spill onto the stairs from the U-Bahn station that is lit. What are these things (the three shapes by the white house)? Make the graffiti look more like graffiti and less like textures. On the phone, the top and bottom: is there a way to make this render at full screen? Make the raven animation have more details: a trot instead of this static jump and tilt.

> The rest of the graffiti are good, but this one (the BLN panel) looks plastered. One of the graffiti should be "I ❤️ Hanna": several of them, on several buildings.

> Replace the Kita with something else that is "Berliner". Then: change it to the KitKatClub, as similar as possible to this picture of the building, but use the logo of KitKat. The snowman is too close to the line: move it a bit more to the front. There should be a particle effect of lights and music notes outside the club, changing, shifting lights, and at night the light spilling out should reflect that colour change.

> The ravens have a black thing under them: fix that. The KitKat opens at sundown and closes at sunrise, and we need to reflect that: windows darkened, no music effect, no lights during the day; only at night do people start to appear, with the music effect and the lights. The KitKat also has this cut-off corner. The windows look super weird. More details on the models of the people in the line.

> One of the people in the line is completely naked but for a fig leaf. One of them has a gas mask and a fishnet. One of them has a leash to another.

> Remove the bikes from the club, scale them to an appropriate size for a person, and tie them near the U-Bahn entrance. All of the windows of the KitKat should radiate the same colour, but shift gradually. The particles should show different musical signs: a treble clef, a bass clef, eighths, quarters and so on. The leash is not clearly connected to the other person. The one with the fig leaf should blow out clouds of cold air and be a bit blue around his cheeks.
