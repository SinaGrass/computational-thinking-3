<script setup>
import { lonZuX, latZuY, zoomeAusschnitt, orteImAusschnitt } from './lib/projektion.js';
import { orteImUmkreis, nachEntfernung } from './lib/entfernung.js';
import { kreisRadius, kreisFarbe } from './lib/kreis.js';
import { platziereNamen, SCHRIFTGROESSE } from './lib/beschriftung.js';
import orte from './orte.json';


const AUSSCHNITT = { west: -180, ost: 180, nord: 90, sued: -90 };
const ZOOMPUNKT = { lat: 48.8, lon: 9.79 }; // Schwäbisch Gmünd
const ZENTRUM = ZOOMPUNKT; // Mittelpunkt für den Umkreis (Gmünd)

const breite = ref(1400);
const hoehe = computed(() => breite.value / 2);

const zoom = ref(0);

// Abgeleitet: ändert sich zoom, rechnet Vue den Ausschnitt neu.
const ausschnitt = computed(() =>
  zoomeAusschnitt(AUSSCHNITT, ZOOMPUNKT, 2 ** zoom.value)
);

// Umkreis in km. Der Slider schreibt per v-model hinein.
const radius = ref(20000);

// id des gewählten Orts, null = nichts gewählt.
const auswahl = ref(null);

// Setzt die Auswahl. Ist der Ort schon gewählt, bleibt alles gleich.
function waehle(id) {
  auswahl.value = id;
}

// Wählt den Ort. Ist er schon gewählt, wird er wieder abgewählt.
function umschalten(id) {
  if (auswahl.value === id) {
    auswahl.value = null;
  } else {
    auswahl.value = id;
  }
}

// Abgeleitet: nur die Orte, die höchstens radius km vom Zentrum entfernt sind.
const imUmkreis = computed(() => orteImUmkreis(orte, ZENTRUM, radius.value));

// Wo jeder Name steht. Map: Ort-Objekt -> Platzierung.
const beschriftungen = computed(() =>
  platziereNamen(imUmkreis.value, breite.value, hoehe.value, ausschnitt.value)
);

// Pro Ort alles, was die Karte zum Zeichnen braucht. ort ist das Original,
// damit es als Schlüssel in beschriftungen passt.
const zeichnung = computed(() =>
  imUmkreis.value.map((ort) => ({
    ort,
    x: lonZuX(ort.lon, breite.value, ausschnitt.value),
    y: latZuY(ort.lat, hoehe.value, ausschnitt.value),
    r: kreisRadius(ort),
    farbe: kreisFarbe(ort),
    b: beschriftungen.value.get(ort),
  }))
);

// Die Orte im Umkreis, der nächste zuerst. Jeder Eintrag hat ein Feld km.
const liste = computed(() => nachEntfernung(orteImAusschnitt(imUmkreis.value, ausschnitt.value), ZENTRUM));

</script>

<template>
  <div class="seite">
    <h1>Kartenwerkzeug</h1>

    <label class="regler">
      Breite
      <input type="range" id="breite" min="200" max="1400" v-model.number="breite" />
    </label>



    <label class="regler">
      Zoom
      <input type="range" id="zoom" min="0" max="7" step="0.01" v-model.number="zoom" />
    </label>

    <label class="regler">
      Umkreis
      <input type="range" id="radius" min="0" max="20000" step="1" v-model.number="radius" />
      <span id="radiusWert" class="wert">{{ radius }} km</span>
    </label>
<div>
  <svg xmlns="http://www.w3.org/2000/svg" :width="breite" :height="hoehe">
    <rect :width="breite" :height="hoehe" fill="#f4f1ea"
    stroke="#222" />
    <g v-for="z in zeichnung" :key="z.ort.id">
      <line v-if="z.b.linie" :x1="z.b.linie.x1" :y1="z.b.linie.y1" :x2="z.b.linie.x2" :y2="z.b.linie.y2" stroke="#555" stroke-width="0.8" />
      <circle :cx="z.x" :cy="z.y" :r="z.r" :fill="z.farbe"
        :stroke="z.ort.id === auswahl ? '#222' : undefined"
        :stroke-width="z.ort.id === auswahl ? 2 : undefined"
        :fill-opacity="z.ort.id === auswahl ? 1 : 0.6"
        @click="umschalten(z.ort.id)" />
      <text :x="z.b.textX" :y="z.b.textY" :text-anchor="z.b.anker" font-family="sans-serif" :font-size="SCHRIFTGROESSE" @click="umschalten(z.ort.id)">{{ z.ort.name }}</text>
    </g>
  </svg>
</div>

    <ol id="umkreisListe" class="liste">
      <li v-for="ort in liste" :key="ort.id" @click="umschalten(ort.id)" :class="{ aktiv: ort.id === auswahl }">{{ ort.name }} – {{ ort.km.toFixed(1) }} km</li>
    </ol>

  </div>
</template>

<style scoped>
circle, .liste li { cursor: pointer; }
.aktiv { font-weight: bold; color: #c0392b; }
</style>
