# SafeHer – Women Safety Website

SafeHer is a one-page women safety web app. Everything is in `index.html` (HTML, CSS and JavaScript), and there is no backend. Each feature has its own page. On a computer you move between them with a sidebar; on a phone, with a bottom menu.

## Pages

| Page | What it does |
|---|---|
| **Home** | Big SOS button, live status (location, contacts, last SOS) and a tile for every feature |
| **SOS alert** | SOS button with a 5-second countdown you can cancel, loud siren, shake-to-SOS, a preview of your SOS message, who gets it, and your SOS history |
| **Live tracking** | Live GPS on a map (streets or satellite), with an accuracy circle, route trail, speed, distance, follow mode and a share-location button |
| **Street view** | Street View of where you are, refreshed every 25 m you move. Also place search, turn left/right and full screen |
| **Nearby help** | Police stations, hospitals, clinics, pharmacies and fire stations within 2, 5 or 10 km, on a map and in a list sorted by distance. Each place has "On map", "Street view" and, where available, "Call" |
| **Emergency contacts** | Add, edit and delete contacts (with undo), mark priority contacts, and Call, SMS or WhatsApp them |
| **Fake call** | A realistic incoming call with a ringtone, now or after a delay |
| **Helplines** | Indian helplines: 112, 181, 1091, 14490, 7827170170, 1098, 1930 and 102 |
| **Safety tips** | Practical safety habits |
| **Shared location** | Opens when someone taps a SafeHer location link, and shows the shared spot on a map and in Street View |

## Everything stays inside the site

- Nearby help searches OpenStreetMap (the Overpass API) from inside the page and shows the results on SafeHer's own map. It doesn't send you to Google Maps.
- Place search uses OpenStreetMap's search (Nominatim) and loads the result in SafeHer's Street View.
- SOS and shared-location links point back to SafeHer (`?at=lat,lng`), so the person who receives them sees your location on this site.
- Calls, SMS and WhatsApp open your phone's own apps, because browsers can't make calls or send messages by themselves.

## Technologies used

- HTML, CSS and JavaScript, with no framework
- Leaflet 1.9.4 for maps, with OpenStreetMap and Esri satellite map images
- Google Street View embed, plus the optional Google Maps JavaScript API if you add a key
- OpenStreetMap Overpass API for nearby places, and Nominatim for place search
- Browser features: Geolocation, Web Audio, Vibration, Device Motion, Web Share, Clipboard and localStorage

## How to run it

Location only works on a secure page, so use https or localhost:

- **Test on your computer:** run `python -m http.server 8000` in this folder, then open http://localhost:8000
- **Host it free:** use Netlify (drag the folder onto app.netlify.com/drop while logged in) or GitHub Pages.

Location links only keep working while the site stays online at the same address, so host it at a permanent address (for example, by claiming the Netlify site).

## Limits

- Browsers can't send SMS or WhatsApp messages automatically. SafeHer opens the message with everything filled in, and you press Send.
- Tracking runs only while the page is open. Background tracking and automatic alerts would need a server, which is a good "future scope" point for a project report.
