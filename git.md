# Git en GitHub

## Commit messages

Wanneer je een bestand heb gewijzigd, ga je de vervolgens pushen naar GitHub. Het is hierbij van belang om aan te geven wat je veranderd. Hierdoor kun je bijvoorbeeld als er iets fout gaat makkelijk terug naar het moment voor de wijziging. Als je in team verband werkt is dit een erg belangrijk onderdeel. Het is voor je team van belang om te weten wat en wanneer er iets is veranderd. Wanneer je 1 kleine verandering heb gedaan kun je via `git commit -m "message"` een bericht aan je push meegeven. Als je meerdere veranderingen heb doorgevoerd is het belangrijk om per bestand aan te geven wat je hebt veranderd, dit kun je doen met behulp van `git commit index.js -m "message"`. Dit kan je voor alle bestanden apart doen. Het is echter efficiënter om bestanden die dezelfde message krijgen tegelijk in te voeren, dit doe je door alle gewenste bestanden op te sommen zoals: `git commit index.js test.txt test.txt -m "message"`. 

Maar wat zet je dan in je message? het is van belang om deze zo kort en duidelijk mogelijk te maken. Ga allereerst na over wat je heb veranderd aan het bestand.

| | |
| ---- | ---- |
| feat | Bij een nieuw feature |
| fix | Wanneer er een bug is verholpen |
| docs | Bij een verandering in de documentatie |
| style | Bij veranderingen die betrekking hebben op styling |
| refactor | Bij overige code wijzigingen |
| test | Bij een test code|
| chore | Bij onderhoud aan de code |

Als je dit weet kun je dit verwerken in je commit message, het handigste is om hiermee te beginnen, zo creeer . Het kan ook een leuke toevoeging zijn om een emoji hieraan toe te voegen.
| | |
| ---- | ---- |
| :art: `:art:` | Bij het mooi maken |
| :sparkles: `:sparkles:` | Bij nieuwe feature |
| :bug: `:bug:` | Bij bug fixes |
| :fire: `:fire:` | Bij het weghalen van code |


[Via deze site kun je eenvoudig emojis kopiëren voor je message](https://gitmoji.dev/)