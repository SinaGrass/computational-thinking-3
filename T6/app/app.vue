<script setup>
import { lonZuX, latZuY, zoomeAusschnitt } from './lib/projektion.js';
import orte from './orte.json';


const AUSSCHNITT = { west: -180, ost: 180, nord: 90, sued: -90 };
const ZOOMPUNKT = { lat: 48.8, lon: 9.79 }; // Schwäbisch Gmünd

const breite = ref(1400);
const hoehe = computed(() => breite.value / 2);

const zoom = ref(0);

// Abgeleitet: ändert sich zoom, rechnet Vue den Ausschnitt neu.
const ausschnitt = computed(() =>
  zoomeAusschnitt(AUSSCHNITT, ZOOMPUNKT, 2 ** zoom.value)
);

// Pro Ort die Bildschirmposition. orte selbst bleibt unverändert.
const punkte = computed(() =>
  orte.map((ort) => ({
    id: ort.id,
    name: ort.name,
    x: lonZuX(ort.lon, breite.value, ausschnitt.value),
    y: latZuY(ort.lat, hoehe.value, ausschnitt.value),
  }))
);

</script>

<template>
  <div>
    <h1>Kartenwerkzeug</h1>

    <label>
      Breite
      <input type="range" id="breite" min="200" max="1400" v-model.number="breite" />
    </label>



    <label>
      Zoom
      <input type="range" id="zoom" min="0" max="7" step="0.01" v-model.number="zoom" />
    </label>

    <label>
      Umkreis
      <input type="range" id="radius" min="0" max="20000" step="1" value="20000" />
      <span id="radiusWert">20000 km</span>
    </label>
<div>
  <svg xmlns="http://www.w3.org/2000/svg" :width="breite" :height="hoehe">
    <rect :width="breite" :height="hoehe" fill="#aaaaaa"
    stroke="#777777" />
    <g v-for="punkt in punkte" :key="punkt.id">
      <circle :cx="punkt.x" :cy="punkt.y" r="4" fill="#c0392b" />
      <text :x="punkt.x + 8" :y="punkt.y + 4">{{ punkt.name }}</text>
    </g>
  </svg>
</div>

  </div>
</template>
