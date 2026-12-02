# How It Works

*Deutsch: [So funktioniert es](So-funktioniert-es)*

## One press = one cast

Blizzard does not allow addons to cast on their own. Every buff needs a key press or click from you. BuffYourAllies only does the searching, sorting and targeting. Tools that press keys for you are against the Terms of Use – the addon is built for one press per cast.

## Finding players: nameplates

WoW gives addons **no list of nearby players**. Outside your group an addon only sees:

- your target,
- your focus,
- the player under your mouse,
- **nameplates**.

Without friendly nameplates only mouseover would work. That is why the addon turns them on at login (out of combat). If you switch them off with Shift+V, the text under the button says *"nameplates off (Shift+V)"*. Players are found roughly as far as nameplates are visible. NPCs are always ignored.

## Casting on players from nameplates

WoW does not accept a nameplate as a direct spell target. For those players the button runs a short macro: **target the player by name → cast the buff → restore your previous target** (or clear it if you had none). Yourself, your target, focus and mouseover are buffed directly.

## The right rank

Casting a buff by name always uses your highest rank – and the game refuses it on players who are too low (*"Target is too low level"*). So the addon checks your ranks **from the top down** and casts the highest one the target can receive:

> **target level + 10 ≥ rank spell level**

Example (Arcane Intellect): a level 3 player gets rank 1, level 10 → rank 2, level 20 → rank 3, level 50 → rank 5. When a lower rank is used, it is shown in yellow under the button.

If the game still says *"Target is too low level"*, the addon remembers that for this player for 15 minutes and uses one rank lower next time.

## Upgrading weaker buffs

Out of combat the addon reads which rank a player's buff has. If you can give a **higher rank**, the player is buffed again and your stronger buff replaces the weaker one. Equal or higher ranks, group versions and unknown ranks are left alone.

## Short locks

- After each press the chosen player is locked for **2 seconds**, so a quick double press never buffs them twice.
- If a cast fails (e.g. the player is out of sight), the player is skipped for **3 seconds** and the next press goes to someone else.
- Presses during the global cooldown don't count as failures.

## Version check

Addons have no internet access, so CurseForge cannot be asked directly. Instead BuffYourAllies shares its version number invisibly with **guild and group members** who also use it. If one of them has a newer version, you get a hint once per session. This does not work inside dungeons and raids (Forever blocks addon messages there).

## Saved settings

- **Per character:** selected buff, bar position, buffing in combat, hidden bar.
- **Account-wide:** Paladin priorities from `/bya config`.

Next: [Troubleshooting](Troubleshooting)
