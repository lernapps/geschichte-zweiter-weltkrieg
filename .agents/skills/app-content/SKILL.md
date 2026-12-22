---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer „Der Zweite Weltkrieg“ (Strang `geschichte/nationalsozialismus`), Repo `geschichte-zweiter-weltkrieg`. Deutsch und Englisch, beide vollständig. Regeln des Epics: `konzepte/epic/regeln.md` im Branch `vorgaben` (Nachtrag 5 gilt für alles, was Gewalt und Täter betrifft, Nachtrag 6 für die Sprache).

## Curriculum

Orientierung: Lernlandkarte Geschichte (https://lernapps.net/apps/map/geschichte.json) und die Lehrpläne HE, BY, NW laut `.vibe/research-geschichte.md` in lernapps/apps. Keine Klassenstufe in Texten, Titeln, README oder Katalog.

## Competencies

Kapitel 1 `weg-in-den-krieg` („Weg in den Krieg und Weltkrieg“): `weg-in-den-krieg` (Seiten `bis-1939`, `muenchen`), `zweiter-weltkrieg` (`krieg-in-europa`, `wende-und-heimat`), `krieg-im-pazifik` (`pazifik`). Eine Wiederholungsseite `recap` zu `ns-ideologie` und `neuordnung-europas-1919`.
Kapitel 2 `vernichtungskrieg-und-kriegsende`: `vernichtungskrieg` (`vernichtungskrieg`), `kriegsende-1945` (`kriegsende`, `achter-mai`), `flucht-und-vertreibung` (`flucht-und-vertreibung`).

## Content structure

Eine Seite: Abschnitte `einstieg` (Ziel, Karte oder Quelle), `quelle` oder `erklaerung`, `uebung` (mindestens vier Übungen verschiedener Art). Die erste Seite jedes Kapitels beginnt mit `ZeitstrahlAnzeige` (davor ein Satz, welche Frage er beantwortet; `texte.ausschnitt` setzen). Kapitel 2 beginnt mit einem Hinweis in einem Satz, dass es um Gewalt und Mord geht. Möglichst höchstens 350 Wörter Lesetext je Seite; Verständlichkeit geht vor (Nachtrag 6), mehrere Seiten liegen darüber. Jedes Kapitel endet mit einer offenen Aufgabe (Lage und Gründe; was sich von außen hätte ändern müssen, bezogen auf Staaten, Bündnisse, Entscheidungen) mit Musterantwort.

## Terminology

Sprache nach Wolf Schneider: ein Gedanke je Absatz, Zusammenhänge und Motive ausschreiben, vor Karte, Tabelle und Zeitstrahl ein Fragesatz, „Darstellung“ nur neben einer Quelle. Motive von Tätern und Soldaten nie entschuldigend. „Deutschland“ (einmal erklärt, in `bis-1939`: damals „Deutsches Reich“), „Wehrmacht“, „Rote Armee“, „die Alliierten“.

„Du“ (Deutsch) und „you“ (Englisch). Täterwörter („Lebensraum“, „Blitzkrieg“, „Volksgemeinschaft“) stehen in Anführungszeichen und werden erklärt. NS-Symbole erscheinen nie in eigenen Grafiken. Glossar: `definition`-Blöcke, je Begriff nur einmal (die Seite, die ihn zuerst erklärt). „Vertreibung“ und „Flucht“ werden unterschieden, Leid und Schuld nicht gegeneinander aufgerechnet.

## Exercise patterns

Eine Übung (auch jede falsche Option und jeder Ablenker) zielt nur auf etwas, das die Seite oder eine frühere vorher erklärt hat. „Beleg“ ist in `muenchen` erklärt.

- Quelle einordnen: `quote` mit Quellenkärtchen (`table`, `rowHeaders`) + `single-choice`.
- Chronologie: `ordering` ohne Zahl in den Optionen, Jahre in `explanation`.
- Sichten: `matching` (Sicht ↔ Aussage).
- Urteil: `multiple-choice` (Belege) und `single-choice` (Urteilsart).
- Karte: Frage bringt den Stand als Text mit (die Komponente ist kein Material).
- Verboten (Nachtrag 3 und 5): triviale Übungen, Rollenspiel als Opfer oder Täter, Spielelemente, Witz.

## Figures

Bilder liegen in `src/images/`, ihr Nachweis (Urheber, Lizenz, Quelle) steht im `figure`-Block. Fehlt ein freies Original, beschreibt der Text das Werk und nennt, wo man es sieht (so beim Foto des Münchner Abkommens).

- `ZeitstrahlAnzeige` (G-01, Kopie aus `vorgaben`, mit `zs-name-rechts`). Einführung: `bis-1939` (kleine Szene: was man sieht). Bedienung: keine, nur Anzeige; spätere Seiten nennen nur die Suchaufgabe. Begriffe: „Zeitstrahl“ (nicht „Zeitleiste“), „Ausschnitt“, „Epochen“. Beschriftungen: „Maßstab: großer Zeitstrahl“, „Eingetragen:“, „Davor schon eingetragen:“ (`texte` auf jeder Seite wortgleich).
- `KarteAnzeige` (G-02). Einführung: `bis-1939` (Knöpfe, Satz, Liste, Farben und Muster, „neu“). Bedienung: Knopf je Stand (Pfeiltasten gehen auch); mit nur einem Stand keine Knöpfe und kein „neu“ (`kriegsende`: zwei Karten zum Vergleichen, weil sonst alles „neu“ wäre). Begriffe: „Karte“, „Stand“ (en „stage“), „neu“; nicht „Etappe“. Beschriftungen: `texte` auf jeder Seite wortgleich, `neuLegende: neu` / `new` (steht in Klammern in der Liste). Spätere Seiten nennen nur die Aufgabe und erklären höchstens eine neue Farbe. Ein Stand zeigt nur Gebiete, die zu seinem Zeitpunkt passen und die die Seite braucht.
- Quellenkärtchen (`table`, `rowHeaders`). Einführung: `bis-1939`. Bedienung: keine. Zeilen: „Was?“, „Wer?“, „Wann?“, „Für wen?“, „Warum?“, „Überrest oder Tradition?“.
- Beide Anzeigen nur zum Ansehen. Gebiete der Karte in `src/data/ww2-gebiete.yaml` (Längen- und Breitengrad in Plattkarte, x = (Länge + 11) · 19,6, y = (60 − Breite) · 29), Grundkarte `src/data/europa-grundkarte.yaml`.
- Muster der Karte: 1 Deutsches Reich und Annexionen (blau gestreift), 2 von Deutschland besetzt oder beherrscht (rot kariert), 3 abhängig oder verbündet (grün gepunktet), 4 sowjetisch besetzt 1939, ab 1945 polnisch oder sowjetisch verwaltet (violett gestreift), 5 Flucht- und Vertreibungswege (orange, Band, `meer: true`), 6 Deutschland 1945, besetzt (türkis gestreift).
- Originalbilder aus `nachweis.yaml` der Bilder-Session mit `source`, `author`, `licence`. Keine Fotos von Toten, Gewalt oder erniedrigten Menschen.

## Sources

Zeugnisse nur im Wortlaut aus veröffentlichten Quellen mit Nachweis; sonst Beschreibung. Zahlen mit Quelle und Spanne (Tote des Krieges, sowjetische Kriegsgefangene, Flüchtlinge und Vertriebene). Leugner werden nicht zitiert. Der Holocaust steht in der App „Ausgrenzung, Verfolgung und Holocaust“ (https://lernapps.net/geschichte-holocaust/).

## Adding a chapter or round

1. Seite als YAML im Kapitelordner anlegen, in `pages` von `chapter.yaml` eintragen.
2. Kompetenz aus der Lernlandkarte, `competencies` setzen.
3. Karte: Gebiet in `ww2-gebiete.yaml`, Stand in `staende` der Seite.
4. Deutsch und Englisch, Übungen nach den Mustern.
5. 1 bis 3 ihrer Übungen in `selfAssessment` aufnehmen, wie Skill `lernapps-explainer-self-assessment` sagt (nur Übungen, die ohne die Seite verständlich sind, also keine Karte im Text der Frage).
6. `npx --no -- lernapps check`, Commit.

## Rules learned from mistakes

- Plan-Datei nie von Hand ändern; Aufgaben nur mit `lernapps plan` (sonst lehnt der Hook den Commit ab).
