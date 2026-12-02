# Troubleshooting

*Deutsch: [Fehlerbehebung](Fehlerbehebung)*

## Quick fixes

| Problem | Solution |
|---|---|
| Addon is not in the AddOn list | Check the folder: `…/AddOns/BuffYourAllies/BuffYourAllies.toc` must exist (not `BuffYourAllies-main` or a folder inside a folder). Make sure you installed the **Forever** version. |
| Bar is missing | Your class has not learned a supported buff yet, or you typed `/bya hide` – type `/bya show`. |
| Only works with mouseover / "nobody in range" | Friendly nameplates are off: press **Shift+V** or type `/bya plates` until it reports "on". |
| *"N with your blessing"* (Paladin) | These players already carry one of your blessings. A Paladin can only give one per player, so they are skipped on purpose. |
| No macro was created | Your character macro slots are full. Delete one, then type `/bya macro`. |
| A buff is missing from the bar | You may not have learned it yet. Otherwise type `/bya` and report the output. |
| Button shows *"in combat (off)"* | Buffing in combat is turned off – see [Buffing in Combat](Buffing-in-Combat). |

## Why was a player not buffed? – `/bya check`

Target the player and type `/bya check`. The last line shows the result:

| Result | Meaning |
|---|---|
| `buff …` | the player would be buffed with this buff |
| `skip: has` | already has the buff (or a stronger one / a group version) |
| `skip: mine` | *(Paladin)* already has one of your blessings |
| `skip: range` | out of range |
| `skip: low` | below the minimum level for every rank |
| `skip: pending` | briefly locked (just clicked or a cast failed a moment ago) |

The lines above show the details: level, class, rank of an existing buff (`hasBuff=true (Rank 3)`), the rank you would cast and three range answers (`inRange=… (name=… rank=… book=…)`).

## What does a press do? – `/bya debug`

`/bya debug` prints a line for every press: target, spell and the macro used. If a press finds nobody, it lists every player it checked with the reason, e.g. `Xarathel(target)=pending 3s`. Type `/bya debug` again to turn it off.

## Lua errors

WoW hides addon errors by default. Type `/console scriptErrors 1`, then `/reload`. If an error window appears, copy its text into your bug report.

## Copying chat output

WoW chat cannot be selected. Type `/chatlog`, reproduce the problem, type `/chatlog` again. The text is written to `World of Warcraft/_forever_/Logs/WoWChatLog.txt` (sometimes only complete after logging out).

## Reporting a bug

Please include: what you did, what you expected, the output of `/bya check` or `/bya debug`, any Lua error text and your addon version (`/bya version`).
