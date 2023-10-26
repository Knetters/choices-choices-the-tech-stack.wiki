## Het maken van components

Net als sveltekit werk je binnen gatsby ook met components. Dit is wel heel anders dan sveltekit omdat er wat meer omheen staat en je kan niet simpelweg je script en je css binnen het component schrijven. Dit zorgt er voor dat ik alle css die in components gemaakt is in sveltekit, in een groot css bestand moet doen. Nu overlapt wel alles omdat we in elk sveltekit component de naam section, ul, div, h2 enz gemaakt hebben. Dit moet nu allemaal specifiek zijn.

Hier is te zien hoe een skelet van een component er uit ziet.

```javascript
import React from "react";

export default function Intro() {

    return (
        <div>
            <h1>Hello World</h1>
        </div>
    )
}
```

Dit kan je dan ergens anders weer inladen op deze manier:

```javascript
import Intro from "../components/Intro"
```

## Client side JavaScript

Ik liep al snel tegen een probleem aan. Ik kon geen client side JavaScript schrijven in mijn components. Ik kon de kaart zo dus niet aanroepen vanuit leaflet. Sterker nog ik kan niet in de <head> werken van mijn html bestand omdat dat pas gegenereerd wordt wanneer de website gebuild wordt. 

Op het internet had ik een oplossing gevonden. Ik had een plugin nodig hier voor. Ik moet alles wat ik in de head zou inladen tussen `<Helmet>` tags doen. Ik snap de naam. Een helmet gaat op een head...

Dit is hoe ik mijn index.js Helmet geschreven heb, hier staat ook dat het type bestand text/javascript is zodat mijn script werkt:

```javascript
<Helmet>
  <title>Knetters</title>
  <meta name="description" content="Digital resume" />
  <script src="/script/terminal-logic.js" type="text/javascript" />
</Helmet>
```

## Verbinden met contentful
Omdat ik een aantal errors kreeg tijdens het installeren van de dependencies van cosmic heb ik besloten over te stappen naar contentful. Ik heb de dependencies geinstalleerd en in mijn ``gatsby-convig.js` de plugin toegoevoegd samen met het id van mijn headless cms en de API key. (Die ik hier niet heb staan)

```javascript
module.exports = {
  siteMetadata: {
    // Your site metadata here
  },
  plugins: [
    // ... other plugins
    'gatsby-plugin-react-helmet',
    `gatsby-plugin-image`,

    {
      resolve: `gatsby-source-contentful`,
      options: {
        spaceId: `hm6h2w79hv52`,
        accessToken: ``
      }
    }
  ],
};
```

Hier is een query simulator van gatsby te zien. Hier staat nu ook de data die ik van contentful fetch. Ik kan met de query die ik hieronder heb gemaakt projecten inladen met de bijbehordende data.

![image](https://github.com/Knetters/choices-choices-the-tech-stack/assets/60781257/1b904e69-db80-42cb-b53d-953e162f3e4a)

## Content inladen vanuit contentful
Ik heb in het component waar ik mijn code wil inladen dezelfde query gebruikt als in de query simulator. Namelijk zo:

```javascript
const data = useStaticQuery(graphql`
  query MyQuery {
    allContentfulProject {
      edges {
        node {
          id
          category
          image {
            url
          }
          intro {
            raw
          }
          introText
          location {
            lat
            lon
          }
          title
          slug
          content {
            raw
          }
        }
      }
    }
  }
`);
```

Dit kan ik dan best makkelijk inladen in mijn html op deze manier:

```html
<ul>
  {projects.map((project) => (
    <a href="#">
      <li>
        <div class="horizontal-flex">
          <img src={project.node.image.url} alt="" />
          <div class="project-text">
            <span>{project.node.categorie}</span>
            <h3>{project.node.title}</h3>
            <i class="fa fa-arrow-right" aria-hidden="true"></i>
          </div>
        </div>
      </li>
    </a>
  ))}
</ul>
```

Hier heb ik een loop geschreven in een `ul` element zodat alle `li` elementen gelooped worden.

Af en toe krijg ik een foutmeliding waarin gezegd wordt dat er waarschijnlijk een bug in de plugin van contentful zit. Hopelijk wordt dit snel opgelost!

![image](https://github.com/Knetters/choices-choices-the-tech-stack/assets/60781257/54a4aa2b-0dfe-40f1-8d3c-eaef0d035c21)

## Nieuwe vorm van JavaScript schrijven
Net als hoe je in SvelteKit `Onmount()` kon gebruiken om JavaScript te schrijven kan je in Gatsby blijkbaar via react iets gelijks gebruiken. Als je `useEffect` importeert vanuit react: `import React, { useEffect } from "react"` dan kan je op deze manier je normale JavaScript schrijven:
```javascript
// nav toggle - select button and links
const navToggle = document.querySelector("#navToggle");
const nav = document.querySelector("#nav-links");

// add event listener
navToggle.addEventListener("click", () => {
nav.classList.toggle("nav-open");
});
```
