---
name: roblox-api-safety
description: Detect and prevent deprecated or fabricated Roblox API usage in Luau code. Triggers on Roblox/Luau code requests, deprecated methods, API errors, or API validation. Forces modern current components, scans for deprecated and hallucinated APIs, auto-corrects with verified replacements.
---

# Roblox API Safety

Scan all Luau code for deprecated APIs. Flag and replace before execution.

## Verification
Do not stop until you have verified your own work. Re-check generated code against this list before reporting DONE. This list is a catalog, not a source of truth:
- API in this list → check its signature only when you call it.
- API NOT in this list → consult the live reference before using it (do not generate from memory).
- API you could not verify → declare it unverified in your reply; never present it as verified.

## Never fabricate APIs
A service, method or property that is not in this list or the live reference does not exist — never generate it. Common hallucination traps: `AudioService` (real: `SoundService`), `UserIds` service (real: `UserService`), `VirtualInputManager` input methods (internal; use `InputContext`/`InputBinding`/`InputAction`). When in doubt, verify against https://create.roblox.com/docs/reference/engine before generating code.

## Code rules (strict)
Style, naming, language and `const`/`local` rules live in the roblox-best-practices skill — this skill only validates engine API usage.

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

`const` makes the binding immutable, not the value. A `const` table still allows mutation of contents. Use `table.freeze()` when content immutability is required. `const` vs `local` choice: see roblox-best-practices.

## Deprecated → Modern

### Methods
| Deprecated | Modern |
|------------|--------|
| camelCase methods | PascalCase equivalent |
| `getService()` | `GetService()` |
| `Humanoid:LoadAnimation()` | `Animator:LoadAnimation()` |
| `FindPartOnRay()`, `FindPartOnRayWithIgnoreList()` | `workspace:Raycast()` + `RaycastParams` |
| `FindPartsInRegion3()`, `IsRegion3Empty()` | `workspace:GetPartBoundsInBox()` + `OverlapParams` — approximate (bounding boxes); for exact geometry (MeshParts, unions, cylinders, spheres) use `workspace:GetPartsInPart(part, OverlapParams)` |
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
| Legacy chat: `ChatServiceRunner`, `Chat:FilterStringAsync` (removed 2025-04-30) | `TextChatService`. `Player.Chatted` is NOT removed — it remains a public event; only the `recipient` parameter is deprecated (use the player's identity instead) — do not delete working `Chatted` handlers |
| `EditableMesh:GetTriangleVertices()` / `GetVertexColor()` / `SetVertexNormal()` / `RemoveTriangle()` (legacy mesh API; no 1:1 replacements) | Stable-ID API: `GetFaces()` / `GetFaceVertices(faceId)` / `GetVertexColors(vertexId)` / `RemoveFace()` (faces may be quads); shared-vertex color/normal seams need the per-face methods `GetVertexFaceColor(vertexId, faceId)` / `SetVertexFaceColor` / `GetVertexFaceNormal` / `SetVertexFaceNormal`; batch edits: `BatchSetValues()`; display/collision rebuild: `AssetService:CreateMeshPartAsync()` / `MeshPart:ApplyMesh()` |
| `VirtualInputManager:Move()` / `KeyPress()` / `ClickButton()` | `InputContext` / `InputBinding` / `InputAction` |
| `Player.MoveVector` / `Player.MoveDirection` (do not exist as Player properties) | Read direction: `Humanoid.MoveDirection` (Vector3, read-only, not replicated); issue a move: `Humanoid:Move(direction)` / `Player:Move(direction, relativeToCamera?)` — never invent Player move properties |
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
`StudioService:RequestClose`, `GeometryService:StitchMeshesAsync`, `CaptureService:PostToFeedAsync` / `CaptureSaved` / `ScreenshotHud` props, `TeamCreateService:ToggleManageCollaborators`, `Workspace:CSGAsyncDynamicCollision`, `AdPortal:TeleportConfirmed` / `TeleportRejected`, `AdService:PortalPrompt` (removed 2025-08), `StreamingService`, `ChatbotUIService` (removed 2026-02), legacy `AnimatedImage` (2026-10), `Blob` (2026-12), lowercase aliases `BasePart.size` / `Part.shape` (2026-06), legacy chat system (removed 2025-04-30 — the `Chat` service/`ChatServiceRunner`; the public `Player.Chatted` event survived).

## Valid in Studio 2026 — never flag
- `HttpService:GetAsync` / `PostAsync` / `RequestAsync`
- `Lighting.LightingStyle` property + `Enum.LightingStyle` / `Lighting.PrioritizeLightingQuality` (property, not method)
- `workspace:GetPartBoundsInBox()` + `OverlapParams` (approximate); `workspace:GetPartsInPart(part, overlapParams)` (exact geometry, replaces `BasePart:GetTouchingParts()`)
- `Player.Chatted` event (public; only the `recipient` parameter is deprecated)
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
`MaxForce` is a context choice, not a default: it only applies with `ForceLimitsEnabled = true` and `ForceLimitMode = Magnitude` (unlimited = `ForceLimitsEnabled = false`). Preserving old per-axis `BodyVelocity` clamps: `ForceLimitMode = Enum.ForceLimitMode.PerAxis` + `MaxAxesForce` (planar: `MaxPlanarAxesForce`).

**Animation:**
```lua
const animator = humanoid:FindFirstChildOfClass("Animator") or Instance.new("Animator", humanoid)
const track = animator:LoadAnimation(animInstance)
```
Animator: create on the server and let it replicate — a client-side `Instance.new("Animator")` fallback makes a local-only instance that will not replicate; use the fallback on the server only. The Animator must be in the Workspace before `LoadAnimation()`. `LoadAnimation()` always creates a NEW `AnimationTrack` — to look up an existing track use `GetTrackByAnimationId(animationId)` (returns nil, never re-loads). Non-player NPCs: load and start animations on the server for replication.

## Error adaptation
On `"X is not a valid member of Y"`:
1. Verify `Y`'s actual class first (`Y:GetClass()`) — the member can live on a different class, the instance may not be loaded/replicated yet, the hierarchy may be wrong, or the member may have been removed.
2. Check casing (camelCase to PascalCase).
3. Check if deprecated entirely, find modern replacement.
4. Provide corrected code.

On `"attempt to assign to const variable"`: the variable was declared `const`. Either remove `const` if reassignment is intended, or use a different variable name.

## Checklist
- Engine class members PascalCase — global Lua libraries keep their own casing (`task.wait()`, `table.insert()`, `math.clamp()`, `string.format()`), never "fix" standard library names
- No BodyMover classes
- Raycast via `workspace:Raycast()` + `RaycastParams`
- Animations via `Animator:LoadAnimation()`
- No `Region3` (`GetPartBoundsInBox()` approximate; `workspace:GetPartsInPart()` for exact geometry)
- `task.wait`/`task.spawn`/`task.delay` instead of `wait()`/`spawn()`/`delay()`
- No legacy Chat system (`ChatServiceRunner`, `Chat:FilterStringAsync`); chat logic via `TextChatService` — `Player.Chatted` stays valid, only `recipient` is deprecated
- Sync→Async wave (2025-12): `...Async` twins for `MarketplaceService`, `Humanoid:ApplyDescription`/`PlayEmote`, `InsertService`, `BadgeService`, `AvatarEditorService`; group rank/role checks use `GroupService:GetRolesInGroupAsync()` (Player async rank/role twins deprecated). This is a list of renamed methods, not a rule: never append `Async` to a method that already ends in `Async` (DataStore `GetAsync`/`SetAsync`/`UpdateAsync` are the final official names)
- No API from the Removed list
- DataStoreService calls: `GetAsync` / `SetAsync` / `UpdateAsync` are the official method names — the `Async` suffix is already part of the name; never invent an extra suffix (`GetAsyncAsync`, `UpdateAsyncAsync` do not exist). pcall every call, backoff on throttle
- Character spawning uses `LoadCharacterAsync()`
- No `table.foreach`, `table.foreachi`, `table.getn`
- `ParticleEmitter2D` types differ from 3D `ParticleEmitter` (e.g. `SpreadAngle` float vs Vector2) — verify property types in docs before assigning

If uncertain: https://create.roblox.com/docs/reference/engine
