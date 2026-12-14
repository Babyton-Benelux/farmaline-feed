# farmaline-feed – instructies voor Claude

Lees dit eerst bij elke sessie. Eigenaar: Joris (Babyton Benelux). Communiceer in het Nederlands.

## Wat is dit
Een automatische productfeed van Babyton voor Farmaline: prijs en voorraad per product als CSV. Deze repo is alleen een doorgeefluik. Hij haalt de feed elk halfuur op uit de Babyton-Shopify en bewaart hem als `farmaline.csv`, op een vast adres.
- De repo is **openbaar**. Zet hier niets vertrouwelijks in.

## Structuur
| Bestand | Rol |
| --- | --- |
| `farmaline.csv` | De feed. **Wordt elk halfuur automatisch overschreven. Nooit met de hand aanpassen.** |
| `.github/workflows/feed.yml` | GitHub Action "Farmaline feed": elke 30 minuten, en ook handmatig te starten (`workflow_dispatch`). |
| `README.md` | Alleen een titel. |

## Hoe de feed werkt
1. De Action haalt `https://www.babyton.be/collections/all?view=farmaline` op. Die URL toont het alternatieve template `collection.farmaline` uit het **Shopify-thema van babyton.be**. Dat template maakt de CSV.
2. De Action controleert de feed. Bij een fout stopt hij en blijft de vorige `farmaline.csv` staan.
3. Is de feed in orde en is er iets veranderd, dan commit `feed-bot` met de boodschap "Feed update" en pusht naar `main`.

Gevolg:
- **De inhoud van de feed pas je aan in Shopify, niet hier.** Prijzen, voorraad, SKU's en EAN's komen uit de producten in Shopify. Welke kolommen en producten erin komen, bepaalt het template `collection.farmaline` in het thema.
- **Wordt het thema van babyton.be vervangen of opnieuw gepubliceerd, dan moet `collection.farmaline` mee in het nieuwe thema.** Anders geeft de URL geen CSV meer en stopt de feed met bijwerken.

## Formaat (exact zo, puntkomma als scheiding)
```
sku;product-id;product-id-type;price;quantity;state;taxrate
BT-SHAMP;8684375309061;EAN;10.50;10;11;21
```
- `sku`: alleen hoofdletters, cijfers en koppeltekens.
- `product-id`: EAN met 8 tot 14 cijfers. `product-id-type` is altijd `EAN`.
- `price`: punt als decimaalteken, altijd 2 decimalen (bv. `10.50`).
- `quantity`: voorraad als geheel getal.
- `state` is altijd `11`, `taxrate` is altijd `21`.

## Controles in de Action (niet afzwakken zonder overleg)
- **Minstens 50 regels met `;EAN;`.** Anders: "Feed onvolledig, niet bijgewerkt". Nu staan er 60 producten in de feed. Zakt het aantal onder de 50, dan blijft de feed op de oude stand staan.
- **Elke regel moet exact aan het formaat hierboven voldoen.** Eén product met een SKU met kleine letters of een spatie, een ontbrekende EAN of een prijs zonder 2 decimalen blokkeert de **hele** update ("Foute regel in feed, niet bijgewerkt").
- Faalt de Action, kijk dan in GitHub bij Actions welke regel de fout gaf, en los die op in Shopify of in het template.

## Werkwijze
- Pas `feed.yml` alleen aan op vraag van Joris. Maak per wijziging een aparte commit met een duidelijke Nederlandse omschrijving.
- `feed-bot` pusht tot elk halfuur naar `main`. Haal dus altijd eerst de laatste versie binnen voor je zelf iets pusht.
- Test een wijziging aan `feed.yml` door de Action handmatig te starten (Actions → Farmaline feed → Run workflow) en het resultaat na te kijken.
