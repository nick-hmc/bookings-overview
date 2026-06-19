# Machines reserveren — keuzeportaal

Een statische landingspagina voor het fablab waarmee studenten zelf een
machinecategorie kiezen en doorklikken naar de bijbehorende **Microsoft
Bookings**-reserveringspagina. Eén HTML-bestand, geen build, geen backend,
geen API of login.

## Hoe het werkt

De pagina toont een kaart per categorie (3D-printers, textielmachines, overige
machines, lasersnijders). Een klik opent de publieke Bookings-link van die
categorie in een nieuw tabblad, waar de student een vrij tijdslot boekt.
Reserveren gebeurt dus volledig in Bookings zelf — deze pagina is alleen het
keuzemenu ervoor.

## Configureren

Open `index.html` en vul in de `PAGES`-array per categorie de publieke
Bookings-link in bij `url`:

```js
const PAGES = [
  { name: "3D-printers",      color: "#1f6feb", url: "https://outlook.office365.com/owa/calendar/.../bookings/", icon: `...` },
  { name: "Textielmachines",  color: "#ef6c1a", url: "", icon: `...` },
  ...
];
```

Een lege `url` laat de kaart op *"Link nog invullen"* staan en maakt hem niet
klikbaar; zodra je een link invult wordt het automatisch een werkende knop.

### De publieke link vinden

In Microsoft Bookings, per gedeelde reserveringspagina:

- via de **Delen**-knop op de pagina, of
- **Reserveringspagina → publiceren** → link kopiëren.

De link ziet er ongeveer zo uit:
`https://outlook.office365.com/owa/calendar/<id>/bookings/`

## Aanpassen

- **Categorie toevoegen/verwijderen**: regel toevoegen aan/weghalen uit `PAGES`.
  Het grid schaalt automatisch mee.
- **Kleuren**: het `color`-veld per categorie (gebruikt voor icoon en accent).
- **Iconen**: het `icon`-veld bevat de SVG-paden (viewBox `0 0 48 48`).
- **Teksten/lettergroottes**: in de `:root`- en `<style>`-sectie bovenin.

## Hosten

Het is een los statisch bestand, dus elke van deze opties werkt:

- **Lokaal bekijken**: dubbelklik `index.html`.
- **GitHub Pages**: repo → Settings → Pages → bron op `main` / root.
- **Op een Pi / kioskscherm**: serveer de map met een statische server, bv.
  `npx serve` of `python3 -m http.server`, en open de pagina fullscreen:
  ```bash
  chromium-browser --kiosk --noerrdialogs http://localhost:3000
  ```

## Privacy

De pagina haalt geen data op en heeft geen toegang tot reserveringen of
persoonsgegevens — het zijn enkel statische links naar de Bookings-pagina's.

## Licentie

Intern gebruik HMC. Pas aan naar wens.
