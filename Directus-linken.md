## Database koppelen

Met Directus ondersteunen we onze website, hiermee kan je informatie en data ophalen uit de database

### Server.js

Om deze informatie te gebruiken moet je deze data fetchen uit de database: 

``` js
// Importeer de zelfgemaakte functie fetchJson uit de ./helpers map
import fetchJson from './helpers/fetch-json.js'
```

Als eerste importeer je de fetchJson functie uit de ./helpers map, deze zorgt ervoor dat je data kan fetchen

Hierna kan je routes gaan schrijven om pagina's te gaan linken:

``` js
// GET routes
app.get('/', function(request, response) {
    response.render('index')
})

app.get('/vraag', function (request, response) {
 
  // Hier haal je de url op en maak je er een
  // Json file van ipv een link. Waarna
  // het wordt vernoemd naar apiData
  fetchJson(apiUrl).then((apiData) => {

      // Deze info wordt daarna
      // meegegeven aan de toegewezen EJS
      response.render('vraag', {
        // .data is belangrijk om er bij te schrijven
        // alle id's zijn een soort van mappen, en door .data te schrijven ga je eigenlijk een map 'dieper'
          initiatiefVraag: apiData.data
      })
      console.log(apiData)
    })
  })
```

Een `GET` route betekend dat je informatie `ophaalt`. Daarna schrijf je na `app.get('/',` de / linkt in dit geval naar de homepagina, en in het geval bij `app.get('/vraag',` linkt deze naar de 'vraag' pagina.

``` js
app.get('/',
```

Daarna schrijf je de functie:

``` js 
app.get('/', function(request, response) {
```

Hier vraag je een request aan, wat betekend dat je informatie aanvraagd, dus ophaald. En dat je hier ook reactie op krijgt, dus dat de informatie moet worden ingeladen (`response`)


Hierna `fetch` je de informatie, dus je haalt de informatie op.

``` js
  fetchJson(apiUrl).then((apiData) => {
```

`apiUrl` staat gelinkt naar de link van de database, wat ik eerder al heb gedefinieerd:

``` js
const apiUrl = 'https://fdnd-agency.directus.app/items/dh_services'
```

Het `.then((apiData)` zorgt ervoor dat `apiData` alles voor .then definieerd. Dus wanneer je `apiData` schrijft staat er eigenlijk `fetchJson(apiUrl)`.


Hierna geef je deze informatie mee aan de toegewezen ejs bestand:

``` js
      response.render('vraag', {
```

`('vraag',` staat dus eigenlijk voor vraag.ejs, of hoe je ejs bestand heet in dit geval.

        // .data is belangrijk om er bij te schrijven
        // alle id's zijn een soort van mappen, en door .data te schrijven ga je eigenlijk een map 'dieper'
          initiatiefVraag: apiData.data

Hierna het laatste deel van de functie;

``` js
      initiatiefVraag: apiData.data
```

Dit stukje betekend dat wanneer je `initiatiefVraag` schrijft er eigenlijk `apiData.data` staat.

In dit geval is het belangrijk om .data er bij te schrijven. Je zit standaard in een array, en wanneer je .data schrijft, definieer je binnen het object. Waardoor je dus waardes krijgt zoals de titel en de descriptie etc.

### ejs bestand

Naast je server.js moet je ejs bestand ook goed staan om de data op je site te tonen:

``` html
    <ul class="card-list">
        <% initiatiefVraag.forEach(vraag => {
            { %>
            <li class="card">
                <a href="/detail/<%=vraag.id%>">
               <h2> <%=vraag.title%> </h2>
               <% if (vraag.image) { %>
                <img src="https://fdnd-agency.directus.app/assets/<%= vraag.image %>" alt="<%- vraag.title %>">
            <% } %>     
                </a>           
            </li>
        <% }
        }) %>
    </ul>
```

Ik wil dat ik alle initiatieven ophaal die in de database staan, dus gebruik ik daar een forEach functie voor:

``` html
        <% initiatiefVraag.forEach(vraag => {
```

`initiatiefVraag` haal ik op uit de server.js, daarna kan je voor elke `vraag` informatie ophalen. Ik heb in dit geval de titel en het plaatje dat er bij hoort opgehaald:

``` html
               <h2> <%=vraag.title%> </h2>
               <% if (vraag.image) { %>
                <img src="https://fdnd-agency.directus.app/assets/<%= vraag.image %>" alt="<%- vraag.title %>">
            <% } %>    
```

### Doorlinken naar detailpagina

Ik heb in de `<li>` die ik voor mijn forEach heb gebruikt een `<a>` gezet, zodat je wanneer je op het kaartje klikt je word doorgestuurd naar de detailpagina.

``` html
                <a href="/detail/<%=vraag.id%>">
```

Eerst schrijf je /detail, wat refereert naar de detail pagina, en daarna schrijf ik `<%=vraag.id%> wat er voor zorgt dat je het specifieke id ophaalt van het kaartje waar je op hebt geklikt.













