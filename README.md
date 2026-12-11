# Chaldeeuwse Kerk Sint-Efrem Mechelen

Website en app van de parochie: mistijden, liturgische kalender met lezingen, homilieën, gebeden, sacramenten, aanvragen, donaties en de voorbereiding op de eerste communie.

- `index.html` – de volledige parochiesite (één bestand)
- `communie.html` – dezelfde app, maar die opent meteen bij de communievoorbereiding, met een eigen icoon (voor de kinderen)
- `manifest.webmanifest`, `manifest-communie.webmanifest`, `sw.js`, `icons/` – installeerbaar als app, werkt offline
- `agenda.ics`, `communie.ics` – kalenders om op te abonneren
- `404.html`, `.nojekyll` – nodig voor GitHub Pages

## Publiceren met GitHub Pages (gratis)

1. Ga op GitHub naar deze repository (Abunadavid/abunadavid.github.io) → **Settings** → **Pages**.
2. Kies bij *Source*: **Deploy from a branch**, branch **main**, map **/ (root)**, en klik **Save**.
3. Na een minuut of twee staat de site op **https://abunadavid.github.io/** en de communie-app op **https://abunadavid.github.io/communie.html**.

Let op: met een gratis GitHub-account werkt Pages alleen als de repository **openbaar** is (Settings → General → Danger Zone → Change visibility). In deze repository staan alleen de bestanden van de website zelf, geen persoonsgegevens. Met GitHub Pro (betalend) kan de repository privé blijven.

Eigen domeinnaam (bv. sint-efrem.be): vul die in bij Settings → Pages → *Custom domain* en volg de uitleg van GitHub voor de DNS-instellingen bij je domeinregistrar.

## Nieuws en activiteiten zelf aanpassen

Nieuws en activiteiten kunnen uit een Google Sheet komen, zodat je ze zonder programmeren kunt aanpassen:

1. Importeer `Sint-Efrem nieuws en activiteiten.xlsx` in Google Sheets (Bestand → Importeren).
2. Bestand → Delen → **Publiceren op internet** → kies het tabblad **Nieuws** en de indeling **CSV** → Publiceren. Kopieer de link. Doe hetzelfde voor **Activiteiten**.
3. Plak beide links in `index.html` bij `const FEED={nieuws:'',activiteiten:''}` (of bezorg ze aan Claude).

Daarna verschijnt elke nieuwe regel binnen enkele minuten op de site.
