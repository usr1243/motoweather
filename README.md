# Moto Weather Route

Prüft das Wetter entlang einer Motorradstrecke, zur Uhrzeit der Fahrt. Start, Ziel und Zeit eingeben genügt.
_Checks the weather along a motorcycle route at the time you plan to ride. Enter start, destination and time._

**Ausprobieren / Try it:** https://usr1243.github.io/motoweather/

![Karte mit acht Wegpunkten zwischen Basel und Andermatt](docs/screenshot.png)

## Deutsch

### Das Problem
Eine normale Wetter-App zeigt das Wetter an einem Ort. Auf dem Motorrad ist man aber zwei Stunden unterwegs, und am Start kann die Sonne scheinen, während es 60 km weiter regnet.

### Die Lösung
Die App berechnet die Strecke, setzt acht Punkte in gleichen Abständen darauf und holt für jeden die Vorhersage zur gewählten Uhrzeit. Auf der Karte sieht man, wo es nass, kalt oder windig wird. Oben steht eine einfache Empfehlung: Ja, Vielleicht oder Nein.

Alle Punkte werden zur gleichen Uhrzeit geprüft. Die Fahrzeit bis zum jeweiligen Punkt ist noch nicht eingerechnet.

### Woher die Daten kommen
| Was | Dienst |
|---|---|
| Orte suchen | Photon |
| Strecke | OSRM auf dem Server von FOSSGIS |
| Karte | Leaflet und OpenStreetMap |
| Wetter | Open-Meteo |

Keiner dieser Dienste braucht einen Schlüssel. Sie sind gratis und für kleine Projekte wie dieses gedacht.

## English

### The problem
A normal weather app shows one place. On a motorcycle you are on the road for two hours, and it can be sunny where you start while it rains 60 km further on.

### The solution
The app plans the route, puts eight evenly spaced points on it and fetches the forecast for each one at the chosen time. The map shows where it gets wet, cold or windy, and a simple recommendation at the top says yes, maybe or no.

All points are checked for the same time of day. The riding time to each point is not included yet.

## Benutzen / Run
Eine einzige Datei, kein Bau nötig: `index.html` im Browser öffnen.
One file, no build step: open `index.html` in a browser.
