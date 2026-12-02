# Paladin Blessings and /bya config

*Deutsch: [Paladin-Segen](Paladin-Segen)*

## Single blessings

Pick Kings, Might or Wisdom on the bar and every press gives that blessing to the next player who lacks it.

**One blessing per Paladin:** a Paladin can only have one blessing on a player at a time. Players who already carry **any** blessing from you are skipped, so you never overwrite your own blessing by accident. If many players around you carry your blessing, the text under the button says *"N with your blessing"*.

## Auto (by class)

In Auto mode every target class has a **priority list**. The target gets the **first blessing on its list that it does not have yet** (from anyone, Greater Blessings included).

Default priorities:

| Target class | Priority |
|---|---|
| Warrior, Rogue | Might → Kings |
| Hunter, Paladin | Might → Kings → Wisdom |
| Druid, Shaman | Wisdom → Kings → Might |
| Mage, Priest, Warlock | Wisdom → Kings |

Examples:

- A Warrior without blessings gets **Might**.
- A Warrior who already has Might (from another Paladin) gets **Kings**.
- A Warrior with Might and Kings is skipped.
- A Warrior with only Wisdom still gets **Might** – Wisdom does not help him.

Blessings the target is too low for are skipped, and the next one on the list is tried (e.g. Kings below level 10).

## /bya config – your own priorities

`/bya config` opens the settings window:

- every class has **three priority slots**,
- **left-click** a slot: next blessing (Might → Kings → Wisdom → "–"),
- **right-click**: previous blessing,
- **"–"** means: don't buff this slot,
- **Defaults** resets all classes.

Your priorities are saved **account-wide** – all your Paladins share them. The same window also contains the option *"Buff in combat"* (see [Buffing in Combat](Buffing-in-Combat)).

Next: [Buffing in Combat](Buffing-in-Combat)
