<div align="center">

# 🏗️ Build Hunt

### 🔨 Demolish. Sort. Load.
#### A pixel art puzzle game for mobile, with levels made and balanced by AI.

![Unity](https://img.shields.io/badge/Unity-6-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?logo=csharp&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Android-3DDC84?logo=apple&logoColor=white)
![Status](https://img.shields.io/badge/Status-Closed%20Source-red)

<img src="screenshots/cover.png" alt="Build Hunt cover" width="320">

**[▶️ Play the web demo](https://emiukob.github.io/games/build-hunt/)**

</div>

---

> [!IMPORTANT]
> **This repository is a showcase page only.** The source code, assets and builds of Build Hunt are **proprietary and are not published here.**
> The game is a commercial-grade project and may be released as a paid title or licensed to a publisher.

---

## 🎮 About the Game

**Build Hunt** is a mobile puzzle game where you manage demolition logistics while a crew of workers breaks down giant pixel art pictures and loads the colored blocks into matching trucks.

Pick the right truck, send your workers to haul matching blocks, fill every truck to its capacity and clear the board. Choose the trucks in the wrong order and the parking area fills up.

Easy to learn in seconds, with enough planning depth to keep every level interesting.

## 📸 Screenshots

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">🟢 Easy · Level 54</th>
      <th align="center">🟡 Medium · Level 18</th>
      <th align="center">🟠 Hard · Level 66</th>
      <th align="center">🔴 Boss · Level 70</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="screenshots/ingame/easy_kawaii_strawberry.png" width="200" alt="Easy level: Kawaii Strawberry"></td>
      <td align="center"><img src="screenshots/ingame/corgi_pup.png" width="200" alt="Medium level: Corgi Pup"></td>
      <td align="center"><img src="screenshots/ingame/hard_vintage_typewriter.png" width="200" alt="Hard level: Vintage Typewriter"></td>
      <td align="center"><img src="screenshots/ingame/boss_grand_pipe_organ.png" width="200" alt="Boss level: Grand Pipe Organ"></td>
    </tr>
    <tr>
      <td colspan="4" align="center"><sub>Real in-game captures, one per difficulty role. Levels 66 and 70 were drawn by the LLM agent; all four were balanced with the PPO playtester and the curve tuner.</sub></td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th align="center">Main Menu</th>
      <th align="center">Truck Logistics</th>
      <th align="center">Build Complete</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="screenshots/ingame/main_menu.png" width="220" alt="Main menu"></td>
      <td align="center"><img src="screenshots/trucks.png" width="220" alt="Truck Logistics Queue"></td>
      <td align="center"><img src="screenshots/victory.png" width="220" alt="Build complete: the finished picture is delivered by crane"></td>
    </tr>
    <tr>
      <th colspan="2" align="center">🎨 First levels: handcrafted in LibreSprite</th>
      <th align="center">🏛️ Art Gallery</th>
    </tr>
    <tr>
      <td colspan="2" align="center"><img src="screenshots/LibreSprite.png" width="460" alt="Handcrafted Pixel Art in LibreSprite"></td>
      <td align="center"><img src="screenshots/gallery.png" width="220" alt="Art Gallery"></td>
    </tr>
  </tbody>
</table>

</div>

---

## 🤖 The AI Level Pipeline

Drawing and balancing puzzle levels by hand does not scale. I built a pipeline that takes a level from a drawing to a balanced level in the game, with three AI models doing the creative and testing work.

<div align="center">
<img src="screenshots/ai/pipeline.png" alt="AI level pipeline" width="900">
</div>

### 1 · An LLM agent draws the levels

An LLM agent draws each level picture **in code** (a small pixel-art drawing API), renders it, then reviews its own silhouette, values and colors and fixes the mistakes. It has drawn 97 pictures this way. Below: nine of them.

<div align="center">
<img src="screenshots/ai/agent_drawings.png" alt="Pixel art drawn by the LLM agent" width="480">
</div>

### 2 · LevelFactory turns the picture into a puzzle

A Python tool converts the picture into a playable level:

- snaps colors to the game's 19-color block palette and runs **color-distance and color-blindness checks** (CIELAB ΔE and CVD simulation), so no two block colors can be confused
- peels the picture **layer by layer from the outside in** (the blocks a worker can reach first, then the ones behind them)
- builds the truck queue and uses **beam search to guarantee the level is solvable** before it can be exported to Unity

<div align="center">
<img src="screenshots/ai/levelfactory_review.png" alt="LevelFactory review sheet" width="900">
<br><sub>Review sheet of a boss level: the picture, its onion layers (outside → core), solver telemetry and an in-game preview.</sub>
</div>

### 3 · A PPO agent playtests every level

I trained a **PPO agent in PyTorch** that learned to play Build Hunt by itself, on levels of any size and shape. It plays every level **300 times in about one second** and reports:

- win rate and a difficulty score from 0 to 100
- how many parking slots a strong player really needs
- where losses happen and how close the player got
- which truck colors jam the slots, with a plain-language suggestion for the designer

The simulator follows the game's real rules, including how workers walk from their truck's parking slot to the nearest reachable block. A Unity editor panel runs the same playtest in one click.

### 4 · The curve tuner balances the game

Keeping every picture as it is, the tuner searches truck orders and truck sizes, checks every candidate with beam search, lets the PPO agent play it, and keeps the one closest to the level's slot on a **sawtooth difficulty curve**: easy → medium → hard, a boss every 10th level, an easy level right after each boss.

<div align="center">
<img src="screenshots/ai/difficulty_curve.png" alt="Difficulty curve" width="900">
</div>

### 5 · A local LoRA drafts new level art offline

I trained a **Stable Diffusion LoRA in PyTorch** on the agent's 97 drawings (6 GB GPU, about 48 minutes). It runs locally, without the online agent, and drafts new level art in the game's style.

<div align="center">
<img src="screenshots/ai/lora_base_vs_lora.png" alt="Base Stable Diffusion vs our LoRA" width="900">
<br><sub>Same prompt and seed, subjects the LoRA has never seen. Top: base SD 1.5. Bottom: with the LoRA.</sub>
</div>

| Measurement (subjects never seen in training) | Base SD 1.5 | + LoRA |
|---|---|---|
| CLIP style similarity to the game's art | 0.79 | **0.89** |
| CLIP prompt match | 0.36 | 0.36 |
| Drafts that LevelFactory turned into solvable levels | – | **30 / 30** |

### 🧠 Methods at a glance

| Stage | Methods | What it gives |
|---|---|---|
| Drawing | LLM agent with tool use, render → self-critique → fix loop | Level pictures in one consistent style |
| Color safety | CIELAB ΔE color distance, color-vision-deficiency simulation | No two block colors can be confused |
| Puzzle structure | Reachability analysis, layer-by-layer ("onion") peeling | Which blocks open up when |
| Solvability | Beam search over truck orders | Every exported level is provably solvable |
| Playtesting | Reinforcement learning: PPO with action masking, Monte Carlo playouts | Win rate, difficulty score, near-miss and jam analysis |
| Balancing | Search over truck orders and sizes with a target difficulty curve | A sawtooth curve across the whole game |
| Generative art | Stable Diffusion fine-tuned with LoRA, CLIP-based evaluation | Offline level drafts in the game's style |

<sub>Only the methods are described here. The implementation, reward design, features, parameters and training data are private.</sub>

---

## ✨ Core Features

- 🧱 **Pixel Art Levels**: Every level is a grid of colored blocks that together form a larger pixel art picture.
- 🚚 **Numbered Trucks**: Each truck targets a specific color and has a fixed capacity that must be filled before it departs.
- 👷 **Worker Logistics**: Workers path-find from their truck to the nearest reachable block of its color and carry it back.
- 🅿️ **Limited Truck Slots**: Only five trucks can be parked at once, so choosing the order matters.
- 📈 **Designed Difficulty Curve**: Easy, medium, hard and boss levels in a sawtooth rhythm, measured by the PPO agent.
- 🎨 **19-Color Block Palette**: Up to 12 colors per level, checked for color-blind safety.
- 📳 **Juicy Feedback**: Particle effects, animated trucks, music, sound and haptic feedback on key actions.
- 🧩 **Jam Detection**: The game detects dead-end states so the player is never silently stuck.

## 🛠️ Technical Highlights

| Area | Details |
|---|---|
| **Engine** | Unity 6, C# |
| **Target Platforms** | iOS & Android (mobile-first, portrait), WebGL demo |
| **Architecture** | Event-driven design (`EventManager`) decoupling grid, trucks, workers and UI |
| **Performance** | Up to 120 FPS, zero-GC object pooling (`WorkerPoolManager`), battery and thermal optimizations |
| **Level pipeline** | LLM drawing agent → Python LevelFactory (palette, color-blindness checks, onion layers, beam-search solver) → Unity `LevelData` export |
| **Playtesting AI** | PPO with action masking in PyTorch, parallel playtests (about 20,000 games per minute), Unity editor panel |
| **Generative AI** | Stable Diffusion 1.5 + LoRA (Diffusers, PEFT), trained in PyTorch on a 6 GB GPU, evaluated with CLIP |

## 🧰 Built With

- **Unity 6** & **C#**
- **Python**, **PyTorch**, **Diffusers / PEFT**, NumPy
- **LLM agents** for drawing levels
- **LibreSprite** for the first, handcrafted levels

## 📅 Status

🚧 **In active development.** Core loop, AI level pipeline, PPO playtester, 67 balanced levels and the mobile build are working. Content, polish and monetization design are in progress.

## 📬 Contact

Interested in the game, a publishing deal or a collaboration?

- 📧 **Email:** [emirbekar2001@gmail.com](mailto:emirbekar2001@gmail.com)
- ▶️ **YouTube:** [@emiukob](https://www.youtube.com/@emiukob)
- 🏝️ **Portfolio:** [emiukob.github.io](https://emiukob.github.io)

## ⚖️ Copyright & License

**© 2026 Emir Bekar. All Rights Reserved.**

Build Hunt, its source code, art, audio, level designs, name and logo are proprietary.
No part of this project may be copied, redistributed, modified, sublicensed or used commercially without prior written permission from the author.
This README and its screenshots are provided for portfolio and promotional purposes only.
