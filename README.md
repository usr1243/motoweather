# 🏍️ Moto Weather Route

**Wetter entlang der Motorrad-Route statt nur am Ziel — Start, Ziel und Fahrtzeit eingeben, das Wetter für die ganze Strecke prüfen.**
_Weather along the whole motorcycle route, not just at the destination — enter start, destination and departure time to check the weather across the entire ride._

![Screenshot](docs/screenshot.png)

---

## 🇩🇪 Deutsch

### Was ist das?
Eine kleine Web-App für Motorradfahrer: Sie plant eine Route und prüft das Wetter **entlang der Strecke** zur geplanten Fahrtzeit — nicht nur am Start- und Zielort. So sieht man vorher, ob man unterwegs in einen Regenschauer fährt.

### Warum habe ich das gebaut?
Normale Wetter-Apps zeigen das Wetter an einem Ort. Beim Motorradfahren ist aber die **Strecke** entscheidend: In München kann die Sonne scheinen, während es 60 km weiter schüttet. Ich wollte auf einen Blick sehen, wie das Wetter über die ganze Route zur Fahrtzeit aussieht.

### Wie funktioniert es?
- **Routing:** OpenRouteService berechnet die Strecke zwischen Start und Ziel.
- **Wetter:** entlang der Route werden Punkte abgetastet und für jeden die Vorhersage zur Fahrtzeit von Open-Meteo geholt.
- **Karte:** Leaflet + OpenStreetMap zeigt Route und Wetterlage.
- **Single-File:** eine HTML-Datei, kein Build.

## 🇬🇧 English

### What is it?
A small web app for motorcyclists: it plans a route and checks the weather **along the way** at your planned departure time — not just at start and destination. So you know in advance whether you'll ride into a shower.

### Why I built it
Normal weather apps show the weather at one location. On a motorcycle the **route** is what matters: it can be sunny in Munich while it pours 60 km down the road. I wanted to see at a glance how the weather looks across the whole route at ride time.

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
