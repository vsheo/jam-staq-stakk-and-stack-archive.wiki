# [Next.js](https://nextjs.org/)

## [instalatie](https://nextjs.org/docs/app/getting-started/installation)
- gebruik: `npx create-next-app@latest` om een netx.js project op te starten.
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

### [linter setup](https://nextjs.org/docs/app/getting-started/installation#set-up-linting)



## componenten
op React.dev kan je leren hoe je comp
