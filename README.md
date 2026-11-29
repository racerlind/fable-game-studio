# Fable 5.2 game studio

**16 open-source repos that turn one person with Fable 5.2 into a game studio.** Agents, engines, 3D, physics, level editors, sound, story and multiplayer.

### ▶ Open it: [racerlind.github.io/fable-game-studio](https://racerlind.github.io/fable-game-studio/)

Every card plays a live preview drawn in code. Click a card, filter by stage, search, or switch to the grid.

![The stack view](assets/stack.jpg)

## The 16 repos

| # | Repo | What it does | Link |
|---|---|---|---|
| 01 | **/godot-mcp** | Fable 5.2 drives the Godot editor: opens the project, runs the scene, reads errors and fixes them | [Coding-Solo/godot-mcp](https://github.com/Coding-Solo/godot-mcp) |
| 02 | **/unity-mcp** | Lets Fable 5.2 build scenes, scripts and assets inside Unity | [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp) |
| 03 | **/blender-mcp** | Describe a prop in one sentence, it gets modelled and textured in Blender | [ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp) |
| 04 | **Godot** | The free, open engine: 2D and 3D, desktop, web and mobile | [godotengine/godot](https://github.com/godotengine/godot) |
| 05 | **Phaser** | Fast 2D games that run in any browser | [phaserjs/phaser](https://github.com/phaserjs/phaser) |
| 06 | **KAPLAY** | Small, fun 2D games in a few lines of JavaScript | [kaplayjs/kaplay](https://github.com/kaplayjs/kaplay) |
| 07 | **three.js** | 3D worlds in the browser | [mrdoob/three.js](https://github.com/mrdoob/three.js) |
| 08 | **react-three-fiber** | three.js scenes as React components | [pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) |
| 09 | **Rapier** | Real physics: crates, ragdolls, cars, collisions | [dimforge/rapier](https://github.com/dimforge/rapier) |
| 10 | **LDtk** | Paint levels tile by tile | [deepnight/ldtk](https://github.com/deepnight/ldtk) |
| 11 | **Tiled** | Maps with layers: ground, walls, collisions | [mapeditor/tiled](https://github.com/mapeditor/tiled) |
| 12 | **Blockbench** | Low-poly characters and props | [JannisX11/blockbench](https://github.com/JannisX11/blockbench) |
| 13 | **jsfxr** | Retro sound effects in one click | [chr15m/jsfxr](https://github.com/chr15m/jsfxr) |
| 14 | **howler.js** | Music and sound in every browser | [goldfire/howler.js](https://github.com/goldfire/howler.js) |
| 15 | **ink** | Branching dialogue and story choices | [inkle/ink](https://github.com/inkle/ink) |
| 16 | **Colyseus** | Multiplayer servers: rooms, matchmaking, synced players | [colyseus/colyseus](https://github.com/colyseus/colyseus) |

**Pipeline:** idea > level > physics > sound > story > online > ship

![godot-mcp live](assets/deep-dive.jpg)

![All 16 in a grid](assets/grid.jpg)

## Run it yourself

One static page, no build step.

```bash
git clone https://github.com/racerlind/fable-game-studio
cd fable-game-studio
python3 -m http.server 8000
# open http://localhost:8000
```

Built with Claude. Previews are drawn on canvas in `index.html`; repo names and links point to each project's own GitHub page.
