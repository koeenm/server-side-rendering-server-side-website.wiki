# Inleiding

We gaan deze opdracht bouwen door middel van node, express en ejs.

Dit klaar zetten is even moeite en ik weet niet precies hoe dit in zijn werk gaat, dus ik wacht tot ik weer op school ben om dat uit te gaan proberen en in plaats daarvan begin ik gewoon met standaar html, css en javascript.

## Start eerste versie

### Responsive header

Ik ga bouwen aan de hand van de wireflow die we als groep hebben gemaakt:

<img height="700" alt="wireflow de hallen sprint 8 detailpagina" src="https://github.com/koeenm/server-side-rendering-server-side-website/assets/144009715/55cf825b-97b1-47a5-b632-ba66ac6335c5">

Ik gebruik dit ontwerp voor zowel de mobiele, als de desktop versie. Het enige wat (tot nu toe) echt veranderd op basis van de grootte van je scherm is hoe de header eruit ziet. Waar je op de mobiele versie een zelfgemaakt hamburger icoon zal krijgen: 

``` html
        <div class="hamburger">
            <div></div>
            <div></div>
            <div></div>
            <!-- <p>menu</p> -->
        </div>
```

Na het afmaken van de
Deze zal door middel van simpel javascript in beeld worden gebracht:

``` js
const hamburger = document.querySelector('.hamburger')
const menu = document.querySelector('.menu')

hamburger.addEventListener('click', function() {
    console.log('1')
    menu.classList.toggle("show-hamburger-menu")
})
```

De zero state:

``` css
.menu {
    transform: translateX(-100%);
    transition: 300ms ease;
```

<img src="https://github.com/koeenm/server-side-rendering-server-side-website/assets/144009715/f83f8f5c-8717-4646-92c2-db7eae58714a">


En de staat wanneer het stukje javascript is voltooid:

``` css
.show-hamburger-menu {
    transform: translateX(0);
}
```

<img src="https://github.com/koeenm/server-side-rendering-server-side-website/assets/144009715/25579462-edc5-4b7b-b6cd-51da4f8ac7ed">


Maar wanneer je de site op desktop bekijkt zal de hamburger verdwijnen en de lijst van de navigatie in de header staan:

``` css
@media (min-width: 770px) {
    .hamburger {
        display: none;
        visibility: hidden;
    }

    header {
        justify-content: space-between;
    }

    .left-header,
    .right-header {
        display: flex;
        gap: 1em;

        padding: 0;

        font-family: var(--titelfont);
    }
```

Dan komt dit er zo uit te zien:

<img src="https://github.com/koeenm/server-side-rendering-server-side-website/assets/144009715/261f06ab-8b41-4e55-8f3f-19dae00df513">

De breakpoint voor deze verandering zit op een minimale breedte van 770px.

### Initatieven tonen

Het volgende stukje van de wireflow is de 'datailpagina' van het initiatief. Hierop komt dus informatie te staan over het desbetreffende initiatief waar je op hebt geklikt. Dit kan je natuurlijk heel makkelijk met data uit een database erin zetten. Maar die heb ik op het moment nog niet dus heb ik expositie erin gezet die deze week te zien is bij de Hallen zelf.

Op mobiel ziet dit er zo uit:

<img src="https://github.com/koeenm/server-side-rendering-server-side-website/assets/144009715/94afde87-fed9-4ffd-a027-ceca815da8e4">

Hier is nog niet heel veel informatie te zien, dus denk ik erover om de benodigde extra informatie hieronder nog te zetten, of ik maak net een soort functie als het hamburger menu, waarbij ik degene die de pagina bekijkt de keuze geef extra informatie te krijgen door middel van het klikken op een knop.

Op groot scherm ziet dit er zo uit:

<img src="https://github.com/koeenm/server-side-rendering-server-side-website/assets/144009715/3fa72d00-1803-4173-9e92-a383a001cd77" width="800">

Ik wilde de tekst niet te lang naast elkaar staan, omdat het dan wel een hele opgave word om dit te moeten gaan lezen.

### Contact

Dan heb je een heel kleine sectie waarin je de contact gegevens van deze initiatief kan vinden:

<img src="https://github.com/koeenm/server-side-rendering-server-side-website/assets/144009715/0a7747b6-a8f0-4a70-872b-3c6a0a35017a">

Dit is op zowel groot als klein scherm hetzelfde.

### Gerelateerde intiatieven

Na het contact stukje is er een deel waarin je gerelateerde initiatieven kan vinden. Deze staan hier zodat je word aangespoord verder door te klikken, om ook meer over deze initiatieven te weten te komen.

Ik heb er voor gekozen een caroussel te maken waarbij je opzij kan slepen of swipen of scrollen, om zo nog meer initiatieven te kunnen zien.

<img src="https://github.com/koeenm/server-side-rendering-server-side-website/assets/144009715/63581eab-92ee-4998-be5a-dd7c0eaedc67">

Dit is heel makkelijk te maken aangezien je alleen de overflow op de x-as hoeft te veranderen:

``` css
        overflow-x: scroll;
```

Het enige verschil met groot scherm is dat de foto's daarop niet meer vierkant zijn. Aangezien je op een groot scherm je horizontaal meer ruimte heb, heb ik ze rechthoekig gemaakt:

<img src="https://github.com/koeenm/server-side-rendering-server-side-website/assets/144009715/5d7c9212-c3c4-4f3b-a8c2-10b4fb52d552" width="800">

## Database koppelen

Met Directus ondersteunen we onze website, hiermee kan je informatie en data ophalen uit de database. 

Om deze informatie te gebruiken moet je deze data fetchen uit de database: 

``` js
// Importeer de zelfgemaakte functie fetchJson uit de ./helpers map
import fetchJson from './helpers/fetch-json.js'
```

Als eerste importeer je de fetchJson functie uit de ./helpers map, deze zorgt ervoor dat je data kan fetchen.

Hierna kan je een eerste routes gaan schrijven om pagina's te gaan linken.

``` js
// GET routes
app.get('/', function(request, response) {
    response.render('index')
})

app.get('/detail/:id', function(request, response) {
  fetchJson('https://fdnd-agency.directus.app/items/dh_services?filter={"id": '+ request.params.id +'}').then((initiatiefDetail) => {
    response.render('detail', {
      initiatief: initiatiefDetail.data[0]
    })
  })
})
```

Een `GET` route betekend dat je informatie `ophaalt`. Daarna schrijf je na `app.get('/',` de /. In dit geval linkt deze naar de homepagina, en in het geval bij `app.get('/detail',` linkt deze naar een detail pagina.

``` js
app.get('/',
```

Daarna schrijf je de functie:

``` js 
app.get('/', function(request, response) {
```

Hier vraag je een request aan, wat betekend dat je informatie aanvraagd, dus ophaald. En dat je hier ook reactie op krijgt, dus dat de informatie moet worden ingeladen (`response`)






