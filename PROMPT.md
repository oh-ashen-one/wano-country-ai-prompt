Build Wano Country, the feudal samurai island nation from One Piece, as a stylized voxel scene that builds itself, as ONE self-contained file named game.html, using three.js (load it from https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js, no other libraries, no external images, models or fonts). Do not ask questions.

It will be recorded as a 30 second video in a wide strip of 1080x360 pixels, placed next to the same scene built by other AI models. Make yours the one people pick.

THE SCENE
- Non-realistic, chunky, colourful voxel style, like a toy diorama made of blocks. Not photoreal.
- It must be instantly recognizable as Wano Country, not a generic Japanese village or a generic island. Wano sits on a high rocky plateau surrounded by crashing turquoise ocean and a ring of colossal cascading waterfalls, with giant colourful koi fish leaping up the rushing water past a towering vermilion torii gate at the waterfall crest.
- The Flower Capital: the vibrant heart of Wano with tiered vermilion-and-gold pagodas, sweeping curved dark-tiled roofs, lantern-draped streets, arched red canal bridges, market stalls, drifting pink cherry blossom (sakura) petals from lush pink sakura trees, and Orochi's Castle—a grand multi-tiered shogun castle rising on stacked stone walls at the top of the capital.
- Mount Fuji of Wano: a massive, iconic snow-capped volcanic peak rising majestically behind the Flower Capital, ringed by wispy clouds and pink-gold sky.
- Kuri & Bamboo Grove: emerald bamboo forests, red-and-orange autumn maple hills, thatched samurai cottages, wooden watchtowers, a stone path lined with crimson torii gates, and tiny voxel samurai and townsfolk walking the roads.
- Onigashima (Skull Island): across the churning sea channel off the coast, a jagged rocky island dominated by a colossal horned stone skull dome with glowing eyes, a giant katana planted upright beside it, red torii gates at the harbour, and festive fire-lit lanterns around its base.
- The scene has distinct, readable areas the camera will fly through: the Great Waterfall with leaping koi, the Flower Capital and Orochi's Castle, Kuri's bamboo grove and torii path, the sea channel to Onigashima's giant horned skull, and the whole island framed beneath snow-capped Mount Fuji.

TIMING AND CAMERA
- 0 to 6 s: the whole Wano plateau, waterfall ring, Flower Capital, Mount Fuji and Onigashima are in frame, the camera orbits slowly over the island. Building is already going on at 0 s.
- 6 to 10 s: the camera swoops down to the Great Waterfall as giant voxel koi leap upward through the spray past the summit torii gate.
- 10 to 15 s: glide through the Flower Capital along the lantern-lit canal streets, under pink sakura blossoms and arched red bridges up toward Orochi's Castle.
- 15 to 20 s: sweep across Kuri's emerald bamboo grove, red torii path, samurai cottages and autumn maple hills.
- 20 to 25 s: skim over the turquoise sea channel toward Onigashima, circling the colossal horned stone skull dome and the giant katana.
- 25 to 30 s: finish on the final hero reveal of all of Wano Country at sunset into twilight, thousands of warm paper lanterns and castle windows glowing against the sakura trees, with snow-capped Mount Fuji silhouetted behind and Onigashima's skull glowing across the water.

TECHNICAL RULES
- The page fills the window. Draw only the scene and the HUD: no titles, buttons or captions.
- Keep the top right corner (530x80 px, inset 70 px from the right edge) and the bottom left corner (490x120 px, inset 70 px from the left edge) free of the HUD, labels will be placed there.
- Expose window.setTime(t), t in seconds from 0 to 30. It sets the whole scene (construction, waterfalls, leaping koi, drifting sakura petals, boats, townsfolk, lanterns, camera, particles, light, HUD) for that moment. The same t must always give the same picture: simulate with a fixed time step and a seeded random generator, with no dependence on real time. It must work when called with increasing t in steps of 1/30.
- When setTime is not being called, play automatically and loop.

CHECK YOUR WORK
Run `python shot.py 0 6 10 15 20 25 29.9` in this folder. It renders game.html at those moments into shots/ and prints console errors. Look at the pictures, fix what is broken, ugly, hard to see, unrecognizable or empty, and check again. Stop when you are satisfied.

Everything not written above is your decision: art style details, colours, sky, lighting, effects, animation, extra life in the scene. Make it as detailed, colourful and polished as you can.

Your scene will look different from mine. Each run gives a new result.
