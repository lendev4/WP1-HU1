# Abgabe

## 1. Eigene CSS-Selektoren
Keine. custom.scss enthält nur Bootstrap-SCSS-Variablen (Theme-Farben) und Link-Variablen in :root.
Verwendet wurde Bootstrap 6 alpha.
```sh
sass ./scss/custom.scss ./css/custom.css
```

## 2. Beispiel-Prompts

**a) Anbieterübersicht responsiv**
- Problem: Logo, Überschrift und Text brachen einzeln um.
- Prompt: Wie mache ich den Umbruch einheitlich, behalte aber auf großen Bildschirmen das gespiegelte Layout?
- Ergebnis: Gleiche Reihenfolge (Bild, Text) in allen Einträgen, `lg:flex-row-reverse` für die rechte Spalte.
- Übernommen; zusätzliche Wrapper und Klassen verworfen, um es einfach zu halten.

**b) Über uns Seite**
- Problem: Komplette Seite (Hero, Text-Bild-Abschnitte, Werte-Icons, FAQ) nach Mockup umsetzen, im Code Stil der übrigen schon umgesetzten Seiten (gleiche Konzepte, Bootstrap 6 Klassen, ...).
- Prompt: Setze die Über uns Seite nach dem Mockup um, orientiere dich dabei am Stil von index.html und den anderen bereits implementierten Seiten.
- Ergebnis: Vollständige Seite; FAQ als Bootstrap-Accordion mit `<details>` (ohne JavaScript), fehlende Icons als einfache SVGs ergänzt.
- Struktur überprüft und übernommen.

**c) Produktinfo (Produktdetail)**
- Problem: Der Warenkorb-Button sollte wie im Mockup bündig mit den Thumbnails abschließen.
- Prompt: Wie richte ich den Warenkorb-Button an der Unterkante der Thumbnails aus und setze den Preis nach unten?
- Ergebnis: Spalte mit `mt-auto`, die Buttons und Preis nach unten schiebt.
- Zunächst übernommen, später verworfen da die Bündigkeit nur bei einer Bildschirmbreite passte, bei anderen entstanden Lücken.

## 3. Verworfener KI-Vorschlag
Für die − / + Buttons der Mengenauswahl fügte die KI JavaScript (`onclick`) hinzu, obwohl nur das Layout gefragt war. Das JavaScript wurde entfernt und das Formular durch ein `div` ersetzt.
