# React/Next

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
- Next.js gebruikt server side rendering, waardoor de pagina snel kan inladen
- wanneer je een nieuw link klikt dat laad alleen hjet nieuw inhoud, waardoor de navigatie tussen paginas snel aanvoelt
- React kan gebruikt worden om interactieve elementen te maken. Maar die zullen niet werken als JS uit staat
  - de pagina zelf zal wel ingeladen worden, omdat Next.js SSR doet. (HTMl genereert voordat het ingeladen wordt)

Een Next.js project met React componenten kan een snelle en interactieve website opleveren.  
De interactiviteit hangt af van JavaScript, zonder JS kan de gebruiker de website niet volledig gebruiken.  
Daarnaast beïnvloedt de internetverbinding de gebruikerservaring, omdat trager netwerk kan leiden tot vertraagde interacties of het laden van dynamische content.
als de internet verbinding weg valt, dan blijft de html op scherm, maar interacties zullen niet werken


## Wat is de Developer eXperience
- het opzetten van Next.js ging goed, de documentatie was, in de meeste gevallen, per onderdeel kort en duidelijk. soms was de uitleg 2 zinnen, en een voorbeeld, maar ik begreep niet gelijk wat er gezegd werd.
- in next,js heb je de optie om je files beter te ordenen dan in sveltekit omdat je daar ook folders kan maken die niet te zien zijn op de url
  - dit worden private folders genoemd, dit kan handig voor een component die alleen op de details pagina meerdere keren gebruikt wordt 
- de opzet van files en folders is bijna hetzelfde als in sveltekit, hoe je paginas indeelt met een layout en page files is hetzelfde, het enige wat anders is is dat je in de page en layout files JavaScript schrijft

componenten maken met React was wat lastiger de eerste keer.
ik probeerde een component te maken maar ik had daarvoor een export nodig die ik niet zag in de quick start op react.dev

in sveltekit schrijf heb je eigenlijk een HTMl file waarin je in de script tag JS schrijft en in je styles tag CSS.
dit vindt ik persoonlijk makkelijker te lezen watr er gebeurt.

in Next.js schrijf je de HTML in een return, je CSS komt in een aparte file.
je kan dus wel meerdere CSS files hebben (per component bijvoorbeeld), maar het kan niet in dezelfde file waar je de component maakt.
hierdoor werk je in meerdere files voor 1 component

je schrijf HTML in return, in de return mag je maar 1 variable meegeven, dit kan een container zijn met meerdere HTML elementen.
Hierdoor wordt het moeilijker om je HTML semantisch te houden, om dast jue heel makkelijk een div plaats als je meerdere componenten in de pagina wilt laden


## Content Management eXperience