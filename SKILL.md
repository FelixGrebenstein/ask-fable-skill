---
name: ask-fable
description: Holt mitten in der Arbeit Rat von Claude Fable 5.2 über die Anthropic-API, als zweites, stärkeres Modell. Verwenden, wenn der Nutzer „ask Fable“, „frag Fable“, „hol dir Rat“, „zweite Meinung“ oder Ähnliches sagt. Von dir aus verwenden vor einer weitreichenden Entscheidung (Architektur, Plan für einen größeren Umbau, schwer umkehrbarer Schritt), wenn du nach zwei ernsthaften Versuchen an derselben Stelle festhängst, und bevor du eine heikle Lösung als fertig meldest. Nicht für Fragen, die du selbst sicher beantworten kannst, und nicht in Sessions, die selbst auf Fable laufen.
---

# Ask Fable

`scripts/ask_fable.py` im Skill-Ordner schickt eine Frage samt Kontext an Claude Fable 5.2 und gibt dessen Rat aus. Das ist ein Ersatz für den eingebauten Advisor von Claude Code: Die Session läuft auf einem anderen Modell, meist Opus, und holt sich bei Bedarf Rat vom stärkeren Modell.

Zwei Dinge unterscheiden das vom eingebauten Advisor:

- **Fable sieht nur, was du schickst.** Kein Verlauf, kein Zugriff auf Dateien oder Werkzeuge. Was nicht in der Frage oder den Anhängen steht, weiß es nicht.
- **Abgerechnet wird über die API**, auf das Claude-Console-Konto, mit dem die Anthropic-CLI `ant` angemeldet ist, nicht über die Session. Eine Frage kostet meist wenige Cent bis einige zehn Cent; die Fußzeile der Antwort nennt Tokens und Betrag.

## Ablauf

1. Schreib die Frage als Textdatei ins Scratchpad der Session. Fable muss daraus allein urteilen können, also gehört hinein:
   - worum es geht und was der Nutzer dazu vorgegeben hat,
   - der Stand: was du weißt, was du schon versucht hast, Fehlermeldungen im Wortlaut,
   - die eigentliche Frage, die Wege, die du siehst, und wozu du selbst neigst.

   Maßgeblichen Code tippst du nicht ab, sondern hängst die Dateien an.

2. Ruf das Skript auf. Der Skill-Ordner steht beim Laden oben als „Base directory for this skill“.

   ```
   python "<Skill-Ordner>/scripts/ask_fable.py" --question-file "<Frage-Datei>" --file "<Pfad>" --file "<Pfad>"
   ```

   - `--file` hängt eine Textdatei an und kann mehrfach stehen. Nur anhängen, was zur Frage gehört.
   - `--effort` steuert die Gründlichkeit (Standard `high`; `xhigh` nur für wirklich harte Fragen, `medium` für einfache).
   - Die Antwort kann ein paar Minuten dauern. Gib dem Aufruf entsprechend Zeit.
   - Ist die Anfrage größer als 300.000 Zeichen, bricht das Skript ab, statt zu kürzen. Dann weniger anhängen.

3. Lies den Rat und prüf ihn gegen das, was du im Code siehst. Fable kennt nur deine Zusammenfassung; widerspricht sein Rat einer Tatsache, die du geprüft hast, dann gilt die Tatsache. Für eine Rückfrage startest du einen neuen Aufruf und gibst den Kontext erneut mit, denn jeder Aufruf steht für sich.

4. Sag dem Nutzer in ein, zwei Sätzen, dass du Fable gefragt hast, was es geraten hat und ob du dem folgst.

## Was nicht hinausgeht

Zugangsdaten, Tokens und Schlüsseldateien schickst du nie mit, auch nicht als Anhang. Die Regeln des Nutzers zu Daten gelten für Fragen an Fable genauso wie für dich selbst.

## Wenn es nicht klappt

- **Anmeldung abgelaufen oder fehlt:** Das Skript nennt den Befehl `ant auth login`. Das Anmelden macht der Nutzer selbst im Browser; sag es ihm und arbeite ohne den Rat weiter.
- **Guthaben reicht nicht:** dem Nutzer Bescheid sagen.
- **Fable lehnt ab:** Die API antwortet dann mit einem Ersatzmodell; die Fußzeile nennt, welches geantwortet hat. Mit `--no-fallback` gibt es stattdessen nur die Ablehnung.
