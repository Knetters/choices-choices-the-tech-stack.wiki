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