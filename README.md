# Was gucken wir?

Webseite, die Filme und Serien vorschlägt, die in den eigenen Streaming-Abos in Deutschland ohne Aufpreis enthalten sind.

**Öffnen:** https://tang0lima.github.io/What-to-watch/

## Einrichten

1. Kostenloses Konto auf [themoviedb.org](https://www.themoviedb.org/signup) anlegen.
2. In den [Konto-Einstellungen unter „API“](https://www.themoviedb.org/settings/api) einen Schlüssel für private Nutzung anfordern.
3. Schlüssel auf der Webseite einfügen und Abos ankreuzen.

Der Schlüssel, die Abos und die Merkliste bleiben im Browser des jeweiligen Geräts. Den Schlüssel nicht in `index.html` eintragen, solange dieses Repo öffentlich ist.

## Nostalgie-Modus

Zeigt nur sehr bekannte Titel bis 1999, die in den Abos enthalten sind. Jahr und Mindestzahl an Stimmen stehen in `index.html` (`OLD` und `vote_count.gte`).

## Aufbau

Alles steckt in `index.html`, ohne Build-Schritt. Änderungen auf `main` erscheinen nach kurzer Zeit auf der Webseite.

## Datenquellen

Film- und Seriendaten: [TMDB](https://www.themoviedb.org). Streaming-Angebote: [JustWatch](https://www.justwatch.com/de).
This product uses the TMDB API but is not endorsed or certified by TMDB.
