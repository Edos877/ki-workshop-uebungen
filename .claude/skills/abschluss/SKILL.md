---
name: abschluss
description: Schließt eine Änderung sauber ab. Führt die Tests aus, prüft die Änderung gegen die Projektregeln und die Checkliste und schlägt eine Commit-Nachricht vor. Verwenden, wenn jemand „Abschluss“, „mach den Abschluss“ oder „Ist das fertig?“ sagt.
---

# Abschluss

Am Ende soll klar sein, ob die Änderung übernommen werden kann.

## Ablauf

1. Führe die Tests aus, wie in `CLAUDE.md` unter „Befehle“ beschrieben.
   Schlägt ein Test fehl: stoppen und den Fehler nennen. Nichts reparieren.
2. Lies die Änderungen gegenüber `main`: `git diff main`.
3. Prüfe die Änderungen gegen die Regeln in `CLAUDE.md` und gegen jeden Punkt
   in `material/checkliste-ki-code.md`. Je Punkt: erfüllt, offen oder verletzt,
   immer mit Beleg (Datei und Zeile oder Testausgabe). Punkte, die nur ein
   Mensch beurteilen kann, etwa „Ich verstehe jede geänderte Zeile“, markierst
   du als „Ihre Entscheidung“.
4. Schlage eine Commit-Nachricht vor: ein Satz, was geändert wurde und warum.
5. Gib das Ergebnis genau im Aufbau von [vorlage.md](vorlage.md) aus.

## Nicht erlaubt

- Committen, pushen oder Branches wechseln.
- Code oder Tests ändern. Dieser Skill prüft nur.
- Etwas als „erfüllt“ melden, das du nicht belegen kannst. Dann ist es „offen“.
