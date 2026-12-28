# FPS animation asset IDs

These Animation instances remain in the Roblox Studio place. This manifest records the asset IDs so the hand/character and first-person weapon animations can be restored or checked later.

## Character animations (arms and held-weapon pose)

Loaded by `ReplicatedStorage.Blaster.Scripts.CharacterAnimationController` from each Tool's `Animations` folder.

| Tool | Animation | Asset ID |
|---|---|---|
| AutoBlaster | Idle / hold | rbxassetid://17747384020 |
| AutoBlaster | Shoot | rbxassetid://17747381445 |
| AutoBlaster | Reload | rbxassetid://17747385966 |
| Blaster | Idle / hold | rbxassetid://17747125537 |
| Blaster | Shoot | rbxassetid://17747128593 |
| Blaster | Reload | rbxassetid://17747123905 |

## First-person viewmodel animations

Loaded by `ReplicatedStorage.Blaster.Scripts.ViewModelController` from `ReplicatedStorage.Blaster.ViewModels`.

| Viewmodel | Animation | Asset ID |
|---|---|---|
| AutoBlaster | Idle | rbxassetid://17649922695 |
| AutoBlaster | Equip | rbxassetid://17649933851 |
| AutoBlaster | Shoot | rbxassetid://17649937140 |
| AutoBlaster | Reload | rbxassetid://17649942928 |
| Blaster | Idle | rbxassetid://17650466245 |
| Blaster | Equip | rbxassetid://17650548633 |
| Blaster | Shoot | rbxassetid://17650473461 |
| Blaster | Reload | rbxassetid://17650688812 |

The character Tool folders do not have separate Equip animations; the first-person viewmodels do.
