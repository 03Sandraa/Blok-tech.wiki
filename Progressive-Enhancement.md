# Progressive Enhancement
Bij Progressive Enhancement is het de bedoeling om de essentiële content en functionaliteiten voor zo veel mogelijk mensen beschikbaar te maken en naarmate de beschikbare technologie/mogelijkheden toeneemt hier gebruik van worden gemaakt. Iedereen moet dus gebruik kunnen maken van de app/website, maar de manier waarop de gebruikers dit doen verschilt van elkaar. Niet iedereen heeft namelijk de nieuwste smartphone of de snelste computer, hier moet rekening mee worden gehouden, zodat de app/website niet alleen voor een selectief groepje gebruikers. 

| Mogelijke omstandigheden waar je rekening mee moet houden |
| ---- |
| - Beschikbare technieken |
| - Functiebeperkingen |
| - Verouderde software |
| - Resolutie |
| - Verbinding |

Doormiddel van feature detection wordt er gekeken of de browser waarin de app wordt getoond bepaalde code zou kunnen lezen. Zo kan er een optimale experience worden aangeboden aan de gebruiker. Een voorbeeld hiervan is bijvoorbeeld het direct kunnen delen van je locatie zonder dat je dat zelf moet invullen. Deze feature is niet voor iedereen beschikbaar en daarom is het verstandig om niet iedereen deze optie aan te bieden, dat zou kunnen leiden tot frustraties.

Als je progressive enhancement wilt toepassen is het eerst zaak om een semantisch correct HTML pagina te maken. Dit zorgt ervoor dat screenreaders, toetsenbord gebruikers en overige gebruikers die de website op een andere manier dan standaard gebruiken, de pagina kunnen gebruiken. Vervolgens voeg je CSS toe om het voor het oog fijn e aantrekkelijk te maken. En dan als laatst voeg je JavaScript toe om features te verbeteren, mits de technologie beschikbaar is.

## API
API staat voor application programming interface en is een interface die het mogelijk maakt om twee applicaties met elkaar te laten communiceren.
Een uitleg die ik verhelderend vond over dit concept is:

> Stel je een ober in een restaurant voor. Je zit aan tafel met een menukaart klaar om te bestellen en de keuken is de leverancier die jouw bestelling maakt.
> 
> Je hebt een verbinding nodig om je bestelling door te geven aan de keuken en vervolgens het eten terug te ontvangen op je tafel. Dit kan niet de kok zijn, want die is aan het koken. Je hebt iets nodig om de klant die eten bestelt en de kok die het bereidt, met elkaar te verbinden. Hier komt de ober – of in dit geval de API – in beeld.
>
> De ober neemt je bestelling op, brengt die naar de keuken en vertelt de keuken wat ze moeten doen. Vervolgens brengt hij het antwoord, in dit geval het eten, terug naar jou. En als de API goed is ontworpen, zal je bestelling niet tegenvallen!
>
> [Salesforce - Lisanne Schoenmaker - 23/10/2019 ](https://www.salesforce.com/nl/blog/2019/10/wat-is-een-api.html)

API's worden vaak ingezet bij progressive enhancement.

## Progressive Enhancement in mijn project

In mijn project heb ik verschillende textareas en is het mogelijk om een foto toe te voegen. In de basis is het voor iedereen mogelijk om op de tekstvelden te klikken (te activeren) en vervolgens te typen en op de upload knop te klikken (te activeren) en een bestand te kiezen. 
Wanneer de browser het toe staat is het ook mogelijk om een foto naar het upload veld te slepen.