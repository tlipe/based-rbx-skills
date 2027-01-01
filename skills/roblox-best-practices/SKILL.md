---
name: roblox-best-practices
description: "Enforce Roblox Studio engineering standards, architecture, and AI-specific failure prevention. Use when writing, reviewing, extending, debugging, or architecting ANY Roblox Studio code. Prevents auto-creating missing instances, duplicating systems, breaking client/server boundaries, unverified waits, and untested code."
---

# Roblox Studio Best Practices

## Verification
Do not stop until you have verified your own work. Playtest + console check before reporting DONE. Never ship untested code.

## Code rules (strict)
- Naming/structure items are conventions: flag them in review, do not auto-fix working code over style.
- Technical rules (instance errors, client/server split, server validation, pcall on DataStore) are hard.
- Code is English-only: identifiers, strings, logs, error messages. Zero Portuguese in code.
- No comments unless explicitly requested.
- camelCase for local variables, member values, functions, params, table keys. PascalCase for types/classes and Roblox API references. LOUD_SNAKE_CASE for `const` bindings that hold config or service references. Enum members exempt.
- Services always `const`, never `local`. Example: `const HTTP_SERVICE = game:GetService("HttpService")`.
- Module-level singletons and references that never reassign: `const`.
- Loop counters, accumulators, mutable state: `local`.

## Immutability
- `const` freezes the binding only: reassignment errors, table contents stay mutable.
- Immutability of table content: `table.freeze()` (see Code rules).
- Referenced objects (Instances, values inside tables) are always mutable; `const` never reaches into them.

## Pre-work
1. Use `search_game_tree`, `script_grep`, `script_search` — never assume structure.
2. Check `ReplicatedStorage`, `ServerScriptService`, `ServerStorage` for existing modules. Extend before creating.
3. No networking/data library found: decide autonomously — adopt one or fall back to native `RemoteEvent`/`DataStoreService`. Never block on the user.
4. `WaitForChild()`: allowed for objects that may arrive after the script runs. No arbitrarily short timeouts on critical dependencies; never use a timed result without a nil check; no repeated waits inside loops; gate critical systems with explicit init that unlocks only when required components exist.
5. Indexes under `shared/index/` are pure data only — wrap queries in `*Helper` under `shared/utils/`.

## Instance rules
Do not auto-create missing instances unless creating them is the task.
- Required dependency: `if not dep then error("[System] Missing: dep") end` — `error()` aborts; nothing after it runs.
- Optional dependency: `if not dep then warn("[System] Missing optional: dep") return end`.

## UI: no runtime-rendered main interfaces
HARD RULE. Never write scripts that build main interfaces at runtime (`Instance.new` UI trees in code) when the interface is AI-designed or AI-worked-on. Interfaces are authored in Studio so the developer can inspect and customize them.
- Main interfaces: live in `StarterGui` and stay visible.
- System-owned UIs (spawned by generation/loading systems or similar): may stay `Hidden`, even when they depend on a generation/loading system.
- Ownership decides: designer-built screen → `StarterGui` + visible; system-spawned screen → allowed to be hidden.

## Preconditions: `declare()` over `assert()`
```lua
const function declare(conexp: true | string): ()
	if conexp ~= true then error(conexp) end
end
```
- Usage is optional. Community benchmarks confirm `declare()` is lighter and faster than native `assert()` — prefer it on hot paths. Declare it at module top or in a shared utils module.
- Native `assert()` still works and is necessary in some cases; either is acceptable.

## Luau syntax enforcement
Follow api-safety skill for full list. Key rules:
- `const` for immutable bindings (services, configs, module refs). `local` for mutable state.
- Generalized iteration (`for k, v in tbl do`) over `pairs`/`ipairs`.
- String interpolation (`` `{var}` ``) over concatenation.
- Compound assignment (`+=`, `..=`, etc.) over verbose reassignment.
- If-then-else expressions over `a and b or c` ternary idiom.
- `continue` for loop skip, not nested if blocks.
- Floor division (`//`) over `math.floor(a / b)`.

## Code rules
- Cache `GetService` and stable refs at module load with `const`, never inside loops/events. `FindFirstChild` can be nil at load: never `const` a possibly-nil result — use the Pre-work 4 wait rules for late dependencies.
- `while true do` + `task.wait()` is fine. Per-frame hooks only for true per-frame work, and pick the event by simulation phase: writes that affect physics → `RunService.PreSimulation`; reads depending on physics results → `RunService.PostSimulation`; `PreRender`/`PostRender` bracket the render pass; `PreAnimation` runs before animation evaluation; `Heartbeat`/`RenderStepped` only for generic per-frame logic; `RunService:BindToRenderStep()` when stepping inside a specific render phase.
- `table.freeze()` on static tables only when mutation risk is real. One freeze at outermost level. Never freeze inside data module returns; use direct `return { ... }`.
- No global state (`_G`, `shared`). Disconnect events when done.
- No useless whitespace. Blank lines inside tables only to separate logical groups.
- `require()` at module top-level only, assigned to `const`. Never inside functions/callbacks.
- No `.Parent` chains beyond one level. Use `GetService()` refs or cached intermediates.
- Module pattern: `return function(...): ModuleType local self = {} ... return self end`. Never annotate varargs with type.
- Every line must justify its existence. No ritual code. No defensive wrappers without concrete threat.

## Networking
- Hot-path networking: optimized libraries beat raw `RemoteEvent`/`RemoteFunction` (Warp, Zap, BridgeNet2, Red). Native remotes are allowed — never blocked; no library present: pick one autonomously.
- Server always validates; client only reflects confirmed state.
- Never trust client-supplied data. Validate type, range, ownership server-side before acting.
- Event scoping (hard rule): one player's event is never everyone's event. A player-originated remote must not apply to global or all-player state — an effect that touched every client from a single player's event is a breach, not a feature. Server validates the claim, then broadcasts explicitly; never fan a player event out to all clients.

## Data persistence
- Prefer `ProfileStore` for player data: safer and more optimized, proven in major Roblox titles (https://devforum.roblox.com/t/profilestore-save-your-player-data-easy-datastore-module/3190543). Native `DataStoreService` is allowed — never blocked; `DataKeep`/`KoltStore` also fine; no library present: pick one autonomously.
- Never write player data from client.
- Wrap all DataStore calls in pcall. Log failures. Retry with backoff on throttle.

## Client / Server
| Client | Server |
|--------|--------|
| Visual, animation, sound, UI | Hitbox, cooldown, data, state, source of truth |

Not absolute: animations/sounds can be replicated or local; client may predict movement/actions; server reconciles and validates all claims.

## Testing (when MCP available)
`start_stop_play` → `get_console_output` → fix all errors → stop.

## Utils / Helpers
- Split on job boundaries (cohesion, coupling, testability, one responsibility), never line count — ~200 lines is guidance, not a cap; size is a context cost (a 1000-line monolith forces full-file re-reads that drain AI quota).
- Utils = pure stateless functions; Helpers = contextual logic; helpers depend on utils, never opposite.
- Create `Utils`/`Helpers` folders opportunistically at strategic points (`ReplicatedStorage`, `ServerStorage`, `ServerScriptService`) — recommended, not a fixed location.
- Over-fragmenting is its own failure: more fragments add navigation and comprehension cost. Stop splitting when the system coheres.
