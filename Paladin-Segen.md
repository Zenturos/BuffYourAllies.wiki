# Paladin-Segen und /bya config

*English: [Paladin Blessings](Paladin-Blessings)*

## Einzelne Segen

Wähl SdK, SdM oder SdW in der Leiste, und jeder Druck gibt diesen Segen dem nächsten Spieler, dem er fehlt.

**Ein Segen pro Paladin:** Ein Paladin kann pro Spieler nur einen Segen gleichzeitig vergeben. Spieler, die schon **irgendeinen** Segen von dir tragen, werden übersprungen – so überschreibst du nie versehentlich deinen eigenen Segen. Tragen viele Spieler um dich herum deinen Segen, steht unter dem Knopf *„N mit deinem Segen“*.

## Auto (Klasse)

Im Auto-Modus hat jede Klasse des Ziels eine **Prioritätenliste**. Das Ziel bekommt den **ersten Segen seiner Liste, den es noch nicht hat** (egal von wem, auch als Großer Segen).

Standard-Reihenfolge:

| Klasse des Ziels | Reihenfolge |
|---|---|
| Krieger, Schurke | SdM → SdK |
| Jäger, Paladin | SdM → SdK → SdW |
| Druide, Schamane | SdW → SdK → SdM |
| Magier, Priester, Hexenmeister | SdW → SdK |

Beispiele:

- Ein Krieger ohne Segen bekommt **SdM**.
- Ein Krieger, der SdM schon hat (von einem anderen Paladin), bekommt **SdK**.
- Ein Krieger mit SdM und SdK wird übersprungen.
- Ein Krieger, der nur SdW hat, bekommt trotzdem **SdM** – SdW nützt ihm nichts.

Segen, für die das Ziel zu niedrig ist, werden übersprungen, und der nächste der Liste wird probiert (z. B. SdK unter Stufe 10).

## /bya config – eigene Prios

`/bya config` öffnet das Einstellungsfenster:

- jede Klasse hat **drei Prio-Felder**,
- **Linksklick** auf ein Feld: nächster Segen (SdM → SdK → SdW → „–“),
- **Rechtsklick**: vorheriger Segen,
- **„–“** heißt: dieses Feld nicht buffen,
- **Standard** setzt alle Klassen zurück.

Deine Prios werden **accountweit** gespeichert – alle deine Paladine teilen sie. Im selben Fenster findest du auch die Option *„Im Kampf buffen“* (siehe [Buffen im Kampf](Buffen-im-Kampf)).

Weiter: [Buffen im Kampf](Buffen-im-Kampf)
