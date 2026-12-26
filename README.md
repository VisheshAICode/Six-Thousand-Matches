# Six Thousand Matches

**I burned 6,000 matches. One thing did not burn.**

Six thousand matches stand close together. One of them is lit. The fire finds its own way from match to match until everything is black. Only 777 matches in the middle are left, and they form a heart that beats.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- A real spreading fire: every burning match heats its neighbours, and a match lights when it is hot enough
- 5,223 matches burn, 777 survive
- Sticks turn black, bend and keep glowing
- Flames, sparks and smoke that rise and drift
- The fire lights the field around it
- A heart that beats while the embers glow
- Play with fire: click anywhere to light a match, or switch the protection of the heart off
- No image files, no 3D models, no video footage

## Technologies

Python, NumPy, Numba (fast simulation), ModernGL (OpenGL 3.3, GLSL shaders) and pygame-ce (window).

## Dependencies

Python 3.10 or newer and a graphics card with OpenGL 3.3. The packages are listed in `requirements.txt`.

## Installation

Unzip `Six_Thousand_Matches.zip`, open a terminal in the folder and run:

```bash
pip install -r requirements.txt
```

## Run it

```bash
python main.py
```

The first start takes some seconds longer, because Numba prepares the simulation.

Other ways to start:

```bash
python main.py --size 1200 1235      bigger window
python main.py --frames out          save all 570 pictures into the folder "out"
```

## Controls

| Control | What it does |
|---|---|
| Click | Light a match at this spot |
| `N` | New matches, nothing burns: you light the first one |
| `H` | Switch the protection of the heart off or on |
| `R` | The story from the beginning |
| `1` to `4` | Jump to Spark, Fire, Storm or Heart |
| Drag | Orbit the camera |
| Scroll | Zoom |
| `Space` | Pause |
| `S` | Save a picture |
| `Esc` | Close |

The program has no sound: the music in the reel was made separately.

**Slow computer?** Use a smaller window, for example `--size 600 618`.

## Project structure

```
Six_Thousand_Matches/
├── main.py             story, camera, window and controls
├── field.py            where the matches stand, and the heart
├── fire.py             heat, flames, sparks and smoke
├── studio.py           drawing and light
├── requirements.txt
└── README.md
```

## How it works

1. `field.py` places the matches in a sunflower spiral, so they stand close together everywhere without looking like a grid.
2. `fire.py` moves time forward in 120 small steps for every second. Burning matches give heat to their neighbours. Above a limit, a match lights.
3. Only the first match and the strength of the air are planned. The path of the fire is not.
4. A formula decides which matches belong to the heart. Those can become hot, but they do not light.
5. `studio.py` draws every match only once and lets the graphics card repeat it 6,000 times.

## Make it yours

- Another shape: change `in_heart` in `field.py`
- Faster or slower fire: `draught` in `main.py`
- Number of matches: `COUNT` in `field.py`
- Colour of the heads: `vec3(.90, .030, .180)` in `studio.py`

This is only a simulation. Please do not try it with real matches.
