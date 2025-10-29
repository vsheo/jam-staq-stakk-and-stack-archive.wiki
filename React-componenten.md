# [React](https://react.dev/)

Next.js gebruiken we voor routing, data ophalen en pagina renderen.
React gaan we gebruiken om componenten te maken.

in React komen componenten `src/components/` alsw ze overal bruikbaar zijn.
of in diper genest in een private folder `app/route/_components/` als ze alleen op die pagina nodig zijn

## component maken
in de tutorial sdtaat dit
```JS
function MyButton() {
  return (
    <button>I'm a button</button>
  );
}
```
dit werkt alleen als het in page.jsx staat.

als het in een component folder staat moet het ge export en import worden:  
MyButton
```jsx
export default function MyButton() {
  return <button>I'm a button</button>;
}
```  
*React component names moeten altijd met een hoofdletter beginnen*

page.jsx
```JS
import MyButton from "@/components/MyButton";

export default function Page() {
    return (
        <div>
            <h1>Hello, Next.js!</h1>
            <MyButton />
        </div>
    );
}
```
de div in nodig om alle elementen in de return, omdat je maar 1 mag returnen niet meerdere losse elementen.  
het mag ook een main, article of wat anders zijn, zolang je maar 1 element returned.
of je kan dit `<> </>` gebruiken, om niet een extra div naar je dom mee te sturen


### CSS
je kan in `/public/styles/style.css` file aan maken.
en deze in `layout.jsx` inladen via HTML: `<link rel="stylesheet" href="public/styles/style.css" />`

of je kan het in `src/styles/style.css` aan maken en importeren met JS:
`import "@/styles/style.css"`


inline CSS
als je CSS afhangt van JS variables kan je inline style gebruiken:
```JSX
      <img
        className="avatar"
        src={user.imageUrl}
        alt={'Photo of ' + user.name}
        style={{
          width: user.imageSize,
          height: user.imageSize
        }}
```
dit werkt niet voor de style tag in html


## Hooks
met Hooks kan je ervoor zorgen dan de componenten los blijven van elkaar.
als je 2 keer dezelfde button component importeerdt.
dan kan je met `useState` (`import { useState } from 'react';`) ervoor zorgen dat de count alleen omhoog gaat voor de button die je hebt geklikt niet beide

