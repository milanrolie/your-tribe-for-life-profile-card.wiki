# Analyseren

## Opdracht
Deze opdracht heb ik gedaan uit interesse in Svelte. Ik wilde mijzelf uitdagen door een creatieve portfolio website neer te zetten waarbij ik nieuwe onderdelen kan leren en mijn werk kan presenteren.

## User story
_Ik wil een portfolio website maken waarbij mijn projecten zichtbaar zijn en die ik kan gebruiken als visitekaartje._

## Definition of done
- Maak een website met Svelte.
- Zorg dat alle gemaakte projecten zichtbaar zijn.
- Combineer Svelte met Prismic om hier projecten in te zetten. 

## Aanpak
Ik wilde mijzelf een uitdaging geven waar ik mijzelf in kon verliezen en veel kon leren. Hierdoor ben ik begonnen aan een website in Svelte. Ik heb verschillende tutorials gevolgd op YouTube en de Svelte documentatie / tutorial gevolgd op hun website. Uiteindelijk ben ik door gegaan met de kennis die ik heb gevonden. Hierbij kwam ik steeds nieuwe problemen tegen die ik moest tackelen door veel te zoeken op het internet. 

# Ontwerpen

## Het idee
Ik heb verschillende website bekeken op Awwwards waar ik mijn inspiratie wilde uithalen. Ik wilde een website bouwen waarbij mijn skills naar voren komen. Door de inspiratie die ik heb gevonden ben ik zelf op ideeën gekomen om toe te passen in mijn website. 

## Het ontwerp
Mijn ontwerp is een mengelmoes van animaties en veel typografie.


# Bouwen

Het bouwen van deze website was een leuke uitdaging voor mij, ik heb er veel van kunnen leren. Door veel online informatie te zoeken heb ik mijzelf geleerd hoe ik een website kan bouwen in SVelte.

Hieronder een aantal bronnen waar ik mijn kennis vandaan heb gehaald.

* https://svelte.dev/tutorial/basics
* https://svelte.dev/docs
* https://www.youtube.com/watch?v=rv3Yq-B8qp4
* https://www.youtube.com/watch?v=0FCbd1XVYWo

## Svelte main page

```
<script>
  import Nav from "../components/Nav.svelte";
  import Nested from "../components/Nested.svelte";
  import FirstContent from "../components/FirstContent.svelte";
  import About from "../components/About.svelte";
  import ProjectOne from "../components/ProjectOne.svelte";
  import BigImage from "../components/BigImage.svelte";
  import Cases from "../components/Cases.svelte";
  import Marquee from "../components/Marquee.svelte";
  import Footer from "../components/Footer.svelte";
  import Contact from "../components/Contact.svelte";


</script>

<Nav />
<Nested />
<FirstContent />
<About />
<BigImage />
<Cases />
<Contact />
<Marquee />
<Footer />
 
```
De code hierboven zet de verschillende componenten bij elkaar zodat de website compleet wordt. 

``` CSS
:global(:root) {
    --flashWhite: #E9ECEB;
    --gunMetal: #dadada;
    --justBlue: #774ff0;
    --bitterSweet: #FE5F55;
    --webLavender: #bed0fa;
    --dark: #252525;
}

  :global(*) {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  :global(body) {
    background-color: var(--gunMetal);
    font-family: 'Outfit', sans-serif;
    overflow-x: hidden;
  }
  
  :global(section) {
    padding: 0% 2%;
  }

  :global(h1) {
    color: var(--bitterSweet);
    text-transform: uppercase;
    font-size: 6vw;
    font-weight: 300;
    line-height: 1em;
  }

  :global(h2) {
    font-size: 2em;
    font-weight: 700;
  }

  :global(img) {
    border-radius: .5em;
  }

  :global(p) {
    color: var(--flashWhite);
  }
```

Hier is te zien dat ik de globale style van de website neerzet, dit wordt toegepast in alle componenten. 

## Greensock
De functie die wij hebben toegevoegd maakt gebruik van animaties. Deze heb ik gerealiseerd met de GSAP Library. Hiermee heb ik soepele animaties gebruikt die aangeroepen kunnen worden door een functie in JS. Ik heb het op deze manier gedaan zodat de animaties makkelijk gelinkt kunnen worden aan de nieuwe live data die binnenkomt in het dashboard. 

``` javascript
<script>
    import { gsap } from "gsap";
	import { onMount } from "svelte";


onMount(() => {
    gsap.from(".gsap", {
    y: -200, 
    stagger: .3,
    duration: 1
});

gsap.to(".hello", {
    y: 0,
    delay: .8, 
    duration: 1
});
```
<img width="1440" alt="image" src="https://github.com/milanrolie/Sveltolio/assets/112857190/6c67adf9-efcf-4ec4-8fb0-5302ac7e8928">


GSAP importeren was even anders dan ik gewend was. Doordat ik de documentatie goed heb gelezen is het gelukt om GSAP te gebruiken binnen dit project in Svelte.

