# [Next.js](https://nextjs.org/)

## [instalatie](https://nextjs.org/docs/app/getting-started/installation)
- gebruik: `npx create-next-app@latest` om een next.js project op te starten.
  - ga door de cli om aan te geven wat je wel en niet wilt gebruiken.

- [controleer package.Json file](https://nextjs.org/docs/app/getting-started/installation#manual-installation)

### [create routes](https://nextjs.org/docs/app/getting-started/installation#create-the-app-directory)
in `src/app` maak de volgende files
- layout.jsx, layout.tsx als je typescript gebruikt
  - controleer dat je JS gebruikt in de file
```JS
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  )
}
```

- page.jsx / page.tsx
```JS
export default function Page() {
  return <h1>Hello, Next.js!</h1>
}
```

### [public folder](https://nextjs.org/docs/app/getting-started/installation#create-the-public-folder-optional)
hierin komen alle assets, zoals images en svgs.  
de public folder komt in de root (als het goed is wordt het vanzelf aangemaakt)

### start localhost op
cd naar de app
en run `npm run dev`

### [Absolute Imports and Module Path Aliases](https://nextjs.org/docs/app/getting-started/installation#set-up-absolute-imports-and-module-path-aliases)
dit maakt het makkelijker om componenten images of svg te importeren.
by default staat dit al in de `jsconfig.json` file, het is wel anders geschreven maar ik heb opgezocht en het zou hetzelfde moeten doen.

ik heb besloten om het naar deze te veranderen, dit lijkt op de simpelste manier. dit staat in de docs:
```JS
{
  "compilerOptions": {
    "baseUrl": "src/",
    "paths": {
      "@/styles/*": ["styles/*"],
      "@/components/*": ["components/*"]
    }
  }
}
```

## [project structure](https://nextjs.org/docs/app/getting-started/project-structure)
### [Routing files](https://nextjs.org/docs/app/getting-started/project-structure#routing-files)
- de file mag `.js`, `.jsx` of `.tsx` zijn
- page.jsx: om een pagina te maken
- layout.jsx: voor shared layout, zoals header, footer en nav
- route,jsx: voor server side JS, zoals data ophalen en sturern naar paginas

### [nested routes](https://nextjs.org/docs/app/getting-started/project-structure#nested-routes)
in next.js maak je routes ook door de folders en files aan te maken, net als in sveltekit
dus `app/layout.jsx` is layout file in de root, due het geld voor alle pagina's.
`app/blog/layout.jsx` is de root layout wordt overschreven en deze layout geld voor alle paginas die een child zijn in deze folder.


### [Dynamic routes](https://nextjs.org/docs/app/getting-started/project-structure#dynamic-routes)
dynamic routes zijn ook hier hetzelfde als in sveltekit, door gebruik te maken van rechte haakjes `[]`
voorbeeld:
- app/blog/[slug]/page.jsx

next.js heeft daarnaast 2 opties die sveltekit niet heeft
- `app/shop/[...slug]/page.tsx`: dit betekent meerdere routes naar deze pagina toe gaan
  - `/shop/clothing` en `/shop/clothing/shirts` laden dezelfde pagina in
- `app/docs/[[...slug]]/page.tsx`: deze laat ook meerdere urls naar dezelfde pagina toe gaan, maar met meer opties. ik zie niet hoe je de opties kan instellen


### [route groups and private folders](https://nextjs.org/docs/app/getting-started/project-structure#route-groups-and-private-folders)
Groups  
als je je mappen beter of logish wilt behouden dan kan je een folder maken met ronde haakjes `()`.
dit zorgt ervoor dat de folder name niet in de url komt, maar de volgende folder daarin wel.
dit is iets om de developter te helpen zijn mappen te ordenen
voorbeeld:
- `app/(marketing)/page.tsx`, url: `/`
- `app/(shop)/cart/page.tsx`, url: `/cart`


private folders  
Plaats een underscore _ voor de foldernaam, om een private folder te maken.
Alles in deze map wordt niet routable, je kunt er dus niet direct naartoe navigeren via de URL.
Je zou dit kunnen gebruiken voor componenten om ze dicht bij de pagina te bewaren, zonder dat ze een route aan maken

voorbeeld:
- `app/blog/_components/Post.tsx`, geen url


### [component hierarchy](https://nextjs.org/docs/app/getting-started/project-structure#component-hierarchy)
dit lijkt op sveltekit, alleen de namen van files en folders zijn anders.
de parent layout.js file is de layout voor alle child pages. and er ergens daartussen een nieuw layout.js file komt dan wordt het overschreven.


### [Colocation](https://nextjs.org/docs/app/getting-started/project-structure#colocation)
urls worden gemnaakt met de folder structuur, maar als er geen page.js of route.js in de folder aanwezig is dan wordt er geen url aangemaakt
als page.js of route.js wel aanwezig is, dan wordt alleen de inhoud van die file te zien in de browser. andere files in de folder niet


## componenten
om componenten te maken heb je react nodig, op [react.dev](https://react.dev/) kan je leren hoe

[React samenvatting](https://github.com/vsheo/jam-staq-stakk-and-stack-archive/wiki/React-componenten)
