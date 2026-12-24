# PROGRESS.md — Living Project Status Tracker

> **Current Status:** `Phase 1 — Task 1.1a Complete`  
> **Next Active Task:** `Task 1.1b — Unity 6 LTS (URP) Project Initialization & .asmdef Assembly Definitions`

---

## Shippable V1 Checklist (8 Phases, 18 Micro-Tasks)

### Phase 1: Foundation & Project Setup (Week 1)
- [x] **Task 1.1a:** Repo folder structure, `.gitignore`/`.gitattributes` (LFS), empty `NOTES.md`/`INTERVIEW.md`, and all 10 project documentation files.
- [ ] **Task 1.1b:** Initialize Unity 6 LTS (URP) project settings, create `GrimoireCore.asmdef` (pure C#) and `Grimoire3D.asmdef` + test `.asmdef` files, and verify NUnit Test Runner.

### Phase 2: Pure C# `GrimoireCore` Engine (Week 1)
- [ ] **Task 2.1:** Implement `WordToken`, `LiveSentence` AST, and `GrammarRenderer` (`"a"`/`"an"` + ordered slots) + EditMode tests.
- [ ] **Task 2.2:** Implement `WordSlot`, `TraitType` (10 starter traits), `ITraitBehaviour`, and `TraitConservationValidator` + EditMode tests.
- [ ] **Task 2.3:** Implement `chemistry_rules.json` loader, `ChemistryEvaluator` (`MaxPropagationDepth = 4` + cooldowns) + EditMode tests.
- [ ] **Task 2.4:** Implement `ICommand`, `SwapWordCommand`, `TransferElementCommand`, and `CommandHistory` (Atomic Undo `Z` & Page Reset `R`) + EditMode tests.

### Phase 3: First-Person Controller, Greybox & Trait Adapter (Week 2)
- [ ] **Task 3.1:** Build `FirstPersonController` (`WASD` + Mouse + `Space`) and `PhysicalGrabber` (`E` grab/drop, `LMB` throw) in a ProBuilder greybox of *The Chasm Vault*.
- [ ] **Task 3.2:** Implement `GrimoireEntity`, `TraitApplier` (mass/scale/material), `OverlapGuard` (`Physics.CheckBox` before `GIANT`), and `ShatterOnImpact` (`> 6.0 m/s` for `GLASS`) + PlayMode tests.

### Phase 4: Look-to-Read, Arcane Quill & Ink Focus UI (Week 2)
- [ ] **Task 4.1:** Implement `LookToReadRaycaster` and `WorldSpaceProseUI` (TextMeshPro with *Cinzel*/*EB Garamond* & slot color-coding).
- [ ] **Task 4.2:** Implement `ArcaneQuill` word steal/swap/transfer + `InkFocusController` (`Tab`/`RMB` 30% slow-mo for `2.5–3.0s`, snap to 100% at zero) + `Z` Undo / `R` Reset bindings.

### Phase 5: Live Two-Way Chemistry & Drawbridge Physics (Week 3)
- [ ] **Task 5.1:** Implement `ChemistryEmitter` & `ChemistryReceiver` 3D triggers (`BURNING + WOODEN` 1.0s ignition spawning `BURNING` word, `BURNING + ICE` 2.0s melt, `FROZEN + BURNING` steam extinguish) + PlayMode tests.
- [ ] **Task 5.2:** Build `DrawbridgeController` (`ConfigurableJoint` counterweight balance) and wire all 7 Level 1 entities in *The Chasm Vault*.

### Phase 6: Vault Golem AI & Emergent Playtesting (Week 3)
- [ ] **Task 6.1:** Implement `VaultGolemAI` 3-state FSM (`Patrol → Windup → Charge`) on `NavMeshAgent` with emergent trait reactions (`GLASS` shatter on wall charge, `TINY`/`WEIGHTLESS`, `FROZEN`/`BURNING`).
- [ ] **Task 6.2:** Full systemic playtest of all 3 emergent solution paths, edge-case bugfixes, and `OverlapGuard` / `CommandHistory` verification.

### Phase 7: KayKit Art Pass, Shaders & Audio (Week 4)
- [ ] **Task 7.1:** Replace greybox props with **KayKit Dungeon Pack 1.1 (CC0)** models and URP lighting/post-processing.
- [ ] **Task 7.2:** Add URP Shader Graph effects (`BURNING`, `FROZEN`, `GLASS`, highlight outline) and core SFX (quill steal/place, ignite, melt, shatter, drawbridge, golem).

### Phase 8: WebGL Optimization & itch.io Launch (Week 4) — *Shippable V1 Cut Line*
- [ ] **Task 8.1:** WebGL2 build optimization (60 FPS profiling, texture/audio compression, Safari/Chrome/Firefox input & font verification).
- [ ] **Task 8.2:** Publish **Chapter I: The Chasm Vault** to itch.io, capture gameplay GIF, and update `README.md` with live links.

---

## Execution Log

- **2026-12-25 — Task 1.1a Completed:**
  - Created full repository directory structure across `docs/`, `.github/workflows/`, `Assets/_Project/{Core,Runtime,Data,Prefabs,Art,Audio,Scenes}/`, and `Assets/Tests/{EditMode,PlayMode}/` with `.gitkeep` in all empty leaf folders.
  - Created `.gitignore` (Unity ignores + `NOTES.md`, `INTERVIEW.md`, `.agent/`, `.antigravity/`, `.env`), `.gitattributes` (Git LFS for Unity binaries), and empty `NOTES.md` and `INTERVIEW.md`.
  - Authored all 10 project documentation files (`AGENTS.md`, `AI_CONTEXT.md`, `README.md`, and 7 specs in `docs/`).
  - Verified zero `.cs`, `.asmdef`, `.json`, `.unity`, or `.prefab` files were created.
