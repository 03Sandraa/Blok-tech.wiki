# Command Line
Command line is een tekst interface op je computer die commando gericht is. Het is in deze interface mogelijk om: te navigeren door je computer heen; bestanden aan te maken, te verwijderen en te verplaatsen. Het is belangrijk dat je niet zomaar commando's gaat aanroepen zonder dat je weet wat ze precies (of ongeveer) doen. Het kan namelijk van alles verwijderen en kapot maken, zo kun je bijvoorbeeld je hele besturingssysteem verwijderen. En die ene foto van je grootouders waar je zo gehecht aan bent kan je ook zomaar verwijderen. Je krijgt namelijk vaak geen melding van "weet u het zeker?" en weg is weg. Bestanden die verwijderd worden via de CLI worden namelijk niet verplaatst aar je prullenbak. Het mag dan ook duidelijk zijn dat je eerst resource moet doen voor je iets in typt.

Commando's die vaak worden gebruikt:
|  | Command | Betekenis |
| ------- | ---- | ---- |
| cd | `$ cd Desktop/` | Verplaatst je naar je desktop (alleen wanneer je desktop onder je huidige positie hebt zitten) |
| cd .. | `$ cd ..` | Verplaatst je één niveau hoger |
| ls | `$ ls` | Toont een lijst met alle onderliggende mappen en bestanden |
| ls -a | `$ ls -a` | Toont een lijst met alle onderliggende content inclusief verborgen bestanden |
| ls -l | `$ ls -l` | Toont een uitgebreidere lijst met alle onderliggende mappen en bestanden |
| ls -al | `$ ls -al` | Een combinatie van de twee punten hierboven |
| cp | `$ cp test.txt voorbeeld/` | Kopieert test.txt en plaatst deze in de map voorbeeld |
| mv | `$ mv test.txt voorbeeld/` | Verplaatst test.txt naar de map voorbeeld |
| rm | `$ rm test.txt` | Verwijdert test.txt |
| rm -r | `$ rm -r voorbeeld` | Verwijdert de map voorbeeld en alle onderliggende bestanden |
| touch | `$ touch test.txt` | Maakt test.txt bestand aan |
| mkdir | `$ mkdir voorbeeld` | Maakt de map voorbeeld aan |

Bij verschillende commando's krijg je geen feedback terug, dit betekend dat het commando succesvol is uitgevoerd. CLI geeft bij errors altijd feedback in de vorm van een error melding. 