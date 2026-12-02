# Fehlerbehebung

*English: [Troubleshooting](Troubleshooting)*

## Schnelle Lösungen

| Problem | Lösung |
|---|---|
| Addon fehlt in der AddOn-Liste | Ordner prüfen: `…/AddOns/BuffYourAllies/BuffYourAllies.toc` muss existieren (nicht `BuffYourAllies-main` oder ein Ordner im Ordner). Achte darauf, die **Forever**-Version installiert zu haben. |
| Leiste fehlt | Deine Klasse hat noch keinen unterstützten Buff gelernt, oder du hast `/bya hide` eingegeben – `/bya show` eingeben. |
| Klappt nur per Mouseover / „niemand in Reichweite“ | Freundliche Namensplaketten sind aus: **Shift+V** drücken oder `/bya plaketten` eingeben, bis „an“ gemeldet wird. |
| *„N mit deinem Segen“* (Paladin) | Diese Spieler tragen schon einen Segen von dir. Ein Paladin kann pro Spieler nur einen vergeben, deshalb werden sie absichtlich übersprungen. |
| Kein Makro angelegt | Deine Charakter-Makroplätze sind voll. Eines löschen, dann `/bya makro` eingeben. |
| Ein Buff fehlt in der Leiste | Vielleicht hast du ihn noch nicht gelernt. Sonst `/bya` eingeben und die Ausgabe melden. |
| Knopf zeigt *„im Kampf (aus)“* | Buffen im Kampf ist ausgeschaltet – siehe [Buffen im Kampf](Buffen-im-Kampf). |

## Warum wurde ein Spieler nicht gebufft? – `/bya check`

Nimm den Spieler ins Ziel und gib `/bya check` ein. Die letzte Zeile zeigt das Ergebnis:

| Ergebnis | Bedeutung |
|---|---|
| `buff …` | der Spieler würde mit diesem Buff gebufft |
| `skip: has` | hat den Buff schon (oder einen stärkeren / eine Gruppenversion) |
| `skip: mine` | *(Paladin)* trägt schon einen Segen von dir |
| `skip: range` | außer Reichweite |
| `skip: low` | für jeden Rang zu niedrig |
| `skip: pending` | kurz gesperrt (gerade angeklickt oder ein Zauber ist eben fehlgeschlagen) |

Die Zeilen darüber zeigen die Details: Stufe, Klasse, Rang eines vorhandenen Buffs (`hasBuff=true (Rang 3)`), den Rang, den du wirken würdest, und drei Reichweiten-Antworten (`inRange=… (name=… rank=… book=…)`).

## Was macht ein Druck? – `/bya debug`

`/bya debug` schreibt bei jedem Druck eine Zeile: Ziel, Zauber und das verwendete Makro. Findet ein Druck niemanden, listet es jeden geprüften Spieler mit Grund auf, z. B. `Xarathel(target)=pending 3s`. Nochmal `/bya debug` eingeben zum Abschalten.

## Lua-Fehler

WoW versteckt Addon-Fehler standardmäßig. Gib `/console scriptErrors 1` ein, dann `/reload`. Erscheint ein Fehlerfenster, kopier dessen Text in deine Fehlermeldung.

## Chat-Ausgabe kopieren

Im WoW-Chat lässt sich nichts markieren. Gib `/chatlog` ein, wiederhol das Problem, gib erneut `/chatlog` ein. Der Text landet in `World of Warcraft/_forever_/Logs/WoWChatLog.txt` (manchmal erst nach dem Ausloggen vollständig).

## Einen Fehler melden

Bitte angeben: was du gemacht hast, was du erwartet hast, die Ausgabe von `/bya check` oder `/bya debug`, einen eventuellen Lua-Fehlertext und deine Addon-Version (`/bya version`).
