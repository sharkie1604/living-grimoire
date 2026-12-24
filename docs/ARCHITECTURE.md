# ARCHITECTURE.md — System Design & Two-Layer Decoupling

## 1. Two-Layer Architecture Overview

**The Living Grimoire** separates pure linguistic/systemic logic (`GrimoireCore`) from 3D Unity physics and rendering (`Grimoire3D`) using two isolated Assembly Definitions (`.asmdef`).

```text
================================================================================
                        Grimoire3D (Unity 6 URP Adapter)
================================================================================
  [Player]                [Entities]                 [Chemistry & Level]
  - FirstPersonController - GrimoireEntity           - ChemistryEmitter
  - LookToReadRaycaster   - TraitApplier             - ChemistryReceiver
  - ArcaneQuill           - OverlapGuard (CheckBox)  - DrawbridgePhysics
  - PhysicalGrabber       - ShatterOnImpact          - VaultGolemAI (FSM)
  - InkFocusController                               - WorldSpaceProseUI (TMP)
================================================================================
         |  Commands (SwapWord, TransferElement, Undo, Reset)
         |  Physical Triggers (Ignite, Melt, Shatter)
         v
         ^  Events (EntityTraitsChanged, SentenceUpdated, ReactionTriggered)
================================================================================
                        GrimoireCore (Pure C# — No UnityEngine)
================================================================================
  [AST]                   [Traits]                   [Chemistry & Commands]
  - WordToken             - TraitType / WordSlot     - ChemistryRuleTable (JSON)
  - LiveSentence          - ITraitBehaviour          - ChemistryEvaluator
  - GrammarRenderer       - TraitConservationRules   - CommandHistory (Z / R)
    ("a"/"an" + order)                               - SwapWordCommand
                                                     - TransferElementCommand
================================================================================
```

### Two-Way Reality Binding Data Flow
1. **Prose → 3D (Player Edits Reality):**
   - Player aims at Entity A and steals a word onto `ArcaneQuill`, then aims at Entity B and commits the edit.
   - `ArcaneQuill` dispatches `SwapWordCommand` or `TransferElementCommand` through `CommandHistory`.
   - `GrimoireCore` validates slot rules, updates both `LiveSentence` ASTs, and fires `EntityTraitsChanged` + `SentenceUpdated`.
   - `GrimoireEntity` in `Grimoire3D` applies the new scale (after `OverlapGuard`), mass, material, and shader visuals.
2. **3D → Prose (Physics Rewrites Words):**
   - A `BURNING` entity stays within range of a `WOODEN` entity for `1.0s`.
   - `ChemistryReceiver` notifies `ChemistryEvaluator` in `GrimoireCore`.
   - `GrimoireCore` applies the reaction (adding `BURNING` to the `WOODEN` entity, up to `MaxPropagationDepth = 4`), fires `SentenceUpdated`, and the floating prose immediately becomes *"a burning wooden crate"*—creating a brand-new stealable `burning` word.

---

## 2. Module Responsibilities

### 2.1 `GrimoireCore` (`Assets/_Project/Core/` — Pure C#)
- **`AST/`:**
  - `WordToken`: Represents a single stealable/swappable word (`Text`, `TraitType`, `WordSlot`, `IsLocked`).
  - `LiveSentence`: Holds the entity's noun and active trait slots (`ScaleWeight`, `Element`, `Material`).
  - `GrammarRenderer`: Formats `LiveSentence` into grammatically valid English with automatic `"a"`/`"an"` article agreement and strict slot ordering (`ScaleWeight → Element → Material → Noun`).
- **`Traits/`:**
  - `WordSlot` enum (`ScaleWeight`, `Element`, `Material`), `TraitType` enum (10 V1 traits).
  - `ITraitBehaviour` / trait metadata defining mass multipliers, scale multipliers, and swap/transfer rules.
  - `TraitConservationValidator`: Enforces 1-for-1 swaps for `Material` and `ScaleWeight`, and transfer/generation for `Element`.
- **`Chemistry/`:**
  - `ChemistryRule`: Data model deserialized from `chemistry_rules.json`.
  - `ChemistryEvaluator`: Evaluates `(SourceTrait, TargetTrait, ExposureTime, ImpactSpeed)` against loaded rules with `MaxPropagationDepth = 4` and per-entity cooldown tracking.
- **`Commands/`:**
  - `ICommand` interface (`Execute()`, `Undo()`).
  - `SwapWordCommand`, `TransferElementCommand`.
  - `CommandHistory`: Stack for atomic Undo (`Z`) and snapshot/restore for Page Reset (`R`).

### 2.2 `Grimoire3D` (`Assets/_Project/Runtime/` — Unity 6 URP)
- **`Player/`:**
  - `FirstPersonController`: `CharacterController` movement, jump, mouse look.
  - `LookToReadRaycaster`: Raycasts from camera center to highlight `GrimoireEntity` and target word slots.
  - `ArcaneQuill`: Holds the currently stolen `WordToken`, previews valid swaps, and dispatches commands.
  - `PhysicalGrabber`: `E` to grab/drop lightweight objects; `LMB` to throw with velocity.
  - `InkFocusController`: `Tab`/`RMB` slow-motion (`Time.timeScale = 0.3f`, `2.5–3.0s` drain, snaps to `1.0f` at `0%`).
- **`Entities/`:**
  - `GrimoireEntity`: MonoBehaviour bridge binding a `GameObject` to a `LiveSentence` ID.
  - `TraitApplier`: Translates `TraitType` changes into `Rigidbody.mass`, `Transform.localScale`, URP `Material` swaps, and VFX.
  - `OverlapGuard`: Runs `Physics.CheckBox` before applying `GIANT` scale to prevent wall clipping.
  - `ShatterOnImpact`: Monitors `OnCollisionEnter` relative velocity (`> 6.0 m/s` when `GLASS`).
- **`Chemistry/`:**
  - `ChemistryEmitter` & `ChemistryReceiver`: Trigger volumes and exposure timers that feed `ChemistryEvaluator` and respect `MaxPropagationDepth = 4`.
- **`Level/`:**
  - `DrawbridgeController`: `ConfigurableJoint` counterweight balance driven purely by physical mass.
  - `VaultGolemAI`: 3-state Finite State Machine (`Patrol → Windup → Charge`) on `NavMeshAgent` (reacting emergently to `TINY`, `WEIGHTLESS`, `GLASS`, `FROZEN`, `BURNING`).
  - `LevelResetManager`: Captures initial room state for `R` Page Reset.
- **`UI/`:**
  - `WorldSpaceProseUI`: TextMeshPro floating sentence renderer with slot color-coding and smooth billboard/fade behavior.
  - `HUDController`: Reticle, Quill held-word badge, Ink Focus meter bar, and Undo/Reset prompts.

---

## 3. Core Design Patterns

| Pattern | Where Used | Purpose |
| :--- | :--- | :--- |
| **Abstract Syntax Tree (AST)** | `LiveSentence` & `WordToken` | Models each entity's prose as structured grammatical nodes rather than brittle raw strings. |
| **Strategy / Entity-Component** | `ITraitBehaviour` & `TraitApplier` | Decouples trait definitions from entity classes so any trait can apply to any entity. |
| **Observer (Events)** | `EntityTraitsChanged` / `SentenceUpdated` | Powers bidirectional sync between `GrimoireCore` and `Grimoire3D` without tight coupling. |
| **Command Pattern** | `CommandHistory`, `SwapWordCommand` | Guarantees atomic Undo (`Z`) and Page Reset (`R`) with zero soft-locks. |
| **Data-Driven Rule Table** | `chemistry_rules.json` + `ChemistryEvaluator` | Keeps all elemental/impact reactions externalized and testable without code changes. |
| **Finite State Machine (FSM)** | `VaultGolemAI` (`Patrol → Windup → Charge`) | Predictable, readable 3-state AI whose physical vulnerability emerges from its current traits. |

---

## 4. Repository Folder Tree

```text
living-grimoire/
├── AGENTS.md                  # AI coding agent rules & 7 guardrails
├── AI_CONTEXT.md              # 1-page fast onboarding snapshot
├── README.md                  # Public overview, controls, setup, & V1 links
├── docs/                      # Architecture, requirements, stack, ADRs, roadmap
├── .github/workflows/         # CI workflows (future automated test/build)
└── Assets/
    ├── _Project/
    │   ├── Core/              # GrimoireCore.asmdef (Pure C#, zero UnityEngine)
    │   │   ├── AST/
    │   │   ├── Traits/
    │   │   ├── Chemistry/
    │   │   └── Commands/
    │   ├── Runtime/           # Grimoire3D.asmdef (Unity 6 URP adapters)
    │   │   ├── Player/
    │   │   ├── Entities/
    │   │   ├── Chemistry/
    │   │   ├── Level/
    │   │   └── UI/
    │   ├── Data/              # chemistry_rules.json & level/entity definitions
    │   ├── Prefabs/           # Unity prefabs (Editor-authored only)
    │   ├── Art/
    │   │   ├── KayKit/        # KayKit Dungeon Pack 1.1 CC0 models
    │   │   └── Shaders/       # URP Shader Graph (glow, fire, ice, glass)
    │   ├── Audio/             # SFX & ambience
    │   └── Scenes/            # Chapter1_ChasmVault.unity (Editor-authored only)
    └── Tests/
        ├── EditMode/          # Pure C# NUnit tests for GrimoireCore
        └── PlayMode/          # Unity physics & chemistry integration tests
```
