# 🏍️ Moto Weather Route

**Normale Wetter-Apps zeigen das Wetter an einem Ort — beim Motorradfahren zählt die ganze Strecke. Diese App prüft das Wetter entlang der Route zur Fahrtzeit: Start, Ziel und Zeit eingeben, fertig.**
_Normal weather apps show the weather at one spot — on a motorcycle the whole route is what matters. This app checks the weather along the route at ride time: enter start, destination and time, done._

![Screenshot](docs/screenshot.png)

---

## 🇩🇪 Deutsch

### Das Problem
Normale Wetter-Apps zeigen das Wetter an einem Ort. Beim Motorradfahren ist aber die **Strecke** entscheidend: In München kann die Sonne scheinen, während es 60 km weiter schüttet. Man will vorher wissen, ob man unterwegs in einen Regenschauer fährt.

### Die Lösung
Eine kleine Web-App, die eine Route plant und das Wetter **entlang der Strecke** zur geplanten Fahrtzeit prüft — nicht nur am Start- und Zielort. Auf einen Blick sieht man auf der Karte, wo es unterwegs nass wird.

### Wie funktioniert es?
- **Routing:** OpenRouteService berechnet die Strecke zwischen Start und Ziel.
- **Wetter:** entlang der Route werden Punkte abgetastet und für jeden die Vorhersage zur Fahrtzeit von Open-Meteo geholt.
- **Karte:** Leaflet + OpenStreetMap zeigt Route und Wetterlage.
- **Single-File:** eine HTML-Datei, kein Build.

## 🇬🇧 English

### The problem
Normal weather apps show the weather at one location. On a motorcycle the **route** is what matters: it can be sunny in Munich while it pours 60 km down the road. You want to know in advance whether you'll ride into a shower.

### The solution
A small web app that plans a route and checks the weather **along the way** at your planned departure time — not just at start and destination. The map shows at a glance where it turns wet en route.

### How it works
- **Routing:** OpenRouteService computes the path between start and destination.
- **Weather:** points are sampled along the route and each one's forecast at departure time is fetched from Open-Meteo.
- **Map:** Leaflet + OpenStreetMap renders route and conditions.
- **Single-file:** one HTML file, no build.

---

## Tech
`Vanilla JS` · `Leaflet` · `OpenRouteService API` · `Open-Meteo API`

## Nutzen / Run
`index.html` im Browser öffnen. / Open `index.html` in a browser.
