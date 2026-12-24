# REQUIREMENTS.md — Functional & Non-Functional Requirements

## 1. Problem Statement & Product Differentiation
Most fantasy puzzle games rely on rigid, pre-scripted solutions (e.g., pulling lever A to open door B). Meanwhile, existing word-manipulation games either remain 2D/linear (*The Plucky Squire*, *Lost Words: Beyond the Page*) or operate on discrete 2D grid tiles (*Baba Is You*).

**The Living Grimoire** brings systemic word-rewriting into a **continuous 3D first-person physics sandbox**:
- **Systemic, Not Scripted:** Puzzles are solved through emergent interactions between mass, scale, material properties, momentum, and elemental chemistry—never hardcoded win-condition checks.
- **Two-Way Reality Binding:** Words alter 3D physics, and 3D physics/chemistry rewrite words in real time, allowing players to *manufacture* new adjectives (such as `BURNING` from igniting wood) directly from the environment.

### Target Audience
Players who enjoy systemic immersive sims and inventive puzzle games (*Portal*, *Outer Wilds*, *Baba Is You*, *The Talos Principle*, *Superliminal*).

---

## 2. Core Gameplay Mechanics

### 2.1 Look-to-Read (World-Space Prose)
- Aiming the first-person reticle at any `GrimoireEntity` within interaction range displays its live world-space prose sentence floating cleanly near the object (e.g., *"a giant heavy iron counterweight"*).
- Sentences update instantaneously when traits change via player edits or chemistry reactions.

### 2.2 Arcane Quill (Physical Word Carrying & Swapping)
- The player wields an **Arcane Quill** that can lift one adjective word at a time from a targeted entity's sentence.
- **Spatial Stability Rule:** Entities **always stay in place** and never merge, teleport, or swap positions when words are edited—**only their traits swap**.
- Aiming at a second entity while holding a word highlights the compatible grammatical slot and previews the swap or transfer.

### 2.3 Ink Focus Meter (Tactical Slow-Motion)
- Holding `Tab` or `RMB` activates **Ink Focus**, slowing `Time.timeScale` to `30%` (`0.3f`) for `2.5–3.0` seconds of active drain.
- Purpose: Lets players read and edit fast-moving objects (thrown orbs, charging golem, falling crates) mid-flight.
- When the meter reaches `0%`, slow-motion **snaps immediately back to `100%` (`1.0f`)** until the meter recharges.

### 2.4 Hands-On Physics (`E` Grab / `LMB` Throw)
- Players can physically pick up (`E`) and drop (`E`) objects whose current effective mass is within carry limits (e.g., `TINY`, `WEIGHTLESS`, or standard-size `WOODEN`/`GLASS` items).
- Holding a physical object and pressing `LMB` throws it forward with impulse velocity, enabling momentum-based puzzles (e.g., throwing a `GLASS` object above `6 m/s` to shatter it, or tossing a `BURNING` crate across a gap).

---

## 3. Grammatical Word Slots & Conservation Rules (10 Starter Traits)

Every entity sentence follows a strict grammatical structure:
`[Article: "a" / "an"] + [ScaleWeight?] + [Element?] + [Material] + [Noun]`

| Slot | Allowed Traits | Conservation / Transfer Rule |
| :--- | :--- | :--- |
| **`Material`** | `WOODEN`, `IRON`, `GLASS`, `ICE` | **Strict 1-for-1 Swap:** Every entity must always have exactly one `Material`. Placing a `Material` word onto an entity swaps it with that entity's existing `Material` (leaving the old word on the quill). |
| **`ScaleWeight`** | `TINY`, `GIANT`, `HEAVY`, `WEIGHTLESS` | **Strict 1-for-1 Swap (when both have a slot) or Slot-Preserving Swap:** `ScaleWeight` words are conserved across the room. Applying `GIANT` is gated by an anti-clipping overlap check. |
| **`Element`** | `BURNING`, `FROZEN` | **Transferable & Manufacturable:** Can be lifted off an entity (leaving its Element slot empty) and applied to another. **Two-Way Binding:** Igniting a `WOODEN` entity via fire/chemistry *generates* a new stealable `BURNING` word on that entity. |

---

## 4. Level 1 Specification: "Chapter I: The Chasm Vault"

### 4.1 The 7 Level 1 Entities
| # | Entity | Starting Prose | Starting Traits | Role in Vault |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Brazier** | *"a burning iron brazier"* | `IRON`, `BURNING` | Initial source of `BURNING` fire. |
| 2 | **Crate** | *"a wooden crate"` | `WOODEN` | Burnable fuel, throwable object, or `GIANT` bridge/step. |
| 3 | **Floating Orb** | *"a weightless glass orb"` | `GLASS`, `WEIGHTLESS` | Source of `WEIGHTLESS` and fragile `GLASS` material. |
| 4 | **Carved Figurine** | *"a tiny iron figurine"` | `IRON`, `TINY` | Source of `TINY` and `IRON` traits; easily carried. |
| 5 | **Counterweight** | *"a giant heavy iron counterweight"` | `IRON`, `GIANT`, `HEAVY` | Anchors the chasm drawbridge down; source of `GIANT` / `HEAVY`. |
| 6 | **Vault Golem** | *"a giant iron golem"` | `IRON`, `GIANT` | Patrols the vault; charges player (`Patrol → Windup → Charge`). |
| 7 | **Vault Barrier** | *"a giant ice barrier"` | `ICE`, `GIANT` | Blocks the vault exit; must be melted, shattered, or bypassed. |

### 4.2 The 3 Emergent Solution Paths (Non-Scripted)
1. **Crossing the Chasm (Drawbridge):**
   - Making the **Counterweight** `WEIGHTLESS` or `TINY` (e.g., swapping with the Floating Orb or Figurine) reduces its downward force on the `ConfigurableJoint`, allowing the drawbridge to swing/rise into place—or players can make the **Crate** `GIANT` to span the gap.
2. **Neutralizing the Vault Golem:**
   - Swap `GLASS` onto the Golem and lure its `Charge` into a wall (impact > `6 m/s` shatters it), make it `TINY`/`WEIGHTLESS` so it poses no threat, or ignite it / freeze it to disrupt its charge.
3. **Opening the Vault Barrier:**
   - Apply `BURNING` (from the Brazier or a burning wooden crate) to melt the `ICE` barrier over `2.0s`, or swap `GLASS` onto the barrier and hurl a `HEAVY`/`IRON` object at > `6 m/s` to shatter it.

---

## 5. Chemistry Matrix (V1)

| Reactant / Trigger | Condition / Target | Result & Timing | Two-Way Prose Effect |
| :--- | :--- | :--- | :--- |
| **`BURNING` + `WOODEN`** | Proximity / contact | Ignites target after **`1.0s`** exposure | Target gains **`BURNING`** trait & spawns stealable `burning` word. |
| **`BURNING` + `ICE`** | Proximity / contact | Melts target over **`2.0s`** | Target shrinks/dissolves; emits steam/water FX. |
| **`FROZEN` + `BURNING`** | Direct contact / swap | Steam burst & extinguishes fire | Removes `BURNING` (and neutralizes `FROZEN` on collision). |
| **`GLASS` + High-Velocity Impact** | Impact speed **`> 6.0 m/s`** | Target **shatters** into debris | Entity destroyed / removed from play. |
| **Counterweight Mass vs. Drawbridge** | `HEAVY`/`GIANT` vs. `TINY`/`WEIGHTLESS` | `ConfigurableJoint` / hinge torque balance | Real-time physical drawbridge raise/lower. |

---

## 6. Non-Functional Requirements
- **Performance:** Stable **60 FPS** target in WebGL2 on modern desktop browsers (Chrome, Firefox, Safari) and native macOS Apple Silicon.
- **Zero Soft-Locks:** Every room state is recoverable at any time via **Atomic Undo (`Z`)** and **Page Reset (`R`)**, plus anti-clipping overlap guards on `GIANT` expansion.
- **Deterministic Core:** 100% of `GrimoireCore` logic must run deterministically without `UnityEngine` dependencies and pass EditMode NUnit tests.
- **Accessibility & Clarity:** High-contrast serif typography (*Cinzel* / *EB Garamond*), clear slot color-coding (`Material`, `ScaleWeight`, `Element`), and diegetic visual/audio feedback for chemistry timers.
