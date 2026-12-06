# Eye → Space

An ASCII animation made with Python (`tkinter` + `numpy`): an eye opens, blinks, then the camera zooms into the pupil and flies through space, where a nebula slowly turns into a heart.

## Versions

| File | Iris colour |
|------|-------------|
| `eyes_blue.py` | Blue |
| `eyes_brown.py` | Brown |
| `eyes_purple.py` | Purple |

All three are the same animation. Only the iris colours change.

## Requirements

- Python 3.8+
- `numpy` (`tkinter` is included with most Python installs)

```bash
pip install -r requirements.txt
```

## Run

```bash
python eyes_purple.py
```

Stay on the same colour theme instead of cycling after each loop:

```bash
python eyes_purple.py --theme 0 --no-loop
```

## Options

| Option | Description |
|--------|-------------|
| `--theme NAME\|N` | Colour theme by name or number |
| `--list-themes` | Show the available themes |
| `--rows N` | Number of text rows (default: fits your screen) |
| `--fps N` | Frames per second (default: 30) |
| `--no-loop` | Stay in space instead of fading out and looping |

## Controls

| Key | Action |
|-----|--------|
| `C` | Next colour theme |
| `R` | Restart |
| `Space` | Pause |
| `Esc` | Quit |

## Change the iris colour

Open the theme in `THEMES` and edit these three lines (RGB values from 0 to 1):

```python
iris_a=_c(0.70, 0.28, 0.95),     # light iris colour
iris_b=_c(0.20, 0.06, 0.45),     # dark outer edge
iris_glow=_c(0.26, 0.06, 0.36),  # glow around the inner ring
```
<img width="1328" height="871" alt="image" src="https://github.com/user-attachments/assets/7dc4a3a7-d1f0-49f1-aa50-afe5a103c7e4" />

<img width="1327" height="892" alt="image" src="https://github.com/user-attachments/assets/46ebbf61-9fc0-4913-9615-2ed62faae6f4" />

<img width="1323" height="888" alt="image" src="https://github.com/user-attachments/assets/289f326d-1436-40d6-98dc-5563af6de85d" />
