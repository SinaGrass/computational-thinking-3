## ENTSCHEIDUNGEN.md - T6

### Thema: Orte aus Songtexten

Idee: 

Jeder Ort kommt in einem Song vor (Chicago, Las Vegas, New York, Havanna, ...).
Warum: 

Ich höre gerne und vor allem viel Musik und achte dabei auch gern auf die Texte. 
Oft frage ich mich, warum ein Song gerade diesen Ort nennt. 
Darum habe ich Orte aus Songtexten gewählt. 
Die Karte zeigt also, wo welches Lied spielt.

Hier meine Liste:

1. Chicago: „Chicago“ (Michael Jackson)
2. Las Vegas: „Viva Las Vegas“ (Elvis Presley)
3. New York: „Empire State Of Mind“ (Jay-Z feat. Alicia Keys)
4. Havanna: "Havana" (Camila Cabello)
5. Barranquilla: "Hips Don't Lie" (Shakira)
6. Waterloo: "Waterloo" (ABBA)
7. Galway: "Galway Girl" (Ed Sheeran)
8. Paris: „Paris“ (The Chainsmokers)
9. Kilimandscharo: „Africa“ (TOTO)
10. Seoul: "Gangnam Style" (Psy)
11. Moskau: "Wind of Change" (Scorpions)


### Fragen:

1. Was ist in eurer Karte ein `ref`, was ein `computed`? Warum?

ref: breite, zoom, radius, auswahl. 
Das sind Werte, die man direkt verändert (Slider, Klick auf einen Ort). Sie sind der Zustand der Karte.

computed: hoehe, ausschnitt, imUmkreis, beschriftungen, zeichnung, liste. 
Sie werden aus den refs berechnet. 
Ich muss sie also nie selbst neu setzen, Vue aktualisiert sie automatisch, wenn sich ein ref ändert.

orte (Import aus orte.json) und AUSSCHNITT, ZOOMPUNKT, ZENTRUM ändern sich nie, deshalb sind sie weder ref noch computed.

Warum: Wenn ich einen Wert aus anderen ausrechnen kann, soll er kein eigener Zustand sein. Sonst müsste ich ihn überall von Hand mitändern und könnte es vergessen.


2. Was ist euch unklar geblieben?

Mir fehlt noch der Überblick, wie alles zusammenhängt.
Ich habe es bisher meistens so gelöst, dass ich jeden Schritt den ich machen wollte Schritt für Schritt ausprobiert habe, bis es klappte.