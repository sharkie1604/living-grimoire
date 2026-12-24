# BEST_PRACTICES.md — Engineering, Unity & Git Standards

## 1. Pure C# Isolation (`.asmdef` Boundaries)
- **`Assets/_Project/Core/GrimoireCore.asmdef`:**
  - `noEngineReferences: true` (zero `UnityEngine` or `UnityEditor` imports allowed).
  - Contains only pure C# (`AST/`, `Traits/`, `Chemistry/`, `Commands/`).
  - Communicates outward exclusively via C# events/interfaces and data models.
- **`Assets/_Project/Runtime/Grimoire3D.asmdef`:**
  - References `GrimoireCore` and required Unity packages (`Unity.TextMeshPro`, `Unity.AI.Navigation`, `Unity.InputSystem`).
  - Never duplicates rule evaluation or grammar logic—delegates all state transitions to `GrimoireCore`.

---

## 2. C# Coding Conventions & Performance
- **Naming:**
  - `PascalCase` for classes, structs, enums, public methods, and properties.
  - `_camelCase` for private fields; `camelCase` for parameters and local variables.
  - Interfaces prefixed with `I` (e.g., `ICommand`, `ITraitBehaviour`).
- **Zero Allocations in `Update()`:**
  - Cache component references (`GetComponent<Rigidbody>()`) in `Awake()`.
  - Avoid `LINQ`, string concatenation, or `new List<T>()` allocations inside per-frame `Update()` / `FixedUpdate()` loops.
  - Use `Physics.OverlapSphereNonAlloc` / `Physics.CheckBox` instead of allocating collider arrays every frame.
- **Data-Driven Configuration:**
  - Store chemistry reaction thresholds, timers, and impact velocities in `Assets/_Project/Data/chemistry_rules.json` (or `ScriptableObject` presets for 3D visual/audio mappings), never hardcoded in gameplay scripts.

---

## 3. Testing Discipline
- **EditMode NUnit Tests (`Assets/Tests/EditMode/`):**
  - Target **100% coverage** of `GrimoireCore` (AST article agreement `"a"`/`"an"`, slot ordering, `Material`/`ScaleWeight` 1-for-1 swap conservation, `Element` transfer/generation, `chemistry_rules.json` evaluation, `MaxPropagationDepth = 4`, and `CommandHistory` Undo/Reset).
  - Must execute cleanly without launching a Unity scene.
- **PlayMode Integration Tests (`Assets/Tests/PlayMode/`):**
  - Verify `OverlapGuard` prevents `GIANT` wall clipping.
  - Verify `ShatterOnImpact` triggers at `> 6.0 m/s` for `GLASS` and not for `IRON`.
  - Verify `BURNING + WOODEN` ignites after `1.0s` and updates the floating `WorldSpaceProseUI`.
- **Honesty Rule:** Never report tests as passing unless executed after the final edit with all assertions green.

---

## 4. Unity Editor & AI Workflow Separation
- **IDE / AI Agent Owns:** C# scripts (`.cs`), `.asmdef` files, JSON rule tables, NUnit tests, shaders, and documentation.
- **Unity Editor Owns:** Scene files (`.unity`), prefabs (`.prefab`), `NavMesh` baking, `ConfigurableJoint` Inspector tuning, material assignments, and lighting.
- **Strict Rule:** Never hand-edit `.unity` or `.prefab` YAML files. When a script adds new `[SerializeField]` fields, document the exact Inspector wiring steps for the user.

---

## 5. Git Workflow & WebGL Parity
- **Branching:** Single primary branch (`main`) for the 1-month solo/AI-assisted sprint, with clean, atomic commits after each verified micro-task.
- **Conventional Commits:**
  - `feat:` New gameplay or core system capability
  - `fix:` Bug or physics/chemistry edge-case fix
  - `docs:` Documentation updates (`docs/`, `README.md`, `AGENTS.md`)
  - `test:` EditMode or PlayMode NUnit tests
  - `chore:` Repo hygiene, `.gitignore`, asset imports
- **Git LFS Hygiene:** All binary art/audio/font assets must match `.gitattributes` LFS patterns before committing.
- **Early WebGL Parity:** Test WebGL2 builds on macOS browsers early (starting in Week 2/3) to catch shader, font, or `Time.timeScale` audio/input quirks before Week 4 launch.
