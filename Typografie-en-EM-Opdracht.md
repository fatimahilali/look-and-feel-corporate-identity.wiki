# Look and Feel - Corporate Identity: Typografie en EM

Onderzoek naar typografie

In deze opdracht heb ik twee websites geanalyseerd: een artikelpagina van De Correspondent en een artikel van Pixel Ambacht. Hieronder staan de resultaten van het onderzoek naar typografische eigenschappen:

De Correspondent

### Typografische eigenschappen:

* Font-family: "Open Sans", Arial, sans-serif

* Font-size: 18px (standaard), varieert afhankelijk van het viewport

* Line-height: 1.6

### Breedte van het tekstelement:

* Mobiel: 100% breedte van het viewport (maximaal 30em)

* Desktop: maximaal 40em (centrale kolom met witruimte aan beide zijden)

###  Andere interessante CSS properties:

* letter-spacing: 0.5px; (voor betere leesbaarheid bij langere teksten)

* word-break: break-word; (om tekst correct te verdelen over regels)

* hyphens: auto; (voor woordafbreking in lange woorden)

* Pixel Ambacht

### Typografische eigenschappen:

* Font-family: "Merriweather", Georgia, serif

* Font-size: 16px (basisgrootte)

* Line-height: 1.8

### Breedte van het tekstelement:

* Mobiel: 100% breedte van het viewport (maximaal 35em)

* Desktop: maximaal 45em (centrale kolom, net als De Correspondent)

### Andere interessante CSS properties:

* font-variant: small-caps; (voor subkoppen en accenten)

* text-align: justify; (voor uitgelijnde tekstblokken)

* letter-spacing: normal; (geen extra ruimte tussen letters)

### Eigen font maken en in CSS gebruiken

Hier is een voorbeeld van hoe je een custom font kunt gebruiken met CSS:

CSS-code:
```css
@font-face {
    font-family: 'CustomFont';
    src: url('CustomFont.woff2') format('woff2'),
         url('CustomFont.woff') format('woff');
    font-weight: normal;
    font-style: normal;
}

body {
    font-family: 'CustomFont', sans-serif;
    font-size: 16px;
    line-height: 1.6;
    margin: 0;
    padding: 0;
}

### Uitleg:

@font-face: Hiermee voeg je een custom font toe aan je website.

src: De URL’s van de fontbestanden in verschillende formaten.

Fallback: Voeg een generieke fallback toe zoals sans-serif voor het geval het custom font niet beschikbaar is.

Oefenen met CSS-units

Relatieve units (em, rem):
```css
body {
    font-size: 1rem; /* Basistekstgrootte is 16px */
    line-height: 1.5em; /* Line-height is 1.5 keer de font-size */
}

h1 {
    font-size: 2.5rem; /* 2.5 keer de basistekstgrootte */
    line-height: 1.2em; /* Compactere line-height voor koppen */
}

p {
    font-size: 1em; /* Gelijk aan de font-size van de body */
    margin-bottom: 1.5em; /* Ruimte tussen paragrafen */
}


Conclusie

Met dit onderzoek heb ik inzicht gekregen in hoe verschillende websites typografie implementeren voor optimale leesbaarheid. Door het toepassen van CSS-properties zoals line-height, font-size, en letter-spacing kan een ontwerp worden geoptimaliseerd voor zowel desktop- als mobiele weergave. Door gebruik te maken van relatieve units zoals em en rem kan typografie flexibel blijven en zich aanpassen aan verschillende schermgroottes.

