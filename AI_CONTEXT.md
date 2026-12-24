# AI_CONTEXT.md — Fast Onboarding Snapshot

## Project Identity
- **Title:** The Living Grimoire
- **Genre:** First-person 3D systemic fantasy puzzle game
- **Engine & Language:** Unity 6 LTS (URP) + C#
- **Core Innovation:** **Two-way reality binding** — editing floating words in 3D prose rewrites live physics and materials at runtime, while 3D physical and chemical reactions dynamically rewrite the prose to manufacture new stealable words.
- **Shippable V1 Scope:** **"Chapter I: The Chasm Vault"** — a single deep vertical-slice dungeon room playable in WebGL on itch.io (1-month sprint).

---

## Core Gameplay Loop
1. **Look-to-Read:** Aiming the reticle at an interactive entity reveals its live world-space prose sentence (e.g., *"a heavy iron crate"*).
2. **Arcane Quill:** Steal/carry a word on the quill tip and swap or transfer it onto another entity's sentence. Objects **stay in place** and never merge or teleport—only their traits change.
3. **Ink Focus Meter:** Hold `Tab` or `RMB` to enter slow-motion (`30%` time-scale) for `2.5–3.0s` while aiming/swapping words mid-flight. At `0%`, slow-mo snaps back to `100%` until recharged.
4. **Hands-On Physics:** Pick up (`E`) and throw (`LMB`) lightweight objects to trigger momentum impacts, counterbalance drawbridges, or ignite nearby targets.
5. **Two-Way Reality Binding:** Igniting a `WOODEN` crate spawns the `BURNING` word in its prose, which can then be stolen with the quill and carried elsewhere.

---

## Two-Layer Architecture
| Assembly / Layer | Path | Responsibility | Unity Dependency |
| :--- | :--- | :--- | :--- |
| **`GrimoireCore`** | `Assets/_Project/Core/` | Pure C# AST sentences, trait slots & conservation rules, `chemistry_rules.json` evaluator, `CommandHistory` (`Undo`/`Reset`). | **None** (Zero `UnityEngine` imports) |
| **`Grimoire3D`** | `Assets/_Project/Runtime/` | First-person controller, Look-to-Read raycaster, Arcane Quill, `GrimoireEntity` adapter, `Rigidbody`/joint physics, chemistry emitters, Golem 3-state FSM, UI. | **Unity 6 URP** (`PhysX`, `NavMesh`, `TMP`, `Shader Graph`) |

---

## Repository Folder Map
- `docs/` — Project documentation (`REQUIREMENTS.md`, `ARCHITECTURE.md`, `TECH_STACK.md`, `BEST_PRACTICES.md`, `DECISIONS.md`, `PROGRESS.md`, `ROADMAP.md`)
- `Assets/_Project/Core/` — `AST/`, `Traits/`, `Chemistry/`, `Commands/` (pure C#)
- `Assets/_Project/Runtime/` — `Player/`, `Entities/`, `Chemistry/`, `Level/`, `UI/` (Unity 3D adapters)
- `Assets/_Project/Data/` — JSON chemistry rules & entity configs
- `Assets/_Project/Prefabs/`, `Art/KayKit/`, `Art/Shaders/`, `Audio/`, `Scenes/` — Unity assets
- `Assets/Tests/EditMode/` & `Assets/Tests/PlayMode/` — NUnit unit & integration tests

---

## The 7 Level 1 Entities ("The Chasm Vault")
1. **Brazier** — `"a burning iron brazier"` (source of `BURNING`)
2. **Crate** — `"a wooden crate"` (burnable bridge/fuel/weight candidate)
3. **Floating Orb** — `"a weightless glass orb"` (source of `WEIGHTLESS` & fragile `GLASS`)
4. **Carved Figurine** — `"a tiny iron figurine"` (source of `TINY` & `IRON`)
5. **Counterweight** — `"a giant heavy iron counterweight"` (holds drawbridge down; source of `GIANT` / `HEAVY`)
6. **Vault Golem** — `"a giant iron golem"` (3-state FSM: Patrol → Windup → Charge)
7. **Vault Barrier** — `"a giant ice barrier"` (blocks exit; melts via `BURNING` or shatters if turned `GLASS` and struck)

---

## Documentation Index
- [REQUIREMENTS.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/REQUIREMENTS.md) — Mechanics, trait conservation, chemistry matrix, Level 1 spec
- [ARCHITECTURE.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/ARCHITECTURE.md) — Layering, AST, Strategy/Observer/Command patterns, folder map
- [TECH_STACK.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/TECH_STACK.md) — Locked engine, libraries, and rationale
- [BEST_PRACTICES.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/BEST_PRACTICES.md) — `.asmdef` isolation, testing, Git, and Unity Editor workflow
- [DECISIONS.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/DECISIONS.md) — Architecture Decision Records (ADR-001 to ADR-005)
- [PROGRESS.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/PROGRESS.md) — Phase/task checklist and execution log
- [ROADMAP.md](file:///Users/aryanchauhan/My%20Workspace/living-grimoire/docs/ROADMAP.md) — 4-week Shippable V1 plan + V2 expansion

---

## Current Status
**Task 1.1a complete** (Repo folder structure, Git hygiene, and all 10 documentation files created).  
**Next:** Install Unity 6 LTS (URP) and execute **Task 1.1b** (Unity project initialization & `.asmdef` assembly definitions).
