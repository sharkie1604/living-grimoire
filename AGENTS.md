# AGENTS.md — AI Coding Agent Rules & Workflow

This file governs every AI coding agent operating in **The Living Grimoire** repository. Follow these rules strictly on every task.

---

## 1. Mandatory Pre-Task Onboarding
Before writing, editing, or proposing any code or configuration, read:
1. `AI_CONTEXT.md` — Project snapshot, core loop, and current milestone.
2. `docs/ARCHITECTURE.md` — Two-layer `GrimoireCore` vs. `Grimoire3D` boundaries and design patterns.
3. `docs/BEST_PRACTICES.md` — C#, Unity, testing, and Git conventions.
4. `docs/PROGRESS.md` — Current phase, completed tasks, and next active micro-task.

---

## 2. Execution Discipline: One Micro-Task at a Time
- Execute **strictly one micro-task at a time** in the exact sequence defined in `docs/ROADMAP.md`.
- Do not jump ahead to future tasks, bundle multiple roadmap tasks into one pass, or introduce unrequested features outside the Shippable V1 cut line.
- If a task requires manual Unity Editor actions (scene wiring, prefab creation, Inspector references, NavMesh baking), implement only the C#/data/test portion and provide a clear, step-by-step Unity Editor checklist for the user.

---

## 3. The 7 Non-Negotiable Engineering Guardrails

1. **Zero `UnityEngine` Imports in `Assets/_Project/Core/` (`GrimoireCore.asmdef`)**
   - Everything in `Assets/_Project/Core/` must be pure C# (`System`, `System.Collections.Generic`, `System.Linq`, etc.) with zero `using UnityEngine;` or `using UnityEditor;` directives and zero assembly references to Unity Engine modules.
   - All `GrimoireCore` logic must be 100% unit-testable in Unity EditMode NUnit tests without instantiating `MonoBehaviour` or `GameObject`.

2. **Anti-Clipping Overlap Guard Before Applying `GIANT`**
   - Before an entity transitions to `GIANT` scale, the 3D adapter (`Grimoire3D`) must perform a `Physics.CheckBox` (or equivalent bounds overlap check) at the target expanded bounds.
   - If the expanded bounds would clip into static geometry or trap the entity/player, reject or nudge/defer the scale change and surface clear feedback rather than letting physics explode or soft-lock.

3. **Bounded Chemistry Propagation (`MaxPropagationDepth = 4` + Per-Entity Cooldowns)**
   - Every chemistry chain reaction (e.g., `BURNING` igniting adjacent `WOODEN` objects) must track propagation depth and halt at `MaxPropagationDepth = 4`.
   - Maintain per-entity reaction cooldowns so two adjacent entities cannot infinitely re-trigger each other in a single frame or feedback loop.

4. **Atomic Undo (`Z`) and Page Reset (`R`) via `CommandHistory`**
   - Every player word-edit action (`SwapWordCommand`, `TransferElementCommand`) must be executed through `CommandHistory` as an atomic, reversible command.
   - Pressing `Z` must cleanly revert the last word edit and restore both prose and 3D traits; pressing `R` must reset the room's page state so rooms can never soft-lock.

5. **Grammar-Valid Prose Rendering**
   - World-space entity prose must always render grammatically valid English:
     - Automatic indefinite article agreement (`"a"` vs. `"an"`, e.g., `"an iron crate"`, `"a wooden crate"`, `"an ice barrier"`).
     - Strict ordered adjective slots: **`Scale/Weight` → `Element` → `Material` → `Noun`** (e.g., `"a giant burning wooden crate"`).

6. **Zero Hardcoded Puzzle Solutions**
   - Never write scripts that check specific puzzle win conditions (e.g., `if (crate.IsGiant && bridge.IsDown)` or `if (golem.HitByIronOrb)`).
   - Every puzzle outcome must emerge naturally from trait physics, mass/scale ratios, `ConfigurableJoint` constraints, and data-driven chemistry rules.

7. **Never Hand-Edit Unity `.unity` or `.prefab` YAML Files**
   - Unity scene and prefab files rely on internal GUIDs, fileIDs, and serialized component layouts managed by the Unity Editor.
   - Never create, edit, or patch `.unity` or `.prefab` YAML files directly. Leave all scene and prefab wiring to documented manual Unity Editor steps.

---

## 4. Mandatory Post-Task Reporting & Study Updates
After completing every future code task:
1. **Update `docs/PROGRESS.md`:** Check off the completed micro-task and append a timestamped entry to the `Execution Log`.
2. **Update `NOTES.md` (local, git-ignored):** Record workflows, key C# snippets, Unity Editor steps, and architectural tradeoffs learned during the task.
3. **Update `INTERVIEW.md` (local, git-ignored):** Add likely technical interview questions and concise talking points covering the systems built in that task.
4. **Strict Honesty:** Never fabricate test results, compiler output, or Unity 6 APIs. Only report tests and checks as passing if you ran them after your final edit and observed them pass.
