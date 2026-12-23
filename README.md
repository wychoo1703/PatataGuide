# PatataGuide – Downloads, Quellen und Feedback

Hier sammeln wir Probleme und Verbesserungsvorschläge zu PatataGuide, dem Horde-Questguide für WoW Forever.

## Öffentliche Beta und Quellcode

Die erste öffentliche Beta ist **0.12.3**. Die [CurseForge-Projektseite](https://www.curseforge.com/wow/addons/patataguide) wird nach Freigabe durch CurseForge verfügbar. Für den Geländewegweiser wird [ZugZugGo](https://www.curseforge.com/wow/addons/zugzuggo) benötigt.

**0.12.3 korrigiert die Questautomatik:** Nur der aktuelle Guide-Schritt und seine ausdrücklich gebündelten Quests werden automatisch angenommen oder abgegeben. Andere und spätere Quests bleiben manuell; eine Beuteauswahl wird nie automatisch getroffen. 0.12.2 ist überholt. Nach dem Update `/reload` ausführen.

Der vollständige [Quellstand 0.12.3](./PatataGuide-0.12.3-source.zip) enthält den lesbaren Lua-Code, Tests, Werkzeuge sowie die exakten Eingabedaten und Generatoren für die Questtabellen. Entpacke das Archiv und lies die enthaltene README für Build und Tests. Das Quellarchiv ist kein Paket zur direkten Installation durch einen Addon-Manager.

Eigener PatataGuide-Code: **GPL-3.0-only**, siehe [LICENSE](./LICENSE). Die enthaltenen Fremddaten behalten ihre ursprünglichen Lizenzhinweise. Die Navigation von ZugZugGo und kostenpflichtige Guides sind nicht enthalten.

## Problem oder Idee melden

1. Klicke im Addon beim betroffenen Schritt auf **Feedback** oder verwende `/pg feedback`.
2. Wähle eine Kategorie und beschreibe kurz, was passiert ist beziehungsweise was du verbessern möchtest.
3. Klicke auf **Bericht markieren** und kopiere den Text mit **Strg+C**.
4. Öffne in diesem Repository **Issues → New issue**, wähle das passende Formular und füge den Bericht ein.
5. Hänge bei Darstellungs- oder Pfeilproblemen möglichst einen Screenshot an.

Falls das Addon nicht startet, kannst du auch ohne Bericht eine Meldung mit Fehlerbeschreibung und Addon-/Clientversion erstellen. Entferne persönliche Angaben aus Freitext und Screenshots, bevor du sie öffentlich teilst.

Der Bericht enthält die beim Öffnen erfasste Quest- und UI-Diagnose. Er wird nicht automatisch übertragen. Der Wegweiser wird durch das separate Addon ZugZugGo bereitgestellt; dessen Status wird im Bericht mit aufgeführt.

## Was besonders hilft

- **Quests:** Wo blieb der Guide hängen? War die Quest bereits erledigt oder nicht verfügbar?
- **Laufwege:** Welcher Umweg entstand, und welche bessere Verbindung hast du gefunden?
- **Pfeil:** An welcher Brücke, Höhle oder Geländestelle stimmt der Weg nicht?
- **Bedienung:** Welche Einstellung, Fenstergröße oder Schriftgröße war betroffen?
- **Ideen:** Was möchtest du erreichen, und wie würde die Änderung beim Spielen helfen?

Die Routen werden weiter erprobt. Es gibt keine Zusage einer nachgewiesen schnellsten oder vollständig lückenlosen 1–60-Route. Die Oberfläche und Guidehinweise sind derzeit überwiegend deutsch.
