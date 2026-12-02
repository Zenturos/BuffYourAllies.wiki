# Buffen im Kampf

*English: [Buffing in Combat](Buffing-in-Combat)*

Buffen im Kampf ist **standardmäßig an**.

## Warum es im Kampf anders funktioniert

WoW: Forever nutzt die modernen Addon-Regeln: **Im Kampf darf ein Addon weder neue Ziele auswählen noch Buffs anderer Spieler auslesen.** Während eines Kampfes kann das Addon also nichts prüfen.

## Die Kampfliste

Bei Kampfbeginn übernimmt BuffYourAllies die **aktuelle Liste**:

1. zuerst dich,
2. dann alle in der Nähe, denen der Buff gerade fehlte (Kombis eingeschlossen),

bis zu **25 Zauber**. Im Kampf bufft **jeder Druck den Nächsten auf der Liste**. Unter dem Knopf steht, wer dran ist, z. B. *„Kampf: Bert (4/7)“*. Ist die Liste abgearbeitet, macht der Knopf bis zum Kampfende nichts mehr.

## Grenzen

- Während des Kampfes wird nichts neu geprüft. Ist jemand außer Reichweite geraten oder wurde von anderen gebufft, lehnt das Spiel den Zauber ab, und der nächste Druck macht weiter.
- Wer erst während des Kampfes dazukommt, wird erst nach dem Kampf berücksichtigt.
- Nach dem Kampf arbeitet der Knopf wieder ganz normal.

## Abschalten

- `/bya config` → Häkchen bei **„Im Kampf buffen“** entfernen, oder
- `/bya kampf` (auch `/bya combat`, `/bya fight`) schaltet um.

Ist es aus, ruht der Knopf im Kampf und zeigt *„im Kampf (aus)“*. Die Einstellung gilt pro Charakter.

Weiter: [Befehle](Befehle)
