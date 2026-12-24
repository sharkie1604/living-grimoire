# ROADMAP.md — 1-Month Micro-Task Execution Plan & V2 Expansion

> **Execution Rule:** Complete **one micro-task at a time** in strict numerical order. Update `docs/PROGRESS.md`, `NOTES.md`, and `INTERVIEW.md` after every task.

---

## Week 1: Foundation & Pure C# `GrimoireCore`

### Phase 1: Foundation & Project Setup
- **Task 1.1a — Repo Structure, Git Hygiene & Project Docs** *(Complete)*
  - Create directory skeleton, `.gitkeep` placeholders, `.gitignore`, `.gitattributes` (LFS), empty `NOTES.md`/`INTERVIEW.md`, and all 10 documentation files.
- **Task 1.1b — Unity 6 LTS (URP) Init & `.asmdef` Boundaries**
  - Initialize Unity 6 LTS (URP) project settings, create `GrimoireCore.asmdef` (`noEngineReferences: true`), `Grimoire3D.asmdef`, `GrimoireCore.Tests.asmdef`, and `Grimoire3D.Tests.asmdef`, and verify NUnit Test Runner.

### Phase 2: Pure C# `GrimoireCore` Engine
- **Task 2.1 — LiveSentence AST & GrammarRenderer**
  - Build `WordToken`, `LiveSentence`, and `GrammarRenderer` enforcing `"a"`/`"an"` article agreement and `ScaleWeight → Element → Material → Noun` slot order, with EditMode NUnit tests.
- **Task 2.2 — Trait System & Conservation Rules**
  - Define `WordSlot`, `TraitType` (10 starter traits), `ITraitBehaviour`, and `TraitConservationValidator` (1-for-1 `Material`/`ScaleWeight` swaps, transferable/manufacturable `Element`), with EditMode NUnit tests.
- **Task 2.3 — Data-Driven Chemistry Evaluator**
  - Author `chemistry_rules.json` and `ChemistryEvaluator` supporting `BURNING + WOODEN` (`1.0s`), `BURNING + ICE` (`2.0s`), `FROZEN + BURNING`, `GLASS` impact (`> 6.0 m/s`), `MaxPropagationDepth = 4`, and per-entity cooldowns, with EditMode NUnit tests.
- **Task 2.4 — Command Pattern (`Undo` & `Reset Page`)**
  - Implement `ICommand`, `SwapWordCommand`, `TransferElementCommand`, and `CommandHistory` for atomic Undo (`Z`) and Page Reset (`R`), with EditMode NUnit tests.

---

## Week 2: 3D Greybox, Trait Adapter & Grimoire Mode UI

### Phase 3: First-Person Controller, Greybox & Trait Adapter
- **Task 3.1 — First-Person Controller, Grabber & Greybox Vault**
  - Implement `FirstPersonController` (`WASD`, Mouse, `Space`) and `PhysicalGrabber` (`E` grab/drop, `LMB` throw) inside a ProBuilder greybox of *Chapter I: The Chasm Vault*.
- **Task 3.2 — `GrimoireEntity`, `TraitApplier`, `OverlapGuard` & `ShatterOnImpact`**
  - Bridge `GrimoireCore` events to 3D `Rigidbody` mass, `Transform` scale, and materials; implement `Physics.CheckBox` anti-clipping guard before `GIANT` and `> 6.0 m/s` `GLASS` shattering + PlayMode tests.

### Phase 4: Look-to-Read, Arcane Quill & Ink Focus UI
- **Task 4.1 — Look-to-Read & World-Space Prose UI**
  - Implement `LookToReadRaycaster` and `WorldSpaceProseUI` (TextMeshPro using *Cinzel* / *EB Garamond* with slot color-coding).
- **Task 4.2 — Arcane Quill, Ink Focus Meter & Undo/Reset Bindings**
  - Implement `ArcaneQuill` word carry/swap, `InkFocusController` (`Tab`/`RMB` `30%` slow-mo for `2.5–3.0s`, snapping to `100%` at `0%`), and `Z`/`R` input bindings.

---

## Week 3: Live Two-Way Chemistry, Drawbridge & Golem AI

### Phase 5: Live Two-Way Chemistry & Drawbridge Physics
- **Task 5.1 — 3D Chemistry Emitters & Two-Way Word Generation**
  - Implement `ChemistryEmitter` and `ChemistryReceiver` trigger timers so igniting `WOODEN` spawns a stealable `BURNING` word, `BURNING` melts `ICE` over `2.0s`, and `FROZEN` extinguishes `BURNING` + PlayMode tests.
- **Task 5.2 — Counterweight Drawbridge & 7 Vault Entities**
  - Build `DrawbridgeController` using `ConfigurableJoint` counterweight physics and place/configure all 7 Level 1 entities (*Brazier, Crate, Floating Orb, Carved Figurine, Counterweight, Vault Golem, Vault Barrier*).

### Phase 6: Vault Golem AI & Emergent Playtesting
- **Task 6.1 — Vault Golem 3-State FSM**
  - Implement `VaultGolemAI` (`Patrol → Windup → Charge`) on `NavMeshAgent` with emergent reactions to trait edits (e.g., shattering when `GLASS` + wall charge, shrinking when `TINY`, floating when `WEIGHTLESS`).
- **Task 6.2 — Systemic Playtest & Edge-Case Hardening**
  - Playtest all 3 emergent puzzle paths, verify zero soft-locks with `Z`/`R`, and fix physics/chemistry edge cases.

---

## Week 4: KayKit Art Pass, Polish & WebGL itch.io Launch

### Phase 7: Art, Shaders & Audio
- **Task 7.1 — KayKit Dungeon Pack 1.1 Art Pass & URP Lighting**
  - Swap greybox meshes for **KayKit Dungeon Pack 1.1 (CC0)** models and tune URP dungeon lighting/fog.
- **Task 7.2 — Shader Graph FX & Core Audio**
  - Build URP Shader Graph effects (`BURNING`, `FROZEN`, `GLASS`, reticle highlight) and integrate sound effects.

### Phase 8: WebGL Optimization & Launch
- **Task 8.1 — WebGL2 Build & Cross-Browser Profiling**
  - Optimize for 60 FPS in WebGL2, verify fonts/audio/input on Chrome, Firefox, and Safari.
- **Task 8.2 — itch.io Release & README Update**
  - Publish playable build to itch.io, record gameplay demo GIF, and update `README.md`.

---
> ### ✂️ SHIPPABLE V1 CUT LINE
> **Stop here for the 1-month Shippable V1 deliverable.** Everything up through Task 8.2 forms a complete, polished, browser-playable vertical slice (*Chapter I: The Chasm Vault*).
---

## Phase 9: V2 Post-Launch Expansion (Post-V1)
- **AI Mind Slot:** Add a 4th grammatical slot (`SLEEPING`, `ANGRY`, `FRIENDLY`, `COWARDLY`) to dynamically rewrite NPC/Golem behavior trees.
- **"The Margin" Bookmark Inventory:** Allow players to save and carry 1–2 stolen words across chapter transitions.
- **Multi-Chapter Campaign & Level Editor:** Expand into 4–6 interconnected story chapters plus a custom JSON level/rule editor.
