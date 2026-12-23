---
name: roblox-api-safety
description: Detect and prevent deprecated or fabricated Roblox API usage in Luau code. Triggers on Roblox/Luau code requests, deprecated methods, API errors, or API validation. Forces modern current components, scans for deprecated and hallucinated APIs, auto-corrects with verified replacements.
---

# Roblox API Safety

Scan all Luau code for deprecated APIs. Flag and replace before execution.

## Verification
Do not stop until you have verified your own work. Re-check generated code against this list before reporting DONE.

## Never fabricate APIs
A service, method or property that is not in this list or the live reference does not exist — never generate it. Common hallucination traps: `AudioService` (real: `SoundService`), `UserIds` service (real: `UserService`), `VirtualInputManager` input methods (internal; use `InputContext`/`InputBinding`/`InputAction`). When in doubt, verify against https://create.roblox.com/docs/reference/engine before generating code.

## Code rules (strict)
- Code is English-only: identifiers, strings, logs, error messages. Zero Portuguese in code.
- No comments unless explicitly requested.
- camelCase only for local variables, member values, functions. PascalCase for Roblox APIs. LOUD_SNAKE_CASE for constants (`const`).

## Luau syntax (current, valid)
These are supported in Roblox Studio 2026. Never flag them as invalid:
- `const NAME = value` — immutable binding. Contextual keyword: valid wherever `local` is valid. Reassignment causes error. Works with type annotations (`const X: number = 1`) and function declarations (`const function foo()`).
- `if cond then expr else expr` — if-then-else expression. Preferred over `a and b or c` ternary idiom.
- `` `text {expr}` `` — string interpolation (backtick literals).
- `//` — floor division operator.
- `+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `^=`, `..=` — compound assignment operators.
- `continue` — loop continue statement (not a keyword; contextual).
- `for k, v in tbl do` — generalized iteration (no `pairs`/`ipairs` needed for tables).
- `type Alias = ...` — type aliases; `export type` to share across modules.
- `@native`, `@yields`, `@checkedCast` — function attributes.
- Hex/binary literals: `0xFF`, `0b1010`. Digit separators: `1_048_576`.
- `\x`, `\u{}`, `\z` string escapes.

`const` makes the binding immutable, not the value. A `const` table still allows mutation of contents. Use `table.freeze()` when content immutability is required.

### When to use const vs local
- Services (`game:GetService("HttpService")`, etc.): always `const`. Never reassigned.
- Instances created once and never replaced: `const`.
- Config values, lookup tables, module references: `const`.
- Loop counters, accumulators, state that changes: `local`.
- Wrong: `local httpService = game:GetService("HttpService")`
- Right: `const HTTP_SERVICE = game:GetService("HttpService")`

## Deprecated → Modern

### Methods
| Deprecated | Modern |
|------------|--------|
| camelCase methods | PascalCase equivalent |
| `getService()` | `GetService()` |
| `Humanoid:LoadAnimation()` | `Animator:LoadAnimation()` |
| `FindPartOnRay()`, `FindPartOnRayWithIgnoreList()` | `workspace:Raycast()` + `RaycastParams` |
| `FindPartsInRegion3()`, `IsRegion3Empty()` | `workspace:GetPartBoundsInBox()` + `OverlapParams` |
| `UserHasBadge()` | `UserHasBadgeAsync()` |
| `makeJoints()` | Constraints |
| `Player:LoadCharacter()` | `Player:LoadCharacterAsync()` |
| `wait()`, `delay()`, `spawn()` | `task.wait()`, `task.delay()`, `task.spawn()` |
| `Instance:isA()` | `Instance:IsA()` |
| `TeleportService:TeleportToPlaceInstance()` / `TeleportToSpawnByName()` / `TeleportToPrivateServer()` / `ReserveServer()` / `ReserveServerAsync()` | `TeleportService:TeleportAsync()` (reserved server: `HttpService:GenerateGUID()` + `TeleportOptions.ReservedServerId`) |
| `MarketplaceService:GetProductInfo()` / `PlayerOwnsAsset()` | `MarketplaceService:GetProductInfoAsync()` / `PlayerOwnsAssetAsync()` |
| `Player:GetRankInGroup()` / `GetRoleInGroup()` / `GetRankInGroupAsync()` / `GetRoleInGroupAsync()` / `IsInGroup()` / `IsFriendsWith()` / `GetFriendsOnline()` | `GroupService:GetRolesInGroupAsync()` / `Player:IsInGroupAsync()` / `IsFriendsWithAsync()` / `GetFriendsOnlineAsync()` |
| `Humanoid:ApplyDescription()` / `PlayEmote()` | `Humanoid:ApplyDescriptionAsync()` / `PlayEmoteAsync()` |
| `Players:CreateHumanoidModelFromDescription()` / `GetHumanoidDescriptionFromOutfitId()` | `Players:CreateHumanoidModelFromDescriptionAsync()` / `GetHumanoidDescriptionFromOutfitIdAsync()` |
| `Players:GetCharacterAppearanceAsync()` | `Players:CreateHumanoidModelFromDescriptionAsync()` / `CreateHumanoidModelFromUserIdAsync()` (info only, no model: `GetCharacterAppearanceInfoAsync()`) |
| `InsertService:GetFreeModels()` / `GetFreeDecals()` | `InsertService:GetFreeModelsAsync()` / `GetFreeDecalsAsync()` |
| `BadgeService:AwardBadge()` | `BadgeService:AwardBadgeAsync()` |
| `AvatarEditorService:SearchCatalog()` / `GetOutfits()` / `GetInventory()` | `AvatarEditorService:SearchCatalogAsync()` / `GetOutfitsAsync()` / `GetInventoryAsync()` |
| `TextFilterResult:GetChatForUserAsync()` (legacy chat filter) | `TextChatService` (TextFilter removed with legacy chat) |
| Legacy chat: `Player.Chatted`, `ChatServiceRunner`, `Chat:FilterStringAsync` | `TextChatService` (legacy chat removed 2025-04-30) |
| `EditableMesh:GetTriangleVertices()` / `GetVertexColor()` / `SetVertexNormal()` / `RemoveTriangle()` (legacy mesh API; no 1:1 replacements) | Stable-ID API: `GetFaceVertices()` / `GetVertexColors()` + `GetColor()` / `SetNormal()` / `RemoveFace()` (faces may be quads); batch edits: `BatchSetValues()`; display/collision rebuild: `AssetService:CreateMeshPartAsync()` / `MeshPart:ApplyMesh()` |
| `VirtualInputManager:Move()` / `KeyPress()` / `ClickButton()`, `Player:MoveVector` / `MoveDirection` | `InputContext` / `InputBinding` / `InputAction` + `Player:Move()` |
| `AssetImportService:UploadAssetFromPathAsync()` / `UploadAssetFromContentAsync()` | `UploadVersionedAssetFromPathAsync()` / `UploadVersionedAssetFromContentAsync()` |
| `PlaceSettings:Get*/Set*Custom*` appearance/animation props | AvatarRules override props |
| `table.foreach()`, `table.foreachi()`, `table.getn()` | Generic `for` loops / `#t` |

### Classes
| Deprecated | Modern |
|------------|--------|
| `BodyVelocity` | `LinearVelocity` |
| `BodyPosition` | `AlignPosition` |
| `BodyGyro` | `AlignOrientation` |
| `BodyAngularVelocity` | `AngularVelocity` |
| `Hat` | `Accessory` |
| `HopperBin` | `Tool` |

### Properties
`BasePart.Velocity`, `BasePart.RotVelocity`, `Humanoid.Torso`, `Player.CharacterAppearance`, `Workspace.FilteringEnabled`, `Lighting.Technology` (use `Lighting.LightingStyle` + `Lighting.PrioritizeLightingQuality`) — all deprecated.

## Removed from engine (do not generate)
`StudioService:RequestClose`, `GeometryService:StitchMeshesAsync`, `CaptureService:PostToFeedAsync` / `CaptureSaved` / `ScreenshotHud` props, `TeamCreateService:ToggleManageCollaborators`, `Workspace:CSGAsyncDynamicCollision`, `AdPortal:TeleportConfirmed` / `TeleportRejected`, `AdService:PortalPrompt` (removed 2025-08), `StreamingService`, `ChatbotUIService` (removed 2026-02), legacy `AnimatedImage` (2026-10), `Blob` (2026-12), lowercase aliases `BasePart.size` / `Part.shape` (2026-06), legacy chat system (removed 2025-04-30).

## Valid in Studio 2026 — never flag
- `HttpService:GetAsync` / `PostAsync` / `RequestAsync`
- `Lighting.LightingStyle` property + `Enum.LightingStyle` / `Lighting.PrioritizeLightingQuality` (property, not method)
- `workspace:GetPartBoundsInBox()` + `OverlapParams`
- `NavigationService:FindPathAsync`, `NavigationPathFollower`, `NavigationGenerator`, `NavigationMeshConfiguration`
- `TelemetryService` (`LogCounter` / `LogEvent` / `LogStat`), `DataStore:GetVersionAtTimeAsync`
- `Selection:SelectionChangedThisFrame`, `AuthService` (`CanPromptAccountLinkAsync` / `PromptAccountLinkAsync`)
- `TextChatService` (`SendUniverseChatMessageAsync`, `OnIncomingMessage`, `CanUsersDirectChatAsync`), `KeyCode.Touch`
- `Model:GetMass`, `Instance:ClearAllChildren`, `Instance:Destroy`

## New-class type traps
Never extrapolate property types from a sibling class (`ParticleEmitter` 3D ↔ `ParticleEmitter2D`); verify each type in the docs before assigning. Incident: `makeEmitter` set `SpreadAngle = Vector2.new(360, 360)` on a `ParticleEmitter2D` — copied from the 3D API; on `ParticleEmitter2D` the property is a float (degrees), wrong-type assignment fails.

Same-name properties with different types (verified 2026-12 docs):
| Property | 3D `ParticleEmitter` | 2D `ParticleEmitter2D` |
|----------|----------------------|------------------------|
| `SpreadAngle` | `Vector2` (x=vertical, y=horizontal, deg) | `float` (deg; `360` = all directions) |
| `Acceleration` | `Vector3` (studs/s²) | `Vector2` (offset units/s²) |

2D-only props: `Blend`, `EmissionAngle`, `EmissionMode`, `EmissionOffset`, `EmissionSpread`, `LockedToParent`, `ZIndex`. 3D-only: `EmissionDirection`, `LightEmission`, `LockedToPart`, `Orientation`, `Shape*`, `Texture`, `VelocityInheritance`, `WindAffectsDrag`, `ZOffset`. No `EmissionRate` (it's `Rate`), no `Angle`/`AngleRange` (2D uses `EmissionAngle`/`SpreadAngle`).

## Migration patterns

**Raycast:**
```lua
const params = RaycastParams.new()
params.FilterDescendantsInstances = {character}
params.FilterType = Enum.RaycastFilterType.Exclude
const result = workspace:Raycast(origin, direction, params)
```

**BodyVelocity → LinearVelocity:**
```lua
const att = Instance.new("Attachment", part)
const lv = Instance.new("LinearVelocity")
lv.Attachment0 = att
lv.MaxForce = math.huge
lv.VectorVelocity = Vector3.new(0, 50, 0)
lv.RelativeTo = Enum.ActuatorRelativeTo.World
lv.Parent = part
```

**Animation:**
```lua
const animator = humanoid:FindFirstChildOfClass("Animator") or Instance.new("Animator", humanoid)
const track = animator:LoadAnimation(animInstance)
```

## Error adaptation
On `"X is not a valid member of Y"`:
1. Check casing (camelCase to PascalCase).
2. Check if deprecated entirely, find modern replacement.
3. Provide corrected code.

On `"attempt to assign to const variable"`: the variable was declared `const`. Either remove `const` if reassignment is intended, or use a different variable name.

## Checklist
- All Roblox API methods PascalCase
- No BodyMover classes
- Raycast via `workspace:Raycast()` + `RaycastParams`
- Animations via `Animator:LoadAnimation()`
- No `Region3` (use `GetPartBoundsInBox()`)
- `task.wait`/`task.spawn`/`task.delay` instead of `wait()`/`spawn()`/`delay()`
- No legacy chat (`Player.Chatted`, `ChatServiceRunner`); `TextChatService` only
- Sync→Async wave (2025-12): `...Async` twins for `MarketplaceService`, `Humanoid:ApplyDescription`/`PlayEmote`, `InsertService`, `BadgeService`, `AvatarEditorService`; group rank/role checks use `GroupService:GetRolesInGroupAsync()` (Player async rank/role twins deprecated). This is a list of renamed methods, not a rule: never append `Async` to a method that already ends in `Async` (DataStore `GetAsync`/`SetAsync`/`UpdateAsync` are the final official names)
- No API from the Removed list
- DataStoreService calls: `GetAsync` / `SetAsync` / `UpdateAsync` are the official method names — the `Async` suffix is already part of the name; never invent an extra suffix (`GetAsyncAsync`, `UpdateAsyncAsync` do not exist). pcall every call, backoff on throttle
- Character spawning uses `LoadCharacterAsync()`
- `const` used for immutable bindings (services, config, references that never reassign)
- Services use `const`, not `local`
- No `table.foreach`, `table.foreachi`, `table.getn`
- `ParticleEmitter2D` types differ from 3D `ParticleEmitter` (e.g. `SpreadAngle` float vs Vector2) — verify property types in docs before assigning

If uncertain: https://create.roblox.com/docs/reference/engine
