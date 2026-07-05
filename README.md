# Saving The Marvins

![Saving The Marvins Banner](readme_images/saving_the_marvins.png)

> A first-person puzzle / educational adventure game that turns abstract programming concepts into hands-on, physics-based gameplay.

---

## Table of Contents

- [About](#about)
- [Story & Concept](#story--concept)
- [Gameplay](#gameplay)
- [Controls](#controls)
- [Features](#features)
- [Getting Started](#getting-started)
- [Tech Stack](#tech-stack)
- [Screenshots](#screenshots)
- [Credits](#credits)

---

## About

**Saving The Marvins** is a Unity-powered educational game designed to help beginners understand programming loops (`for` loops, `while` loops) by making code tangible.

Abstract ideas like loops can be confusing when you only see them on a screen. This game solves that problem by turning code into **physical objects** the player can interact with, move, and place to solve puzzles.

![Introduction](readme_images/introduction.png)

---

## Story & Concept

### Who are the Marvins?

The **Marvins** are small, red, capsule-shaped creatures with a long history — from the Ice Age to landing on the moon and surviving countless great wars. Now, they are trapped in a corrupt loop inside a high-tech prison simulation.

You play as the **Lab Technician**. The computer system feeding the Marvins has crashed, and the code keeping them alive is broken. It is up to you to repair the loops, feed the Marvins, and free them from their digital prison.

| | |
|---|---|
| **Genre** | First-Person Puzzle / Educational Adventure |
| **Innovation** | Physics-based programming education |
| **Platform** | Unity Game Engine |

![Story & Concept](readme_images/story_and_concept.png)

---

## Gameplay

1. **Find food** for the imprisoned Marvins.
2. **Solve the loop** by finding the correct missing variable.
3. **Place the variable block** into the input box to complete the loop.
4. **Watch the result** on the CCTV wall — the right answer feeds the Marvins, the wrong one causes the system to fail.

Each puzzle presents a loop with a missing piece. You must explore the lab, find the correct value, and insert it. If the loop runs correctly, food spawns and the Marvins survive. Choose incorrectly, and the system turns red — the Marvins starve or overeat.

### Objectives

- Feed the Marvins.
- Solve each loop by supplying the correct variable.
- Free the Marvins from the corrupted simulation.

---

## Controls

| Key | Action |
|---|---|
| `W` | Move forward |
| `S` | Move backward |
| `A` | Move left |
| `D` | Move right |
| `Space` | Jump |
| `Shift` | Sprint / increase speed |
| `Mouse` | Look around |
| `Interact` | Pick up and place grabbable objects |

The game uses a **Character Controller** for movement and **raycasting** for interaction. The camera fires an invisible laser forward every frame; objects tagged as `Grabbable` can be picked up, so you never accidentally grab the floor or walls.

---

## Features

- First-person exploration inside a high-tech laboratory.
- Loop-based puzzles that teach real programming logic.
- Physics-based object interaction (grab, carry, place blocks).
- Visual feedback through a CCTV wall showing the Marvins' state.
- Win/Lose reactions based on whether the loop variable is correct.
- Educational focus on making abstract code concrete and visual.

---

## Getting Started

### Requirements

- Unity Editor `6000.0.60f1` (check `ProjectSettings/ProjectVersion.txt` for the exact version)
- A Windows, macOS, or Linux machine capable of running Unity

### Run the project

1. Clone the repository:
   ```bash
   git clone https://github.com/ICEQ-JO/unity-marvinTheGame-C-.git
   ```
2. Open the cloned folder in **Unity Hub**.
3. Open the project with the recommended Unity version.
4. Open the main scene and press **Play**.

---

## Tech Stack

- **Engine:** Unity
- **Language:** C#
- **Rendering:** URP (Universal Render Pipeline)
- **Core Systems:**
  - `Character Controller` for first-person movement
  - `Physics.Raycast` for interaction and line-of-sight mechanics
  - `int.TryParse` to convert object tags into loop variables
  - Prefab spawning for food and feedback systems

---

## Screenshots

| Title | Story & Concept |
|---|---|
| ![Saving The Marvins](readme_images/saving_the_marvins.png) | ![Story & Concept](readme_images/story_and_concept.png) |

| Introduction |
|---|
| ![Introduction](readme_images/introduction.png) |

---

## Credits

- **Presented by:** Khalid Khudari
- **Project:** Saving The Marvins
- Built as an educational game project using Unity and C#.

---

Feel free to fork, contribute, or use this project as a base for your own educational games!
