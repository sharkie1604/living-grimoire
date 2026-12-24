# TECH_STACK.md — Locked Technologies & Justification

## 1. Locked Technology Stack

| Layer / Domain | Technology | Purpose in *The Living Grimoire* |
| :--- | :--- | :--- |
| **Game Engine** | **Unity 6 LTS (URP)** | 3D rendering, physics, WebGL2 export, and Universal Render Pipeline lighting/shaders. |
| **Primary Language** | **C#** | Pure C# systemic core (`GrimoireCore`) + Unity runtime adapters (`Grimoire3D`). |
| **Automated Testing** | **Unity Test Framework (NUnit)** | EditMode unit tests for `GrimoireCore` + PlayMode integration tests for `Grimoire3D`. |
| **3D Physics** | **PhysX (`Rigidbody`, `ConfigurableJoint`)** | Real-time mass/scale changes, throwable momentum, and counterweight drawbridge torque. |
| **AI Navigation** | **Unity AI Navigation (`NavMesh`)** | Baked dungeon floor navigation for the Vault Golem 3-state FSM. |
| **UI & World-Space Text** | **UI Toolkit / TextMeshPro (TMP)** | Crisp world-space floating prose sentences and HUD (Ink Focus meter, Quill slot). |
| **Shaders & VFX** | **URP Shader Graph** | Procedural materials for `BURNING`, `FROZEN`, `GLASS` refraction, and word-highlight outlines. |
| **Greyboxing** | **ProBuilder** | Rapid Week 2 blockout of *Chapter I: The Chasm Vault* before final art pass. |
| **3D Art Assets** | **KayKit Dungeon Pack 1.1 (CC0)** | Modular low-poly dungeon walls, braziers, crates, chains, and props with zero licensing friction. |
| **Typography** | **Google Fonts (*Cinzel* & *EB Garamond*)** | High-contrast fantasy serif fonts for diegetic grimoire prose and HUD headers. |
| **Version Control** | **Git + Git LFS** | Source tracking + LFS binary tracking for `.fbx`, `.png`, `.wav`, and `.ttf` assets. |
| **Web Hosting** | **itch.io (WebGL2)** | Frictionless browser-playable Shippable V1 vertical slice. |
| **Dev Environment** | **macOS (Apple Silicon M4 Pro) + Antigravity / VS Code** | Fast native Apple Silicon Unity Editor builds, C# editing, and AI-assisted micro-task workflow. |

---

## 2. Why This Stack (and Why Alternatives Were Rejected)

### Why Unity 6 LTS (URP) + C#
- **WebGL2 Maturity:** Unity 6 URP produces reliable, self-contained WebGL2 builds for itch.io with full support for PhysX, TextMeshPro, and Shader Graph.
- **Assembly Definitions (`.asmdef`):** Native `.asmdef` boundaries let us enforce a zero-`UnityEngine` pure C# core (`GrimoireCore`) tested in milliseconds via NUnit EditMode.
- **PhysX Joints:** `ConfigurableJoint` and `Rigidbody` mass scaling make the counterweight drawbridge and momentum-based glass shattering work out of the box without custom physics math.

### Why Alternatives Were Not Selected
- **Unreal Engine 5:** Overkill for a stylized low-poly 1-month sprint; WebGL/browser export is no longer officially supported in UE5, which would block our frictionless itch.io V1 deliverable.
- **Godot 4.8 (`.NET`):** C# WebGL export in Godot 4 has historically faced WASM/AOT limitations compared to GDScript, creating unnecessary risk for a 4-week browser-playable deadline.
- **Three.js / React Three Fiber:** Requires assembling physics (Rapier/Cannon), navmesh pathfinding, shader tooling, and scene/prefab editors from scratch, slowing down level iteration and physics tuning.
