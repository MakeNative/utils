---
name: filmen
description: Dokumentiert eine große Agenten-Arbeit als Rohmaterial für einen späteren Film. Der Skill legt einen Film-Ordner an, schreibt die AGENT.md dieser Arbeit und startet den Agenten utils:film-agent im Hintergrund. Der Agent nimmt nach jedem Meilenstein das Produkt, Claude Code im Terminal, Code, Pipeline-Protokolle, Designs und die Geschichte der Zusammenarbeit auf. Er schneidet nichts. Nutze den Skill, wenn jemand sagt „dokumentier das als Film", „nimm Rohmaterial für den Kurs auf", „mach immer wieder kleine Filme vom Fortschritt" oder wenn eine laufende Arbeit einen Meilenstein erreicht und schon gefilmt wird. Triggers on: /utils:filmen [arbeit] [meilenstein]
argument-hint: "[arbeit] [meilenstein]"
---

Eingabe: $ARGUMENTS

# filmen: Rohmaterial einer Agenten-Arbeit sammeln

Lange Agenten-Arbeiten (ein Produkt über Tage, viele Läufe, viele Agenten) sind
gutes Material für Kurse und Demos. Hinterher lassen sie sich aber kaum noch
filmen. Dieser Skill sorgt dafür, dass unterwegs genug Rohmaterial entsteht.
Den Schnitt macht die Person später selbst.

## Beim ersten Aufruf für eine Arbeit

1. **Arbeit benennen.** Nimm den Namen aus `$ARGUMENTS`, sonst einen kurzen
   Namen aus dem Ziel der Sitzung (Kleinbuchstaben, mit Bindestrich). Der
   Ordner ist `~/make-native-film/<arbeit>/`.
2. **Nur fragen, was du nicht selbst weißt**, in höchstens einer Frage mit
   Optionen:
   - Format: 16:9 ohne Einblendungen (Standard), 16:9 mit Einblendungen oder
     9:16 fürs Handy.
   - Ob etwas nicht ins Bild darf, etwa Kundennamen.
3. **`AGENT.md` schreiben** in den Ordner. Sie ergänzt den Agenten um das, was
   nur diese Arbeit hat:
   - Ziel und Start der Arbeit, mit Datum und dem ersten Auftrag in den Worten
     der Person.
   - Quellen: Worktree, Branch und Basis-Commit, Run-Ordner, Statusdatei, wie
     das Produkt startet oder wo es live ist (Zugangsdaten nur als Pfad, nie
     als Wert), und die Sitzungsprotokolle (`~/.claude/projects/<projekt>/`).
   - Das gewählte Format und was nicht ins Bild darf.
   - Abschnitte oder Meilensteine der Arbeit, soweit bekannt.
4. **Agent starten:** `utils:film-agent` im Hintergrund. Der Auftrag enthält
   Ordner, Arbeit und „erster Lauf: alles vom Start bis jetzt“.
5. **Der Person sagen**, wo das Material liegt (`clips/`, `timeline.md`) und
   dass ab jetzt nach jedem Meilenstein gefilmt wird.

## Bei jedem Meilenstein danach

Ein Meilenstein ist zum Beispiel: ein Abschnitt entworfen, gebaut, geprüft oder
live, ein Deploy oder der Abschlussbericht.

1. Starte `utils:film-agent` im Hintergrund mit Ordner, Arbeit und einem Satz
   dazu, was seit dem letzten Lauf neu ist. Alles andere steht in `state.json`.
2. **Handy-Aufnahmen der Person:** Push-Nachrichten und Ansichten auf ihrem
   Handy filmt die Person selbst. Bevor eine Meilenstein-Nachricht an sie
   geht, schickst du zuerst eine kurze Vorwarnung („Gleich kommt eine Meldung:
   Bildschirmaufnahme starten“). Die eigentliche Nachricht folgt etwa drei
   Minuten später.

## Was der Skill nicht tut

- **Kein Schnitt.** Es entstehen keine fertigen Filme, nur Clips mit
  Begleitzetteln und eine Schnittliste.
- **Keine Änderung an der Arbeit.** Der Agent liest und filmt. Er committet
  nicht und startet oder stoppt nichts außer seinen eigenen Aufnahme-Browsern.
- **Keine Geheimnisse.** Passwörter, Tokens, Adressen und Konfigurationswerte
  kommen nie ins Bild, auch nicht in `AGENT.md`.
