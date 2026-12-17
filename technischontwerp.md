# Technisch ontwerp

| | |
| --- | --- |
| **Naam** | Nathan Cruz Martinez |
| **Klas** | SD3B |
| **Datum** | 17 december 2026 |
| **Versie** | beta-0.1 |

## Intro

Gemeente Zaanstad wordt een toegankelijk en informatieve website voor de bewoners van Zaanstad. Hier zul je informatie terecht zien zoals activiteiten, news berichten, documenten, contactgegevens en openingstijden voor het stadshuis. De site moet voldoen aan WCAG 2.1 AA en zal ook voor mobile first ontwikkelt worden.

## Tech stack

| Tech | Waarvoor |
| --- | --- |
| Next.JS | Framework waar bij ik gemakkelijk componenten kan hergebruiken doormiddel van React. |
| Tailwind CSS | Inline styling voor overzichtelijk opmaak. |
| TypeScript | Displayen van informatie vanuit een JSON bestand. |
| JSON | Waar ik de informatie in stop. |
| npm | Node Package Manager voor het runnen van mijn Next.JS app en ook uit eindelijk build maken. |
| Git | Versiebeheer |
| GitHub | Het presenteren van mijn source files en markdown files. |

## Sitemap (W.I.P)

```mermaid
flowchart TD
Home["Home page"] --> Activiteiten["Activiteiten"]
Home --> Artikelen["Artikelen"]
Artikelen --> Artikel["Artikel"]
Home --> Contact["Contact"]
Home --> Documenten["Documenten"]
Documenten --> Document["Vraag documenten op"]
Document --> Contact
Home --> Passport["Passport"]
Passport --> Contact
```

## Hosting

### Optie 1

Ik kan eenvouding een build maken met:

```console
npm run build
```

Hier mee krijg ik een build die ik dan gemakkelijk in filezilla kan stoppen op mijn eigen domein

### Optie 2

Ik kan ook via Next.JS zelf gratis hosting krijgen via Vercel waarmee ik mijn GitHub repository kan koppelen aan een branch. Hierdoor worden er automatisch tests gedaan en wordt de site gebouwt en online gezet.

## File structuur

```text
Gemeente-Zaanstad/
├── attachments/
│   └── wireframe.jpg
├── src/
│   ├── .next/           # build output
│   ├── app/             # application routes en pagina's
│   ├── node_modules/    # dependencies
│   ├── public/          # assets
│   ├── .gitignore
│   ├── AGENTS.md
│   ├── eslint.config.mjs
│   ├── next-env.d.ts
│   ├── next.config.ts
│   ├── package-lock.json
│   ├── package.json
│   ├── README.md
│   └── tsconfig.json
├── README.md
└── technischontwerp.md
```

## Data structuur (W.I.P)

De informatie die de site nodig gaat hebben gaat allemaal ingeladen worden vanuit een JSON bestand. Het structuur heb ik nog niet gemaakt maar zal komen in het midden van week 51.

## Vormgeving

### Color pallete

| Kleurfunctie | Light Mode (HEX) | Dark Mode (HEX) | Gebruik |
|---|---|---|---|
| Primary | `#D71920` | `#FF4B50` | Primaire knoppen, CTA's en accenten |
| Secondary | `#164B8C` | `#6BA6E8` | Navigatie, secundaire knoppen en links |
| Background | `#FFFFFF` | `#171B22` | Algemene pagina-achtergrond |
| Surface | `#F1F4F8` | `#252B33` | Cards, secties en contentblokken |
| Primary Text | `#252B33` | `#F5F6F8` | Koppen en standaardteksten |
| Secondary Text | `#505966` | `#C2C9D2` | Beschrijvingen en ondersteunende teksten |
| Border | `#D1D7DF` | `#414B58` | Randen, scheidingslijnen en invoervelden |
| Link | `#164B8C` | `#8AB9F0` | Hyperlinks en tekstlinks |
| Button | `#D71920` | `#FF4B50` | Primaire actieknoppen |
| Button Text | `#FFFFFF` | `#171B22` | Tekst op primaire actieknoppen |

Ik behoud rood en blauw als herkenbare merk kleuren. In dark mode gebruik ik een lichtere variant van de kleuren.

### Toegankelijkheidsrichtlijnen

| Onderdeel | WCAG-criterium | Niveau | Oplossing |
|---|---|---|---|
| Kleurcontrast | 1.4.3 Contrast (Minimum) | AA | Normale tekst minimaal 4,5:1 contrast. Grote tekst minimaal 3:1. |
| Kleurcontrast | 1.4.11 Non-text Contrast | AA | Knoppen, iconen en belangrijke interface-elementen minimaal 3:1 contrast. |
| Kleurcontrast | 1.4.1 Use of Color | A | Gebruik niet alleen kleur om informatie of fouten aan te geven. |
| Typografie | 1.4.4 Resize Text | AA | Tekst moet tot 200% vergroot kunnen worden zonder verlies van functionaliteit. |
| Typografie | 1.4.12 Text Spacing | AA | Ondersteun aangepaste regelafstand, letterafstand, woordafstand en alinea-afstand. |
| Mobiele toegankelijkheid | 1.3.4 Orientation | AA | Website moet werken in zowel portret- als landschapsmodus. |
| Mobiele toegankelijkheid | 1.4.10 Reflow | AA | Website moet zonder horizontaal scrollen werken bij 320 CSS-pixels breedte, behalve waar inhoud dit vereist. |
| Mobiele toegankelijkheid | 2.5.8 Target Size (Minimum) | AA | Interactieve elementen minimaal 24 × 24 CSS-pixels, met uitzonderingen. |
| Screenreader | 1.1.1 Non-text Content | A | Voorzie betekenisvolle afbeeldingen van beschrijvende alt-teksten. |
| Screenreader | 1.3.1 Info and Relationships | A | Gebruik correcte koppen, lijsten, labels en HTML-structuur. |
| Screenreader | 2.4.6 Headings and Labels | AA | Gebruik duidelijke koppen en labels. |
| Screenreader | 4.1.3 Status Messages | AA | Maak statusmeldingen toegankelijk zonder dat focus verplaatst hoeft te worden. |
| Semantische HTML | 1.3.1 Info and Relationships | A | Gebruik semantische elementen zoals header, nav, main, section en footer. |
| Semantische HTML | 2.4.2 Page Titled | A | Geef iedere pagina een duidelijke en unieke titel. |
| Semantische HTML | 2.1.1 Keyboard | A | Zorg dat alle interactieve elementen met het toetsenbord bedienbaar zijn. |
| Semantische HTML | 4.1.2 Name, Role, Value | A | Gebruik correcte namen, rollen en waarden voor interactieve elementen. |

## Tests

| Nr. | Test | Uitvoering | Verwacht resultaat | WCAG |
|---|---|---|---|---|
| 1 | Tekstcontrast | Controleer tekst met de WebAIM Contrast Checker. | Normale tekst heeft minimaal 4,5:1 contrast. | 1.4.3 |
| 2 | Groot tekstcontrast | Controleer grote koppen en teksten. | Grote tekst heeft minimaal 3:1 contrast. | 1.4.3 |
| 3 | Tekst vergroten | Zoom de browser naar 200%. | Alle tekst blijft leesbaar en functionaliteit blijft behouden. | 1.4.4 |
| 4 | Mobiele weergave | Open de website op 320 px breedte. | Geen onnodige horizontale scrollbalk. | 1.4.10 |
| 5 | Schermoriëntatie | Draai een mobiel apparaat van portret naar landschap. | De website blijft bruikbaar. | 1.3.4 |
| 6 | Afbeeldingen | Inspecteer afbeeldingen met een screenreader. | Betekenisvolle afbeeldingen hebben een beschrijvende alt-tekst. | 1.1.1 |
| 7 | Toetsenbord | Bedien de website uitsluitend met Tab, Enter en Spatie. | Alle interactieve onderdelen zijn bereikbaar en bedienbaar. | 2.1.1 |
| 8 | Focus | Navigeer met Tab door de website. | De geselecteerde knop of link is duidelijk zichtbaar. | 2.4.7 |
| 9 | HTML-structuur | Inspecteer de HTML met browser DevTools. | Correct gebruik van header, nav, main, footer en koppen. | 1.3.1 |
| 10 | Screenreader | Test de website met NVDA. | Knoppen, links, afbeeldingen en invoervelden worden begrijpelijk voorgelezen. | 4.1.2 |
