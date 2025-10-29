# Nuxt vue.js
## [Nuxt](https://nuxt.com/)
nuxt is wordt gebruikt projectstructuur net als Next.js en sveltekit
net als sveltekit heeft nuxt een online playground waar je kan oefenen
- https://stackblitz.com/github/nuxt/starter/tree/v4?file=README.md
- https://codesandbox.io/p/sandbox/github/nuxt/starter/tree/v4/

## [vue.js](https://vuejs.org/)
vue wordt gebruikt voor componenten net als React en svelte

## User eXperience
Doelgroep
- Wie zijn de gebruikers?
- Welke apparaten gebruiken ze?
- Hebben ze snel internet, of juist niet?

Randvoorwaarden
- Wat voor type pagina genereert jouw tech-stack?
- Maakt de toepassing veel gebruik van 3D-animaties?
- Vraagt de frontend veel rekenkracht van JavaScript?
- Is er veel netwerkverkeer tijdens gebruik?
- Kan de website omgaan met wegvallend internet, of is een continue verbinding nodig?

### Gebruiker Type 1
#### Wat is de User eXperience
- Nuxt heeft SSR, dit zorgt ervoor dat de paginas gemaakt zijn op de server voordat de gebruiker de pagina opent
- Vue kan ervoor zorgen dat alleen de nieuwe componenten ingeladen wordt en niet de hele pagina
- net als Next met react worden de paginas ingeladen als HTML maar als je interactieve componenten hebt dan werkt het niet zonder JS
  - sveltekit genereet in de HTML op de server, maar daar worden de meeste logivca al verwerkt, dus je CSS wordt van component al verwerkt in html waardoor je website goed ingeladen wordt. waardoor alleen de JS in je scriupt tag niet zal werken als JS uit staat, dit is vergelijkbaar met hoe we statische websites in semester 1 gingen bouwen



## Wat is de Developer eXperience
- nuxt gebruikt ook file based routing, net als next.js en sveltekit
  - `assets/components`: hier staan alle componenten
  - `layouts/`: hier staan als je layouts
  - `pages/`: hier komen je paginas
    - elke vue file is automatisch een route
    - met `[]` maak je dynamische routes
    - voorbeelden van routes: `pages/index.vue = /`, `pages/about.vue = /about`, `pages/blog/[slug].vue = /blog/:slug`
- in vue schrijf je HTML CSS en JS voor je component net als in svelte. het enig verschil is dat je HTML in een template tag geschreven wordt
  - als JS uitstaat werkt alleen de JS voor de component niet, html en CSS worden wel ingeladen

in een nuxt vue project is beter te vergelijken met sveltekit, omdat je in 1 vue file een compleet component kan maken
routing is wel anders:
- in je layouts folder maak je alle layouts, in svelte en next is dat in de folder van de page file
- om de layout te gebruiken moet je in je vue component of page aangeven welke layout gebruikt moet worden. dit vindt ik vergelijkbaar met 11ty
en vue files kunnen componenten zijn of paginas, dit hangt af van waar je de file aanmaakt
- in `/components` is het een component
- in `/pages` is het een page
maar de structuur binnen de component is hetzelfde

vue heeft wat ik goed vindt aan svelte: alle code voor 1 component bij elkaar in dezelfde file
nuxt heeft wat ik goed vindt aan 11ty: alle layouts in 1 folder
en nuxt maakt elke /page/vue file tot een route
als je veel folders in folders hebt in svelte is het moeilijker om overzicht te houden op je makken structuur, ook omdat elke folder dezelfde file names heeft layout.svelte, page.svelte
in nuxt voorkomt je dat omdat door de layouts appart te houden en doordat je zelf de naam van je .vue files mag bepalen 

## Content Management eXperience