# The Living Grimoire

**The Living Grimoire** is a first-person 3D systemic fantasy puzzle game built in **Unity 6 LTS (URP) + C#**. Its core innovation is **two-way reality binding**: editing floating words in 3D prose rewrites live physics and materials at runtime, and 3D physical and chemical reactions dynamically rewrite the prose to manufacture new stealable words.

> **1-Month Shippable V1 Deliverable:** **"Chapter I: The Chasm Vault"** — a complete, systemic vertical-slice dungeon room playable in WebGL on itch.io, featuring 7 interactive entities, 10 conserved/transferable traits, emergent chemistry reactions, and multiple non-scripted puzzle solutions.

---

## Live Playable Build & Demo

- **Live Playable WebGL Link (itch.io):** *Coming in Week 4 — Task 8.1 / 8.2*
- **Gameplay Demo GIF:** *Coming in Week 4 — Task 8.1 / 8.2*

---

## Core Gameplay Mechanics & Controls

| Input | Action | Description |
| :--- | :--- | :--- |
| **`WASD` + Mouse + `Space`** | Move / Look / Jump | Standard first-person navigation across the vault. |
| **Aim Reticle** | **Look-to-Read** | Focusing on an interactive entity reveals its live world-space prose sentence (e.g., *"a giant iron golem"*). |
| **`E`** | **Grab / Drop** | Pick up or release lightweight physical objects (`TINY`, `WEIGHTLESS`, or normal-mass crates/orbs). |
| **`LMB` (when holding object)** | **Throw** | Launch a held object with physics momentum (e.g., throw a `GLASS` orb > `6 m/s` to shatter it, or hurl a `BURNING` crate). |
| **`LMB` (Arcane Quill)** | **Steal / Swap Word** | Lift an adjective from an entity's prose onto the Arcane Quill tip, then swap or transfer it onto another entity. Objects stay in place—only traits change. |
| **`Tab` / `RMB` (Hold)** | **Ink Focus Meter** | Slows time to `30%` for `2.5–3.0s` to aim at fast-moving objects or swap words mid-flight. Snaps back to `100%` when depleted until recharged. |
| **`Z`** | **Atomic Undo** | Reverts the last word edit via `CommandHistory`, restoring both prose and 3D traits. |
| **`R`** | **Reset Page** | Resets the entire room's prose and physics state to prevent any soft-locks. |

---

## High-Level Architecture

The codebase enforces a strict two-layer boundary using Unity Assembly Definitions (`.asmdef`):

```text
+-------------------------------------------------------------------+
|                  Grimoire3D (Unity 6 URP Adapter)                 |
|  Player Controller | Look-to-Read Raycaster | Arcane Quill        |
|  GrimoireEntity    | Rigidbody / Joints     | Chemistry Emitters  |
|  Golem 3-State FSM | World-Space TMP UI     | Shader Graph FX     |
+---------------------------------+---------------------------------+
                                  |  Events & Commands
                                  v  (Zero UnityEngine in Core)
+-------------------------------------------------------------------+
|                   GrimoireCore (Pure C# Engine)                   |
|  LiveSentence AST  | Trait Slots & Grammar  | Chemistry Rule Eval |
|  Word Conservation | CommandHistory (Z / R) | EditMode NUnit      |
+-------------------------------------------------------------------+
```

- **Upward (3D → Prose):** Physical collisions and chemistry timers (`BURNING` igniting `WOODEN`, `BURNING` melting `ICE`) mutate entity traits in `GrimoireCore`, which fires `SentenceUpdated` events to rewrite the floating prose and spawn new stealable words.
- **Downward (Prose → 3D):** Swapping a word with the Arcane Quill executes an atomic `ICommand` in `GrimoireCore`, firing `EntityTraitsChanged` to update mass, scale, materials, colliders, and physics joints in `Grimoire3D`.

---

## Local Setup Instructions

1. **Prerequisites:**
   - **Unity 6 LTS** (with **Universal Render Pipeline (URP)** and **WebGL Build Support** modules installed).
   - **Git + Git LFS** (`git lfs install` before cloning or pulling binary assets).
   - macOS (Apple Silicon / Intel) or Windows 10/11.
2. **Clone & Open:**
   ```bash
   git lfs install
   git clone <repository-url>
   cd living-grimoire
   ```
   Open the root folder in **Unity Hub** using **Unity 6 LTS**.
3. **Run Automated Tests:**
   - Open **Window → General → Test Runner** in Unity.
   - Run **EditMode** tests to verify pure C# `GrimoireCore` logic (AST grammar, trait swaps, chemistry rules, Undo/Reset).
   - Run **PlayMode** tests to verify 3D physics, anti-clipping overlap guards, and chemistry propagation.

---

## Project Documentation

- [REQUIREMENTS.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/REQUIREMENTS.md) — Functional/non-functional specs, trait grammar, Level 1 entities, and chemistry matrix
- [ARCHITECTURE.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/ARCHITECTURE.md) — Two-layer design, AST, Strategy/Observer/Command patterns, and folder map
- [TECH_STACK.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/TECH_STACK.md) — Locked technologies and rationale
- [BEST_PRACTICES.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/BEST_PRACTICES.md) — Coding standards, `.asmdef` boundaries, testing, and Git workflow
- [DECISIONS.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/DECISIONS.md) — Architecture Decision Records (ADRs)
- [PROGRESS.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/PROGRESS.md) — Live phase/task checklist and execution log
- [ROADMAP.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/ROADMAP.md) — 1-month Shippable V1 micro-task plan + V2 expansion
