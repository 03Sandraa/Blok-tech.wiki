# Database

Om Friendies te kunnen gebruiken moet er een database worden opgesteld, zodat de gegevens die worden ingevuld kunnen worden opgeslagen. Deze database is als volgt opgebouwd:

<img width="425" alt="Schermafbeelding 2022-03-17 om 15 43 28" src="https://user-images.githubusercontent.com/90039351/158831231-df0f3bb6-ce51-482b-9230-7520b70d5e05.png">

| | |
| ---- | ---- |
| `_id` | Dit is het id van het object en wordt standaard aan elk object gegeven |
| `Profiel` | Deze moet handmatig worden toegevoegd met waarde “0” |
| `Profielfoto` | Deze wordt toegevoegd wanneer er een foto wordt toegevoegd. Deze naar komt voort uit de bestandsnaam die aan het bestand wordt toegekend wanneer deze geüpload wordt. |
| `Roepnaam` | Deze wordt toegevoegd wanneer er een naam wordt ingevuld en de variabele is gelijk aan deze invoer. |
| `Omschrijving` | Deze wordt toegevoegd wanneer er een naam wordt ingevuld en de variabele is gelijk aan deze invoer. |

## Eigen database koppelen
Om een eigen database te koppelen aan Friendies is het van belang om een eigen `.env` bestand aan te maken, met daarin de volgende gegevens:
```
DB_URI=insertUriDatabase
DB_NAMEDATABASE=insertNameDatabase
DB_NAMECOLLECTION=insertNameCollection
```
Wanneer dit is aangemaakt zal de app verbinding maken met uw eigen database.