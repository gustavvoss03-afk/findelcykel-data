# Elcykelpriser i Danmark – åbne data fra Find Elcykel

Priser og tekniske data for elcykler hos danske webshops, indsamlet af [Find Elcykel](https://findelcykel.dk/).

Udtræk: 1. december 2026. De nyeste tal ligger altid på [findelcykel.dk/prisindeks](https://findelcykel.dk/prisindeks/) og [findelcykel.dk/statistik](https://findelcykel.dk/statistik/).

## Filer

| Fil | Indhold | Rækker |
|---|---|---|
| `prisindeks.csv` | Prishistorik: én række, hver gang en model får en ny pris | 400 |
| `statistik.csv` | Aktuelt katalog: én række pr. model med pris og specifikationer | 345 |

### prisindeks.csv

| Kolonne | Betydning |
|---|---|
| `dato` | Dato for prisen (ÅÅÅÅ-MM-DD). Første række pr. model er første måling |
| `model` | Modelnavn |
| `maerke` | Mærke |
| `type` | city, ladcykel, mtb, trekking, sport m.fl. |
| `butik` | Butikken, prisen er aflæst hos |
| `pris_dkk` | Pris i danske kroner inkl. moms |

Perioden er 3. november – 1. december 2026.

### statistik.csv

| Kolonne | Betydning |
|---|---|
| `model`, `maerke`, `type` | Som ovenfor |
| `motor` | center, nav eller ukendt |
| `batteri_wh` | Batteriets kapacitet i wattimer |
| `vaegt_kg` | Vægt i kg |
| `raekkevidde_km` | Oplyst rækkevidde i km |
| `butik` | Butik |
| `pris_dkk` | Seneste pris i danske kroner inkl. moms |
| `pris_tjekket` | Dato for seneste pristjek |

## Hvad tallene dækker

- 345 elcykler fra 10 danske butikker i Find Elcykels udvalg. Det er ikke hele det danske marked.
- Kun almindelige elcykler med hjælp op til 25 km/t. Speed pedelecs er ikke med.
- Priserne aflæses dagligt fra butikkernes sider og produktfeeds.
- Specifikationerne kommer fra butikkerne og producenterne. Et tomt felt betyder, at tallet ikke er oplyst eller ikke er entydigt.

## Licens

[CC BY 4.0](LICENSE). Du må frit bruge, dele og bearbejde tallene, også kommercielt, når du angiver kilden:

> Kilde: Find Elcykel, https://findelcykel.dk/statistik/

---

# E-bike prices in Denmark – open data from Find Elcykel

Prices and specifications for e-bikes sold by Danish web shops, collected by [Find Elcykel](https://findelcykel.dk/), a Danish e-bike comparison site.

Snapshot: 1 December 2026. Current figures: [findelcykel.dk/prisindeks](https://findelcykel.dk/prisindeks/) and [findelcykel.dk/statistik](https://findelcykel.dk/statistik/).

- `prisindeks.csv`: price history, one row each time a model gets a new price (3 November – 1 December 2026, 400 rows).
- `statistik.csv`: current catalogue, one row per model with price, motor type, battery (Wh), weight (kg) and stated range (km), 345 rows.

Coverage: 345 pedal-assist e-bikes (up to 25 km/h) from 10 Danish shops in Find Elcykel's selection, not the whole Danish market. Prices are in DKK including VAT. Specifications come from the shops and manufacturers; an empty field means the figure was not stated or was ambiguous.

Licensed under [CC BY 4.0](LICENSE). Please credit: Find Elcykel, https://findelcykel.dk/statistik/
