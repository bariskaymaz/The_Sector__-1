# The Sector - Technical Blueprint & Gameplay Architecture

**The Sector** is an atmospheric, narrative-driven first-person puzzle-adventure game (Escape Room concept) developed in Unreal Engine. This project seamlessly integrates immersive environmental storytelling with robust, object-oriented software architecture.

## 📌 Project Overview
* **Engine:** Unreal Engine
* **Language & Scripting:** C++, Blueprint Visual Scripting
* **Key Technologies:** Lumen (Dynamic Lighting), Nanite, NavMesh AI, 3D Spatial Audio
* **Genre:** Hybrid FPS / Environmental Storytelling / Puzzle
* **Scope:** 5–10 Minute Intense Vertical Slice

---

## ⚙️ Core Systems & Code Architecture

As the **Project Lead and Core Programmer**, I engineered the foundational gameplay mechanics, interactive environments, and AI navigation systems. The repository contains the source code for the following systems:

### 1. Player Mechanics & Interaction Infrastructure
* **Advanced FPS Controller:** Developed character movement, aiming, firing, and a restricted ammunition/health management system.
* **Modular Interaction System:** Built a scalable interaction framework using custom trigger mechanisms to handle player engagement with world objects, including doors, readable notes, and data terminals.

### 2. Artificial Intelligence & Threat Management
* **Behavior Tree & Blackboard Integration:** Designed the security droid AI using state-driven behavior trees for high-performance decision-making.
* **Dynamic Patrol Logic:** Configured enemy agents to navigate strategically along designated routes utilizing the `NavMesh` system, ensuring they adapt seamlessly to cover areas within the environment.
* **Perception & Pursuit:** Implemented multi-sensory sight and sound detection metrics that switch the AI from passive patrol to aggressive pursuit once the player is spotted.

### 3. Keypad & Environmental Hacking Terminals
* **Interactive Data Pads:** Coded UI/UX-backed hacking terminals where players analyze scattered clues (post-its, computer screens, audio logs) to input bypass codes.
* **Trigger Box Framework:** Established safe zones and progression gates through `Trigger Box` systems tied directly to magnetic doors and audio playbacks.

---

##
