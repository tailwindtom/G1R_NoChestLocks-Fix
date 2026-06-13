# G1R NoChestLocks — hook-registration fix

A small community fix for **G1R_NoChestLocks** (the Gothic 1 Remake lockpicking-bypass
mod) by **Davidrofl**. On some UE4SS builds the mod loads but does nothing — chests and
doors still need lockpicking. This repo contains a one-function fix and a diff, shared
back for upstream.

## The bug

At startup the mod registers its hooks in order. The 2nd hook targets a Blueprint widget
that isn't loaded yet at that point:

```
/Game/UI/LockPick/W_LockPickUI.W_LockPickUI_C:Construct
```

On the affected UE4SS builds, `RegisterHook` on a not-yet-loaded `/Game/` Blueprint
**hard-aborts the script's main chunk** — the failure unwinds *past* the `pcall` guard.
Because that registration runs inline in the main chunk, every `register_hook(...)` call
**after** it never runs — including:

```
/Script/G1R.AbilityTask_LockPick:TryOpenLock
```

…which is the hook that actually bypasses the lock. So only the very first hook installs
and the mod silently does nothing.

Log signature (multiple users reported exactly this):

```
[RegisterHook] Registered native hook (..) for Function
    /Script/G1R.GameplayAbilityInteractionBase:OnPreTargetLocationReached
Tried to register a hook with Lua function 'RegisterHook' but no UFunction ...
Function Name: /Game/UI/LockPick/W_LockPickUI.W_LockPickUI_C:Construct
    ...scripts\main.lua:971 ... 'pcall' ... main.lua:970 ... main.lua:995: in main chunk
```

…and then no further hooks register.

## The fix

Run each hook registration in its **own deferred callback** (`ExecuteWithDelay`), and
**queue the retry *before* attempting**. A hard abort then only kills that one callback —
the critical lock-bypass hooks still install, and the UI hook keeps retrying until its
widget actually exists. Only the `register_hook` function is changed.

See **[register_hook_fix.diff](register_hook_fix.diff)** for the exact change.

## How to apply

- Replace `Mods/G1R_NoChestLocks/Scripts/main.lua` with **[main.lua](main.lua)** from this
  repo, **or** apply `register_hook_fix.diff` to your copy.
- Restart the game. Chests open without the minigame again.

Tested on UE4SS `3.0.1-326-g940af53` / Gothic 1 Remake (UE 5.4.3).

## Credit

The original mod and all of the actual lockpicking-bypass logic are by **Davidrofl**
(Nexus Mods). This repository only contains the hook-registration fix and is meant to be
handed back upstream — not a re-release.
