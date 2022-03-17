# Deployment
Om een feature/app zoals Friendies live te zetten heb je een plek nodig die de programmeer taal waarin de app is geschreven kan lezen. Allereerst kwam ik in aanraking met Heroku en DigitalOcean, die beide node.js kunnen lezen en deployen, deze heb ik vergeleken. 

## Heroku 
Voordelen 
  * Laagdrempeliger.
  * Te koppelen met GitHub, met optie tot synchroon deployment (de live versie update wanneer je iets pusht naar GitHub).
  * Via command line en via de website te installeren.

Nadelen
  * Foutmeldingen/error messages zijn alleen via de command line zichtbaar.

## DigitalOcean
Voordelen
  * Veel configuratie opties.

Nadelen
  * Hoger instapniveau (kost beginners veel tijd).

## Conclusie
Vervolgens heb ik de keuze gemaakt om Heroku te gebruiken omdat deze net wat toegankelijker was en veel mensen in mijn omgeving deze keuze ook maakte. Tijdens het deployen had ik een aantal foutmeldingen, punten waar je aan moet denken bij het deployen: de `.env` waardes moeten worden toegevoegd zodat de database kan worden gebruikt; en Heroku wijst zelf een PORT aan dus die kan je het best als `const PORT = process.env.PORT || 3000;` definiëren; 
