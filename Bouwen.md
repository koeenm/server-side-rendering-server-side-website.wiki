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

