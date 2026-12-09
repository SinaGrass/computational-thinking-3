# PROMPT.md – T6

## Prompt 1: Karte nach Nuxt (Schritt 1)
Wir setzen unser Kartentool aus T5 in Nuxt um, in kleinen Schritten. Das hier ist nur Schritt 1. Beachte die Regeln aus der CLAUDE.md.

Lies zuerst:
- T6/app/app.vue
- T6/app/lib/projektion.js
- T6/app/orte.json
- T6/nuxt.config.ts

Ausgangslage:
- app.vue hat bisher nur den Breite-Slider (v-model) und ein leeres SVG. Zoom- und Umkreis-Slider sind nur Attrappen ohne Funktion.
- Die Dateien in app/lib/ sind unsere Module aus T5 (reine Funktionen, kein DOM). Sie bleiben, wie sie sind.
- app/lib/karte.js ist alter DOM-Code aus T5 (document.querySelector, fetch, innerHTML). Er läuft in Nuxt nicht. Nicht importieren, nicht ändern, nicht löschen.
- Prüfe in nuxt.config.ts, ob ssr: false gesetzt ist, und sag mir das Ergebnis. Ändere die Datei nicht ohne Rückfrage.

Ziel von Schritt 1:
Die Karte in app.vue zeigt die Orte aus orte.json als Kreise, und Breite und Zoom steuern sie live.

Zustand und Ableitung:
- Zustand (ref): breite (bleibt wie bisher) und zoom (neu, Slider von 0 bis 7, step 0.01, Startwert 0).
- Abgeleitet (computed): hoehe = breite / 2, ausschnitt = zoomeAusschnitt(AUSSCHNITT, ZOOMPUNKT, 2 ** zoom), und punkte, also pro Ort { id, name, x, y } über lonZuX und latZuY aus lib/projektion.js.
- AUSSCHNITT ist die ganze Welt { west: -180, ost: 180, nord: 90, sued: -90 }. ZOOMPUNKT ist Schwäbisch Gmünd { lat: 48.8, lon: 9.79 }.

Template:
- Der Zoom-Slider bekommt v-model.number="zoom".
- Das SVG zeichnet die punkte mit v-for und :key="punkt.id". Kein innerHTML.
- Jeder Punkt: ein <circle> mit festem Radius 4 und fester Farbe #c0392b, daneben der Name als <text> bei x + 8 und y + 4.
- Der Umkreis-Slider bleibt unverändert und ohne Funktion.

Fertig, wenn ich das im Browser sehe:
- Zoom 0 zeigt die ganze Welt, und Gmünd liegt bei x = (9.79 + 180) / 360 * breite.
- Beim Zoomen bleibt der Gmünd-Kreis an derselben Stelle, und andere Orte wandern aus dem Bild.
- Der Breite-Slider verändert die Kartengröße live.
- Die Browser-Konsole zeigt keinen Fehler.

Nicht in diesem Schritt: Umkreis, Liste, Auswahl, Namensplatzierung, Kreisgröße oder Farbe nach Temperatur, neue Dateien, neue Pakete.

Regeln:
1. Zeig mir zuerst einen kurzen Plan mit den Dateien, die du änderst, und den Annahmen, die du triffst. Warte auf mein OK, bevor du Code schreibst.
2. Ändere nur T6/app/app.vue.
3. Mach keine Vorarbeit für spätere Schritte.
4. orte nicht in ref oder reactive packen. Es bleibt der normale JSON-Import. Spätere Funktionen vergleichen Ort-Objekte, und Vue-Proxies würden das stören.
5. Rechnen gehört in lib/. In app.vue stehen nur Zustand und Template.
6. Keine git-Befehle (kein add, commit, push).
7. Erkläre mir am Ende in wenigen Sätzen, was du geändert hast, warum, und wie ich es teste.

## Prompt 2: Aufgabe 1 – Umkreis und Liste
Ziel: Umkreis-Slider und Liste in app/app.vue (Schritt 2).
- radius als ref, Startwert 20000 (km), per v-model.number am bestehenden Slider.
- computed imUmkreis: nachEntfernung(orteImUmkreis(orte, ZENTRUM, radius), ZENTRUM).
- Liste mit v-for unter dem Slider: Name und km, gerundet.
- Prüfwerte: radius 0 nur Gmünd, radius 50 Gmünd und Stuttgart.
- Nur app.vue ändern. Erst Plan, keine Änderung ohne Bestätigung.


## Prompt 3: Aufgabe 2 – Auswahl auf Karte und Liste
Ziel: Aufgabe 2 in app/app.vue. Ein Ort ist auswählbar und wird auf Karte und Liste hervorgehoben. Nur app.vue ändern.

Zustand:
- auswahl = ref(null), speichert die id des gewählten Orts.
- Klick auf Kreis oder Text in der Karte setzt auswahl auf die id.
- Klick auf einen Listeneintrag setzt auswahl auf die id.
- Klick auf den bereits gewählten Ort ändert nichts.

Hervorhebung:
- Karte: der gewählte Kreis bekommt stroke="#222" und stroke-width="2" und fill-opacity 1. Alle anderen bleiben wie bisher.
- Liste: der gewählte Eintrag bekommt per :class eine Klasse "aktiv", die im style scoped fett und farbig ist.
- Kreis und Listeneintrag bekommen cursor: pointer (nur im style scoped).

Nicht ändern:
- Zoom, Umkreis, Breite und Liste bleiben in ihrer Logik gleich. Zoom und Umkreis löschen die Auswahl nicht.
- Linien, Namen und Projektion bleiben unverändert.
Später geändert: Klick auf den gewählten Ort wählt ihn wieder ab (Funktion `umschalten`).

Erst Plan, dann jede Änderung einzeln bestätigen lassen.
