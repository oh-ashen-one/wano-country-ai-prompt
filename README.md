# wano country ai prompt

the exact prompt we gave 4 ai coding models to build wano country (one piece): the high plateau ringed by giant waterfalls with leaping koi, the flower capital and orochi's castle, kuri's bamboo grove and torii path, onigashima's horned skull, and snow-capped mount fuji, as a stylized voxel scene that builds itself.

![one frame from the four-model wano country compare](assets/preview.jpg)

this is not ai video. each strip is real `game.html` that model wrote with three.js, recorded frame by frame.

## quick start

1. make an empty folder and put `PROMPT.md` and `shot.py` in it.
2. paste the contents of `PROMPT.md` into claude code, openai codex, gemini cli, devin, or agy. don't add extra instructions. let it write `game.html`.
3. open `game.html` in a browser, or run the checker the prompt tells the model to use:

```bash
pip install playwright
playwright install chrome
python shot.py 0 6 10 15 20 25 29.9
```

that drops stills into `shots/` at those seconds.

to record your own 30s strip the same way we did (needs ffmpeg):

```bash
python tools/record_strip.py . strip.mp4 900
```

## how the compare was made

every model got the same `PROMPT.md`, byte for byte, in its own empty folder. nobody edited the scene's code after.

each model had to expose `window.setTime(t)` so the same time always gives the same picture. we recorded each unedited `game.html` in headless chrome (swiftshader) at 1080×360, 30 fps, 30 seconds (900 frames), by calling `setTime(i/30)` for every frame.

the vertical cut stacks four strips in a 1080×1920 frame with 240px black bars top and bottom. price is that run's real tokens times the lab's published api list rates (including cache reads). time is wall clock from start to finish of the run. if a run has no token log, we leave the price off. we never invent a number.

layout and the idea of publishing the prompt + `shot.py` come from [tinkerwise's city builds guide](https://tinkerwiseai.com/guide-city-builds). this is our run of that format, not their builds.

## this cut

four models, run on dec 18, 2026 (all started 7:46 am america/new_york). top to bottom:

| strip | model | lab | cli | time | price |
|---|---|---|---|---|---|
| 1 | deepseek-v4-pro-high | deepseek | devin | 30m 18s | $2.68 |
| 2 | glm-5-3-high | z.ai | devin | 22m 14s | $4.91 |
| 3 | gpt-6-luna | openai | codex | 12m 34s | $0.05 |
| 4 | gemini-4-carbon-high | google | agy | 30m 34s | $5.83 |

prices are api-equivalent from each run's token log × each lab's published list rates, per 1M tokens (input / cache read / output):

- deepseek v4 pro: $1.32 / $0.04 / $3.96.
- glm-5.3: $1.40 / $0.26 / $4.40.
- gpt-6 luna: $0.10 / $0.01 / $0.50.
- gemini 4 carbon: $4 / $0.20 / $20 (thinking counted as output).

they are not a share of a monthly plan. almost every token in every run is a cache read from the model re-reading its own file between screenshot checks.

honest notes: the four runs went in parallel, so the wall clock times overlap. every strip you see is a real, unedited recording and every model finished on its first run.

## what's in this repo

- `PROMPT.md`: the prompt, unchanged
- `shot.py`: the checker the prompt tells the model to run
- `tools/record_strip.py`: the frame-by-frame recorder we used for each strip
- `assets/preview.jpg`: one frame from the compare

## about me

i'm ashen. i make ai model compare shorts and other ai videos.

- x: [@ashen_one](https://x.com/ashen_one)
- instagram: [@ASHENONEBOT](https://www.instagram.com/ASHENONEBOT)
- twitch: [ashenonebott](https://www.twitch.tv/ashenonebott)
- tiktok: [@ashenbot](https://www.tiktok.com/@ashenbot)
- clip farm: [clipfarm.com](https://clipfarm.com)

## license

mit. take the prompt, run it, post your scene.
