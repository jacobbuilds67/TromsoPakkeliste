# Tromsø pakkeliste

En lille mobilvenlig PWA på dansk til en uges vintertur til Tromsø. Pakkestatus, antal, egne ting og vægte gemmes automatisk lokalt på enheden.

## Kør lokalt

Åbn en terminal i denne mappe og start en lokal webserver, fx:

```bash
python3 -m http.server 8080
```

Åbn derefter [http://localhost:8080](http://localhost:8080). En PWA skal åbnes via `http://localhost` eller HTTPS for at service worker og offline-funktionen virker.

## Installér

Åbn appen i en moderne browser og vælg browserens mulighed for at installere eller føje siden til hjemmeskærmen. Indlæs appen én gang online, så de vigtigste filer bliver gemt til offline-brug.

## Test manuelt

- Markér et punkt, genindlæs siden, og kontrollér at markeringen stadig er der.
- Tilføj en egen ting og kontrollér at den gemmes.
- Indtast kuffertens vægt og eventuelle vægte på kuffertting.
- Slå netværket fra efter første indlæsning og genindlæs siden.
- Prøv appen i browserens mobilvisning.
