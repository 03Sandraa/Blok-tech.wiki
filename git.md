# Git en GitHub

## Branches
Wanneer je in GitHub een nieuwe repository aanmaakt wordt er een main branche gemaakt, deze wordt getoond wanneer iemand op je repository klikt. Het is in GitHub mogelijk om verschillende branches toe te voegen, dit heeft als doel om verschillende versies van het zelfde bestand te kunnen hebben zonder dat je automatisch het bestand in de main aanpast. Dit kun je bijvoorbeeld doen als je werk nog niet geschikt is voor het publiek of als je samen werkt in een team. Bestanden uit verschillende branches kunnen worden samengevoegd doormiddel van een `pull` request.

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

Als je dit weet kun je dit verwerken in je commit message, het handigste is om hiermee te beginnen, zo creëer een overzichtelijk beeld van je voortgang. Het kan ook een leuke toevoeging zijn om een emoji hieraan toe te voegen.
| | |
| ---- | ---- |
| :art: `:art:` | Bij formatting |
| :lipstick: `:lipstick:` | Bij wijzigingen in je style sheat |
| :sparkles: `:sparkles:` | Bij nieuwe feature |
| :bug: `:bug:` | Bij bug fixes |
| :fire: `:fire:` | Bij het weghalen van code |
| :memo: `:memo:` | Bij het wijzigen van je documentatie |
| :twisted_rightwards_arrows: `:twisted_rightwards_arrows:` | Bij het samenvoegen van branches |
| :rewind: `:rewind:` | Bij het terugdraaien van de code |
| :truck: `:truck:` | Bij het verplaatsen/het veranderen van de paths |

Via [deze site](https://gitmoji.dev/) kun je eenvoudig emojis kopiëren voor je message.

### Conclusie 
Het is belangrijk om een goede en heldere commit message te schrijven, voor jezelf en voor je team. Het is dan ook verstandig om dit van tevoren goed te beschrijven hoe jij en/of je team dit gaat doen, dit voorkomt verwarring. Zo zou je ervoor kunnen kiezen om bijvoorbeeld alleen een emoji te gebruiken met daarachter een korte omschrijving. Als het maar duidelijk is en werkt voor jou. 
Ik zelf heb in dit project nog geen gebruik gemaakt van de key-woorden of emojis, maar vind dit een handige toevoeging voor komende projecten.