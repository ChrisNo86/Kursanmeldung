# Checkliste: Kursanmeldung mit Warteliste

Workflow-Datei: `kursanmeldung-mit-warteliste.json`. Alle Testfälle wurden über die Formular-Adresse ausgelöst, mit erfundenen Namen (Cem, Lea, Mika, Nora, Paul, Otto).

## Allgemein

### Läuft der Workflow?
- [x] Der Workflow ist veröffentlicht.
- [x] Jeder Zweig wurde über die Formular-Adresse von außen ausgelöst, nicht über den Knopf im Editor.
- [x] In keiner Ausführung ist ein Node rot.
- [x] Jeder Weg endet auf einer Abschlussseite. Fehlerseiten haben einen Titel, der sagt, was nicht geklappt hat, und darunter einen Satz, der sagt, warum. Insgesamt gibt es 18 Abschlussseiten.

### Lesbarkeit
- [x] Jeder Node heißt nach dem, was er tut, zum Beispiel „Kurs suchen“, „Platz frei?“, „Nachrücker anmelden“ oder „Belegte Plätze verringern“.
- [x] Jeder Zweig hat eine Notiz mit einem Satz dazu, was er macht. Das gilt für Anmelden, Abmelden, Auswertung und Kurs anlegen.
- [x] Jeder Code-Node hat genau eine Aufgabe, und sein Name sagt welche:
  - „Aktive Anmeldungen zählen“
  - „Wartelistenplatz berechnen“
  - „Auslastung berechnen“
  - „Wartelisten ordnen“
  - „Meine Kurse auflisten“
  - „Kurseingaben prüfen“

### Daten
- [x] Die Tabellen heißen `kurse` und `anmeldungen`. In jedem Data-Table-Node sind sie über den Namen gewählt („By Name“), nicht aus der Liste.
- [x] `kurs_id`, `max_plaetze` und `belegt` sind Zahlen (Number).
- [x] Kursives Null gibt es nur in `abgemeldet_am`, und nur bis zur Abmeldung. Danach steht dort ein Datum. `klasse` ist immer gefüllt, weil die Anmeldeseite danach fragt (US10).
- [x] In den Testfällen stehen nur erfundene Namen.

### Abgabe
- [x] Der Workflow liegt als Export-Datei bei.
- [x] `belegt` wurde nach den Testfällen je Kurs von Hand nachgezählt:

| Kurs | belegt | Zeilen mit „angemeldet“ |
|---|---|---|
| 1 Robotik | 2 | 2 (Lea, Mika) |
| 2 Theater | 2 | 2 (Mika, Lea) |
| 3 Schach | 0 | 0 |
| 4 Kochen (über US9 angelegt) | 1 | 1 (Paul) |

## User Stories

### US1 Anmelden
- [x] In `anmeldungen` steht eine neue Zeile mit Status `angemeldet`, und `belegt` des Kurses ist um 1 gestiegen. Getestet mit Cem und Lea in Robotik: `belegt` stieg von 0 über 1 auf 2.
- [x] Die Abschlussseite nennt den Namen des Kurses: „Du bist für den Kurs Robotik angemeldet.“
- [x] Bei Kursnummer 99 erscheint die Fehlerseite „Anmeldung nicht möglich“ mit „Diesen Kurs gibt es nicht.“ Beide Tabellen bleiben unverändert.

### US2 Warteliste
- [x] Es gibt eine neue Zeile mit Status `warteliste`, und `belegt` bleibt bei 2.
- [x] Mika liest „Platz 1“, Nora liest „Platz 2“.

### US3 Keine Doppelanmeldung
- [x] Abgelehnt wird, wer im Kurs angemeldet ist (Cem), und auch, wer auf der Warteliste steht (Mika).
- [x] Nach der Ablehnung gibt es keine neue Zeile, und `belegt` bleibt gleich.
- [x] Wer sich vorher abgemeldet hat, kann sich wieder anmelden: Lea meldete sich in Theater ab und wieder an und landete auf der normalen Seite „Angemeldet“.

### US4 Abmelden
- [x] Die Zeile bekommt den Status `abgemeldet` und das Datum in `abgemeldet_am`. Sie wird nicht gelöscht.
- [x] Die Fehlerseite „Nichts gefunden“ erscheint bei einem unbekannten Namen (Otto) und bei einer zweiten Abmeldung (Cem). In beiden Fällen ändert sich nichts.

### US5 Nachrücken
- [x] Der Nachrücker kommt aus demselben Kurs. Der Node filtert nach der `kurs_id` der abgemeldeten Zeile.
- [x] Bei zwei Wartenden rückt der nach, der zuerst kam. Der Node sortiert nach `createdAt` aufsteigend, Limit 1: Mika rückte vor Nora nach.
- [x] Die Zeile des Nachrückers bekommt den Status `angemeldet`.
- [x] `belegt` bleibt gleich, nämlich 2 vorher und 2 nachher.
- [x] Die Abschlussseite nennt den Nachrücker: „Du bist abgemeldet. Mika ist für dich nachgerückt.“

### US6 Platz bleibt frei
- [x] Ist die Warteliste leer, sinkt `belegt` um 1. Getestet mit Lea in Theater: 2 → 1, Seite „Du bist abgemeldet. Dein Platz ist jetzt frei.“
- [x] Meldet sich jemand von der Warteliste ab, rückt niemand nach, und `belegt` bleibt gleich. Getestet mit Nora: Seite „Du wurdest von der Warteliste entfernt.“
- [x] Beide Fälle haben ihre eigene Abschlussseite.

### US7 Kursübersicht
- [x] Jeder Kurs steht mit seinem Namen in der Ausgabe, und die Zahlen stimmen mit der Tabelle, zum Beispiel „Robotik: 2/2 (100 %)“ und „Theater: 2/12 (17 %)“.
- [x] Ein Kurs ohne Anmeldungen steht mit 0 % in der Liste: „Schach: 0/6 (0 %)“.

### US8 Wartelisten
- [x] Die Wartenden stehen je Kurs in der Reihenfolge, in der sie kamen: „Robotik: 1. Mika, 2. Nora“.
- [x] Wer oben steht, rückt nach. Gegengeprüft mit US5: Mika stand oben und rückte nach, danach stand „Robotik: 1. Nora“ auf der Liste.
- [x] Sind alle Wartelisten leer, steht dort „Alle Wartelisten sind leer.“

### US9 Kurs anlegen (optional)
- [x] Ohne das richtige Passwort wird nichts angelegt. Die Seite zeigt „Kein Zugriff“ mit „Das Passwort ist falsch.“
- [x] Sind mehrere Eingaben falsch, nennt die Fehlerseite alle Fehler, jeden als eigenen Satz. Getestet mit Plätze 0, Klasse 9 bis 5 und einem Datum in der Vergangenheit.
- [x] Ein neuer Kurs startet mit `belegt` 0, und die Abschlussseite nennt ihn mit seiner Nummer: „Der Kurs Kochen ist angelegt und hat die Kursnummer 4.“

### US10 Regeln (optional)
- [x] Wer nicht in die Klassenstufe passt, wird abgelehnt, und die Seite nennt die Klassenstufen des Kurses: „Der Kurs ist nur für Klasse 5 bis 8.“
- [x] Nach dem Anmeldeschluss ist keine Anmeldung mehr möglich. Der letzte Tag zählt noch mit.
- [x] Ein Kurs, der nicht aktiv ist, nimmt niemanden an.
- [x] Jeder Schüler hat höchstens zwei Kurse, und ein Platz auf der Warteliste zählt mit. Getestet mit Mika: Warteliste Robotik plus Theater, der dritte Kurs wurde abgelehnt.
- [x] Jede Ablehnung nennt ihren eigenen Grund, und nach keiner ist etwas eingetragen.

### US11 Meine Kurse (optional)
- [x] Die Ausgabe nennt jeden Kurs des Schülers mit seinem Status: „Robotik: warteliste“ und „Theater: angemeldet“.
- [x] Kurse, von denen er sich abgemeldet hat, erscheinen nicht.
- [x] Hat der Schüler keine Anmeldung, steht dort „Du bist in keinem Kurs angemeldet und stehst auf keiner Warteliste.“

## Testablauf (in dieser Reihenfolge, Startseite → Aktion → Eingaben)

1. Anmelden: Cem, Klasse 6, Kurs 1 → Angemeldet
2. Anmelden: Lea, Klasse 7, Kurs 1 → Angemeldet
3. Anmelden: Paul, Klasse 6, Kurs 99 → Anmeldung nicht möglich
4. Anmelden: Mika, Klasse 5, Kurs 1 → Warteliste, Platz 1
5. Anmelden: Nora, Klasse 8, Kurs 1 → Warteliste, Platz 2
6. Anmelden: Cem, Klasse 6, Kurs 1, und danach Mika, Klasse 5, Kurs 1 → beide Anmeldung abgelehnt
7. Anmelden: Paul, Klasse 9, Kurs 1 → „Der Kurs ist nur für Klasse 5 bis 8.“
8. Anmelden: Lea, Klasse 7, Kurs 2 → Angemeldet. Dann Lea, Klasse 7, Kurs 3 → „Du hast schon 2 Kurse …“
9. Anmelden: Mika, Klasse 5, Kurs 2 → Angemeldet. Dann Mika, Klasse 7, Kurs 3 → „Du hast schon 2 Kurse …“
10. In der Tabelle `aktiv` von Schach auf false setzen. Anmelden: Paul, Klasse 8, Kurs 3 → „Dieser Kurs ist nicht aktiv.“
11. `aktiv` wieder auf true setzen und den Anmeldeschluss von Schach auf ein vergangenes Datum setzen. Wieder Paul, Klasse 8, Kurs 3 → „Der Anmeldeschluss ist vorbei.“ Danach den Anmeldeschluss auf 2027-06-30 zurücksetzen.
12. Auswertung: Kursübersicht, dann Wartelisten. Danach Meine Kurse für Mika.
13. Abmelden: Cem, Kurs 1 → Mika ist nachgerückt. Danach Auswertung → Wartelisten zeigt „Robotik: 1. Nora“.
14. Abmelden: Cem, Kurs 1, und danach Otto, Kurs 1 → beide Nichts gefunden
15. Abmelden: Nora, Kurs 1 → von der Warteliste entfernt
16. Abmelden: Lea, Kurs 2 → Platz frei. Danach Anmelden: Lea, Klasse 7, Kurs 2 → Angemeldet
17. Auswertung: Wartelisten → alle leer. Danach Meine Kurse für Cem → keine Anmeldung
18. Kurs anlegen, drei Versuche:
    - falsches Passwort → Kein Zugriff
    - Plätze 0, Klasse 9 bis 5, ein vergangenes Datum → drei Fehler
    - Kochen, Klasse 5 bis 10, 8 Plätze, 2027-05-31 → Kursnummer 4
19. Anmelden: Paul, Klasse 8, Kurs 4 → Angemeldet. Danach nachzählen.
