# Analyseren
Cathelijne heeft de leertaak geforkt en Celine toegevoegd. We hebben samen de instructies gelezen en stap voor stap gevolgd. We hebben vervolgens samen een teamcanvas ingevuld: 

![SmartSelect_20230417_123407_Notewise](https://user-images.githubusercontent.com/112859814/236464291-ebb5d167-1f4e-4c67-86e5-5233c61b83f6.jpg)<br>

Daarna hebben we samen deze afspraken gemaakt:

- Afmelden bij afwezigheid
- Per onderdeel committen
- Aangeven wanneer je pusht
- Werken met partials
- Begin ma, wo, vr to-do bespreken
- Als je iets nieuws probeert, maak je een branch

We hebben een [projectboard](https://github.com/users/CathelijneVisser/projects/2/views/1) gemaakt met alles wat we moeten doen. We hebben er issues van gemaakt en labels toegevoegd. Dit hebben we gedaan door middel van de MoSCoW methode. Ook hebben we onze namen aan de issues toegevoegd en stand ups geplanned. We hebben gekeken naar welke user story's er zijn en welke bij dit project horen. Daar kwamen nog wat issues uit die we aan het projectboard hebben toegevoegd. 

# Ontwerpen
We hebben verschillende schetsen in de ontwerpfase gemaakt.

## Search pagina
Als eerste hebben we een breakdownschets van de 'search' pagina gemaakt. We hadden al een voorbeeld van wat we moesten namaken, dus daarom hebben we daar overheen de breakdownschets gemaakt. We hebben hierbij ook ingezoomd op hoe een smartzone tegel opgebouwd moet worden.

<img src="https://user-images.githubusercontent.com/112859814/233027498-768b02b1-6390-4dd5-8486-6c4910115ced.jpg" alt="" height=400px><br>

## Book pagina
Ondertussen was er ook een tweede pagina bijgekomen om te kunnen reserveren. Hier was nog geen ontwerp voor. We hebben besloten de lijst met smartzones in beeld te laten staan, aangezien dit een groot onderdeel van het bedrijf is. Op de plaats van de kaart komt nu een formulier waar gebruikers hun gegevens kunnen achterlaten. Ook hebben we hier meteen een breakdownschets van gemaakt.

<img src="https://user-images.githubusercontent.com/112859814/233027592-26333831-5cf8-48b6-afdb-37b3002de51d.jpg" alt="" width=700px><br>

## Sitemap
Om overzicht te krijgen van onze website, hebben we een sitemap gemaakt.

<img src="https://user-images.githubusercontent.com/112859814/233027687-e587e1a9-975c-47f9-b372-cb61ca384d11.jpg" alt="" width=200px><br>

## Sitemap 2.0
Na een tip van de docenten hebben we een uitgebreidere sitemap gemaakt van de complete website op een whiteboard. Hier staan dus ook pagina's in die (nog) niet gemaakt zijn.

<img src="https://github.com/CathelijneVisser/performance-matters-optimized-website/assets/112859814/5f6c384e-6445-4341-a98a-14957be62900" alt="" width=700px><br>

# Bouwen
Sommige onderdelen hebben we samen gemaakt, andere hebben we individueel gemaakt. 

## Refactoren
_Dit stuk hebben wij samen gedaan:_

Aangezien wij van onze opdrachtgever een design moesten namaken, had het geen zin om weer helemaal opnieuw te beginnen met bouwen. We hadden beide al code die op dit design was gemaakt. We hebben de beste onderdelen van onze code samengevoegd in de nieuwe repo. Vervolgens hebben we een grondige refactor gedaan door alle documenten. Vanuit deze code zijn we verder gaan bouwen.

## Meer info
_Dit stuk heeft Celine gedaan:_

Om meer informatie over een smartzone te laten zien, hebben we gekozen voor een uitschuifbaar deel. Eerst heb ik een `<article>` gemaakt met alle informatie uit de api erin.

``` ejs
<article id="<%= smartzone.id %>" class="more-info">
    <p><span>Size:</span> <%= smartzone.size %> parking spot</p>
    <p><span>Utilization:</span> <%= smartzone.utilization %></p>
    <p><span>Description:</span> <%- smartzone.description.html %></p>
</article>
```

Vervolgens heb ik een icoontje toegevoegd aan de tegel om de extra informatie te kunnen togglen. Deze is gepositioneerd met `position: absolute` op de button en `position: relative` op de tegel.

``` ejs
<button class="info-icon" data-szId="<%= smartzone.id %>" aria-label="More information">
    <svg width="25" height="25" viewBox="0 0 21 21" fill="#fff" xmlns="http://www.w3.org/2000/svg">
        <path d="m8.92 8.6.05-.02a.98.98 0 0 1 1.14.13c.15.13.27.32.34.52.06.21.07.44.02.65l-1 4.33c-.05.21-.04.44.03.64.06.21.18.4.34.53a.98.98 0 0 0 1.13.13l.06-.03M9.97 5.61h.01v0h0v0ZM20 10.5a9.5 9.5 0 1 1-19 0 9.5 9.5 0 0 1 19 0Z" stroke="#656672" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>
</button>
```

De laatste stap was het werkend maken van de button. Ik moest een forEach functie gebruiken en data toevoegen aan de buttons van de smartzones zodat de button zou werken voor de betreffende tegel.

``` js
const infoIcons = document.querySelectorAll(".info-icon")

infoIcons.forEach(infoIcon => {
    infoIcon.addEventListener("click", (event) => {
        const moreInfoText = document.getElementById(infoIcon.dataset.szid);

        moreInfoText.classList.toggle("show-more-info")
    })
})
```

## Kaart
_Dit stuk heeft Cathelijne gedaan:_

Ik heb eerst gekeken naar welke opties er waren om een kaart in de website te zetten. Er waren 2 opties die veel gebruikt worden, dat zijn Iframes via Google Maps en de javascript library Leaflet. Bij iframes waren er heel veel afleidende namen van allemaal dingen in de buurt, zoals winkels, scholen, dierentuinen en dergelijke. Dus hebben we gezamenlijk voor Leaflet gekozen. Ik heb met behulp van dit [voorbeeld](https://leafletjs.com/examples/quick-start/) de kaart zelf gemaakt. Ik gebruik het mapping platform [maptiller](https://api.maptiler.com/maps/streets-v2/256/{z}/{x}/{y}.png?key=6ws7wF90PofV2LnNfOXL).

``` js
var map = L.map('map').setView([52.2129919, 5.2793703], 7)

L.tileLayer('https://api.maptiler.com/maps/streets-v2/256/{z}/{x}/{y}.png?key=6ws7wF90PofV2LnNfOXL', {
    maxZoom: 19,
    attribution: '<a href="https://www.maptiler.com/copyright/" target="_blank">&copy; MapTiler</a> <a href="https://www.openstreetmap.org/copyright" target="_blank">&copy; OpenStreetMap contributors</a>',
}).addTo(map)
```

Daarna heb ik er markers in gezet met de hulp van dit [voorbeeld](https://leafletjs.com/examples/custom-icons/). Hierdoor staan er 5 markers in de kaart.

``` js
var WicherGroot = L.marker([51.915775, 4.477979])
var WafaGroot = L.marker([51.9200524, 4.4660027])
var KarelGroot = L.marker([52.3653432, 4.864459999999999])
var AhmedGroot = L.marker([51.91511389999999, 4.3975444])
var ManonGroot = L.marker([51.9147605, 4.398279])

var markersGroot = L.layerGroup([WicherGroot, WafaGroot, KarelGroot, AhmedGroot, ManonGroot]).addTo(map)
```

Ik heb ook geprobeerd om er twee verschillende markers in te zetten. De opdrachtgever wil graag een marker die over de hele parkeerplaats heen valt (als een rechthoek), dus die had ik gemaakt. Echter zijn die heel erg klein op de uitgezoomde kaart, dus had ik geprobeerd om een grote (standaard) marker op uitgezoomd level te gebruiken en dan als je inzoomt komt de kleinere marker. Dit is nog niet gelukt.

## Performance
_Dit stuk heeft Celine gedaan:_

Om de performance zo goed mogelijk te maken, heb ik een aantal zaken toegevoegd aan de code.
* De svg's zijn door [SVGOMG](https://svgomg.net/) gehaald om ze kleiner te maken
* Er wordt een webp afbeelding aangeboden indien de browser deze vorm support
* Afbeeldingen hebben in de html een `width` en `height` attribuut.
``` html
<picture>
    <source srcset="assets/img/logo-purple.webp" type="image/webp">
    <img src="assets/img/logo-purple.png" alt="" width="80px" height="37.6px" class="logo">
</picture>
```

# Integreren
We hebben samen in de ‘main’ gewerkt voor kleine dingetjes, daar hebben we opgelet om niet in dezelfde bestandjes te werken.  We hebben elke keer gepulled voordat we zelf pushen. 

Voor grote nieuwe stukken hebben we een branch aangemaakt. Daar zijn we in gaan werken. Die hebben we, toen we klaar waren, terug naar de main gemerged. We hebben via Github een pull-request gemaakt. Die hebben we met Github desktop geopend in VSC zodat we de merge conflicten konden oplossen. Daarna hebben we op Github de merge gedaan.  

We hebben de website live gezet via cyclic. 

# Testen
Naast het continu testen van de code die we schrijven, hebben we onze website op verschillende onderdelen nog getest.

## Accessibility
We hebben de toegankelijkheid getest met behulp van lighthouse in Google Chrome. De eerste keer was de score niet optimaal:

<img src="https://github.com/CathelijneVisser/performance-matters-optimized-website/assets/112859814/8b5510fb-6eef-42e3-8282-2b7928c34719" alt="" width="300px"><br>

Dit komt doordat de buttons met de icoontjes geen `aria-label` hadden. Hierdoor is het voor een screenreader niet duidelijk waar de button voor is. In de code hebben we dit toegevoegd en vervolgens was de score 100.

<img src="https://github.com/CathelijneVisser/performance-matters-optimized-website/assets/112859814/d73c2abd-32f2-4b2d-8530-f30d8b58515d" alt="" width="300px"><br>

## Performance
We hebben via PageSpeed Insights een performance test gedaan. De eerste keer waren dit de resultaten:

<img src="https://github.com/CathelijneVisser/performance-matters-optimized-website/assets/112859814/378dac13-084e-487b-a9b7-9d3ad6ed397f" alt="" width="400px"><br>
<img src="https://github.com/CathelijneVisser/performance-matters-optimized-website/assets/112859814/e917d2b8-9407-4505-be38-ef70dbd4724b" alt="" width="400px"><br>

We hebben aanpassingen gedaan op de volgende onderdelen:
* `width` en `height` bij afbeeldingen specifieke grootte geven
* `font-display: swap` bij de fonts gezet
* Aan de link naar het JS document `async` toegevoegd
* Aan de link naar het CSS document `disable` en `media="screen"` toegevoegd

Hierna was onze score 100:

<img src="https://github.com/CathelijneVisser/performance-matters-optimized-website/assets/112859814/7a962c25-8844-457a-b4c3-9ddab02e5d93" alt="" width="400px"><br>