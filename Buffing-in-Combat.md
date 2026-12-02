# Buffing in Combat

*Deutsch: [Buffen im Kampf](Buffen-im-Kampf)*

Buffing in combat is **on by default**.

## Why it works differently in combat

WoW: Forever uses the modern addon rules: **in combat an addon may neither pick new targets nor read other players' buffs.** So the addon cannot check anything during a fight.

## The combat list

When a fight starts, BuffYourAllies takes the **current list**:

1. you first,
2. then everyone nearby who lacked the buff a moment ago (combos included),

up to **25 casts**. During the fight **every press buffs the next one on the list**. The text under the button shows who is next, e.g. *"Combat: Bert (4/7)"*. When the list is finished, the button does nothing until the fight is over.

## Limits

- Nothing is re-checked during the fight. If someone moved out of range or got buffed by someone else, the game refuses that cast and the next press moves on.
- Players who show up during the fight are only considered after the fight.
- After the fight the button works normally again.

## Turning it off

- `/bya config` → untick **"Buff in combat"**, or
- `/bya combat` (also `/bya fight`, `/bya kampf`) toggles it.

When it is off, the button rests during fights and shows *"in combat (off)"*. The setting is saved per character.

Next: [Commands](Commands)
