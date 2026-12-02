# So funktioniert es

*English: [How It Works](How-It-Works)*

## Ein Druck = ein Zauber

Blizzard erlaubt Addons nicht, von selbst zu zaubern. Jeder Buff braucht einen Tastendruck oder Klick von dir. BuffYourAllies übernimmt nur das Suchen, Sortieren und Anvisieren. Programme, die Tasten für dich drücken, verstoßen gegen die Nutzungsbedingungen – das Addon ist auf einen Druck pro Zauber ausgelegt.

## Spieler finden: Namensplaketten

WoW gibt Addons **keine Liste der Spieler in der Nähe**. Außerhalb deiner Gruppe sieht ein Addon nur:

- dein Ziel,
- deinen Fokus,
- den Spieler unter der Maus,
- **Namensplaketten**.

Ohne freundliche Namensplaketten würde nur Mouseover funktionieren. Deshalb schaltet das Addon sie beim Einloggen ein (außerhalb des Kampfes). Schaltest du sie mit Shift+V aus, steht unter dem Knopf *„Plaketten aus (Shift+V)“*. Spieler werden ungefähr so weit gefunden, wie Namensplaketten sichtbar sind. NPCs werden immer ignoriert.

## Zaubern auf Spieler aus Namensplaketten

WoW akzeptiert eine Namensplakette nicht direkt als Zauberziel. Für diese Spieler führt der Knopf ein kurzes Makro aus: **Spieler per Name anvisieren → Buff wirken → dein vorheriges Ziel wiederherstellen** (oder das Ziel löschen, wenn du keins hattest). Du selbst, dein Ziel, Fokus und Mouseover werden direkt gebufft.

## Der passende Rang

Ein Buff über seinen Namen nutzt immer deinen höchsten Rang – und den lehnt das Spiel bei zu niedrigen Spielern ab (*„Ziel ist zu niedrig“*). Deshalb prüft das Addon deine Ränge **von oben nach unten** und wirkt den höchsten, den das Ziel bekommen darf:

> **Stufe des Ziels + 10 ≥ Zauberstufe des Rangs**

Beispiel (Arkane Intelligenz): Stufe 3 bekommt Rang 1, Stufe 10 → Rang 2, Stufe 20 → Rang 3, Stufe 50 → Rang 5. Wird ein niedrigerer Rang genutzt, steht er gelb unter dem Knopf.

Meldet das Spiel trotzdem *„Ziel ist zu niedrig“*, merkt sich das Addon das für diesen Spieler 15 Minuten lang und nimmt beim nächsten Mal einen Rang tiefer.

## Schwächere Buffs aufwerten

Außerhalb des Kampfes liest das Addon, welchen Rang der Buff eines Spielers hat. Kannst du einen **höheren Rang** geben, wird der Spieler erneut gebufft, und dein stärkerer Buff ersetzt den schwächeren. Gleiche oder höhere Ränge, Gruppenversionen und unbekannte Ränge bleiben unangetastet.

## Kurze Sperren

- Nach jedem Druck ist der gewählte Spieler **2 Sekunden** gesperrt, damit ein schneller Doppeldruck ihn nicht zweimal bufft.
- Schlägt ein Zauber fehl (z. B. Spieler nicht im Sichtfeld), wird der Spieler **3 Sekunden** übersprungen, und der nächste Druck geht an jemand anderen.
- Drücke während der globalen Abklingzeit zählen nicht als Fehlschlag.

## Versionscheck

Addons haben keinen Internetzugriff, CurseForge lässt sich also nicht direkt fragen. Stattdessen teilt BuffYourAllies seine Versionsnummer unsichtbar mit **Gilden- und Gruppenmitgliedern**, die es auch nutzen. Hat jemand eine neuere Version, bekommst du einmal pro Sitzung einen Hinweis. In Dungeons und Schlachtzügen funktioniert das nicht (Forever sperrt dort Addon-Nachrichten).

## Gespeicherte Einstellungen

- **Pro Charakter:** gewählter Buff, Position der Leiste, Buffen im Kampf, ausgeblendete Leiste.
- **Accountweit:** Paladin-Prios aus `/bya config`.

Weiter: [Fehlerbehebung](Fehlerbehebung)
