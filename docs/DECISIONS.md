# DECISIONS.md — Architecture Decision Records (ADRs)

---

## ADR-001: Unity 6 LTS (URP) + C# Over Godot 4.8 or Unreal Engine 5
- **Status:** Accepted
- **Context:** We have a strict 1-month timeline to ship a browser-playable (WebGL) 3D systemic physics puzzle vertical slice with real-time joints, navmesh AI, shader effects, and world-space typography.
- **Decision:** Use **Unity 6 LTS (URP)** with **C#**.
- **Consequences / Tradeoffs:**
  - *Pros:* Proven WebGL2 export pipeline for itch.io, mature PhysX (`Rigidbody` + `ConfigurableJoint`), built-in `NavMesh`, native `.asmdef` assembly isolation, and fast Apple Silicon Editor iteration.
  - *Cons:* Larger project footprint (`Library/` cache) and binary `.unity`/`.prefab` YAML files that cannot be safely hand-edited by AI agents—mitigated by strict `.gitignore` rules and Editor-only scene wiring.

---

## ADR-002: Strict Two-Layer `.asmdef` Split (`GrimoireCore` Pure C# vs. `Grimoire3D` Adapter)
- **Status:** Accepted
- **Context:** Systemic word-rewriting games have complex grammatical, conservation, and chemistry-propagation edge cases that are slow and brittle to debug solely inside live 3D scenes.
- **Decision:** Isolate all AST, trait slot, conservation, chemistry rule, and Undo/Reset command logic inside `GrimoireCore.asmdef` with **zero `UnityEngine` references**, and keep all MonoBehaviours/physics/UI in `Grimoire3D.asmdef`.
- **Consequences / Tradeoffs:**
  - *Pros:* Instantaneous EditMode NUnit test execution, deterministic simulation, clean separation of concerns, and easy portability.
  - *Cons:* Requires an explicit event/command bridge (`GrimoireEntity`, `TraitApplier`) between the two layers, adding a small amount of adapter boilerplate.

---

## ADR-003: Physical Look-to-Read + Arcane Quill + 2.5–3s Ink Focus Meter (30% Slow-Mo)
- **Status:** Accepted
- **Context:** An earlier concept considered a full-room global word-editing menu with near-frozen `8%` slow-motion. While convenient, a global menu breaks first-person spatial immersion and removes urgency from timing-based throws and Golem charges.
- **Decision:** Use diegetic **Look-to-Read** world-space prose, a physical **Arcane Quill** that carries one word at a time (swapping traits in-place without teleporting objects), and a tactical **Ink Focus Meter** (`30%` time-scale for `2.5–3.0s`, snapping back to `100%` at `0%`).
- **Consequences / Tradeoffs:**
  - *Pros:* Keeps the player grounded in 3D first-person space, turns mid-flight word swaps into an exciting skill expression, and preserves clear spatial mental models.
  - *Cons:* Requires crisp world-space TextMeshPro legibility and an `OverlapGuard` when `GIANT` is applied in-place.

---

## ADR-004: Data-Driven `chemistry_rules.json` + Bounded Propagation Over Hardcoded Puzzle Scripts
- **Status:** Accepted
- **Context:** Hardcoding puzzle win checks (e.g., checking if the bridge is down or if a specific item hit the barrier) defeats systemic emergence and makes new interactions brittle.
- **Decision:** Drive all elemental and impact reactions from `chemistry_rules.json` evaluated by `ChemistryEvaluator`, enforcing `MaxPropagationDepth = 4` and per-entity cooldowns.
- **Consequences / Tradeoffs:**
  - *Pros:* Enables emergent, multi-path solutions (melting vs. shattering the barrier, burning crates to manufacture `BURNING`), prevents infinite fire loops, and allows tuning timers/thresholds without recompiling C#.
  - *Cons:* Requires careful playtesting of edge cases (e.g., `GIANT` clipping, drawbridge joint stability), addressed via `OverlapGuard` and Atomic Undo (`Z`) / Page Reset (`R`).

---

## ADR-005: Stylized Low-Poly CC0 Assets (KayKit Dungeon 1.1) + Single Deep Vertical Slice for V1
- **Status:** Accepted
- **Context:** Custom 3D modeling or multi-chapter content creation would consume the entire 4-week sprint before systemic mechanics and WebGL polish are finished.
- **Decision:** Scope Shippable V1 to a single deep vertical slice (**"Chapter I: The Chasm Vault"**) using **KayKit Dungeon Pack 1.1 (CC0)** + **ProBuilder** greyboxing and URP Shader Graph.
- **Consequences / Tradeoffs:**
  - *Pros:* Guarantees a cohesive, atmospheric dungeon aesthetic and a polished, bug-free itch.io WebGL release within 1 month.
  - *Cons:* Limits V1 to 1 room and 10 starter traits; multi-chapter progression and AI Mind slots are cleanly deferred to Phase 9 (V2).
