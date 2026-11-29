# Goldsmiths coursework: Year 1

Coursework from my first year of BSc Computer Science at Goldsmiths, University of London (2021–22).

## Introduction to Programming: side-scrolling platform game (p5.js)

The module built one game in seven stages. Each folder is a complete, runnable snapshot of one stage.

| Stage | What it adds |
| --- | --- |
| [Game Project 1](Year1/Introduction%20to%20Programming%20(2021-22)/Game%20Project%201) | Drawing the scenery with shapes: cloud, mountain, tree, canyon, collectable |
| [Game Project 2](Year1/Introduction%20to%20Programming%20(2021-22)/Game%20Project%202) | The game character in six poses: standing, walking and jumping, left and right |
| [Game Project 3](Year1/Introduction%20to%20Programming%20(2021-22)/Game%20Project%203) | Scenery positioned with variables, responding to the mouse |
| [Game Project 4](Year1/Introduction%20to%20Programming%20(2021-22)/Game%20Project%204) | Keyboard movement and jumping with gravity |
| [Game Project 5](Year1/Introduction%20to%20Programming%20(2021-22)/Game%20Project%205) | Interaction: picking up the collectable and falling into the canyon |
| [Game Project 6](Year1/Introduction%20to%20Programming%20(2021-22)/Game%20Project%206) | A scrolling world built from arrays of clouds, mountains and trees |
| [Game Project 7](Year1/Introduction%20to%20Programming%20(2021-22)/Game%20Project%207) | The finished game: multiple canyons and collectables, score, lives, a flagpole to finish the level, and game over |

The final stage (about 575 lines) splits the game into functions:

- drawing: `drawGameChar`, `drawClouds`, `drawMountains`, `drawTrees`, `drawCanyon`, `drawCollectable`, `renderFlagpole`
- collision and state checks: `checkCanyon`, `checkCollectable`, `checkFlagpole`, `checkPlayerDie`

### Running a stage

Each folder includes `p5.min.js`, so no install is needed. Open its `index.html` in a browser, or serve the folder:

```bash
cd "Year1/Introduction to Programming (2021-22)/Game Project 7"
python3 -m http.server 8000   # then open http://localhost:8000
```

Controls: **A** and **D** to move, **W** to jump.

### Tests

There is no automated test suite. These are visual p5.js sketches whose logic lives inside the draw loop, so they were checked by playing them.
