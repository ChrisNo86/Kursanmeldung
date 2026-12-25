# Kursanmeldung mit Warteliste

Abschlussprojekt im Modul 2 (n8n-Werkstatt) der Developer Akademie, von Christian Noack.

Ein n8n-Workflow, über den Schüler sich per Formular für Nachmittagskurse an- und abmelden. Ist ein Kurs voll, kommen sie auf eine Warteliste. Meldet sich jemand mit Platz ab, rückt der nach, der am längsten wartet. Die Lehrkraft sieht die Auslastung und die Wartelisten.

## Inhalt

| Datei | Zweck |
|---|---|
| `kursanmeldung-mit-warteliste.json` | Workflow-Export zum Importieren in n8n |
| `checkliste-kursanmeldung.md` | Ausgefüllte Checkliste mit Testbelegen und Testablauf |
| `kurse-start.csv` | Startdaten für die Tabelle `kurse` |

## Zweige

- **Anmelden:** Name, Klasse und Kursnummer eingeben. Der Workflow prüft den Kurs, die Regeln und ob es eine Doppelanmeldung ist. Danach ist der Schüler angemeldet oder auf der Warteliste.
- **Abmelden:** Name und Kursnummer eingeben. Der Eintrag wird auf abgemeldet gesetzt. Wer auf der Warteliste am längsten wartet, rückt nach. Wartet niemand, wird ein Platz frei.
- **Auswertung:** Zeigt die Kursübersicht mit Auslastung, die Wartelisten und „Meine Kurse“.
- **Kurs anlegen:** Neuer Kurs mit Passwort. Alle Eingaben werden geprüft.

Umgesetzt sind die User Stories 1–8 und die optionalen 9–11.

## Einrichtung

1. Data Table `kurse` per CSV-Import aus `kurse-start.csv` anlegen, mit diesen Typen:
   - `max_plaetze`, `belegt`, `min_klasse`, `max_klasse`: Number
   - `anmeldeschluss`: Date
   - `aktiv`: Boolean
2. Data Table `anmeldungen` von Grund auf anlegen, mit diesen Spalten:
   - `schueler`: String
   - `kurs_id`: Number
   - `status`: String
   - `klasse`: Number
   - `abgemeldet_am`: Date
3. `kursanmeldung-mit-warteliste.json` importieren und veröffentlichen.
4. Über die Formular-Adresse des Nodes „Startseite“ testen.

Das Passwort für „Kurs anlegen“ steht im Node „Passwort richtig?“.
