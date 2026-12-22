# Câmpurile, cu numele lor în unelte

Prima coloană: eticheta din panou, pe care o folosești cu omul. A doua: numele din cererea uneltei. „Obligatoriu” = panoul nu salvează fără el. „Automat” = nu se scrie. „Doar în panou” = nu trece prin Claude.

Textele cu două limbi se scriu `{ "ro": "…", "en": "…" }`. Legăturile (colecție, stil, modul …) se scriu cu slug-ul sau numele din `arc_panou`; slug-ul e mai sigur. Listele de mai jos sunt cele de acum: `arc_panou` are mereu varianta la zi.

Când se schimbă câmpurile (`lib/mcp/products/schemas.ts`, `payload/collections/catalog/`, `payload/collections/taxonomy/`, `payload/families/`), se actualizează și fișierul acesta.

# Baza: `arc_adauga_baza`

Fiecare rând din `items` are `kind`. Ce e nou cere câmpurile obligatorii; la ce există trimiți doar ce completezi.

## Brand (`kind: "brand"`)

| Câmp | În unealtă | Exemplu bun |
|---|---|---|
| Nume, obligatoriu | `name` | „Atelier Luxus” |
| Cod (în adresă) | `slug` | automat din nume: `atelier-luxus`; nu se schimbă după lansare |
| Tip de produse | `pattern` | `variante` (implicit): același produs, mai multe finisaje; `cod-fix`: un cod = un produs; `configurabil`: ramă + module; `sistem-smart` |
| Țara | `country` | „Belgia” / „Belgium” |
| Site producător | `website` | adresa întreagă, cu https |
| O frază (pe carduri) | `tagline` | „Prize și întrerupătoare din alamă masivă.” |
| Povestea | `story` | 2 sau 3 propoziții: cine sunt, ce fac, din ce |
| Puncte forte | `highlights` | „Alamă masivă”, „Finisat de mână” |
| Poza principală | `arc_adauga_poze`, `target: "brand"` | o poză de ambient |
| Prezentarea de pe pagina brandului | `arc_adauga_poze`, `target: "galerie-brand"` | 4 până la 8 poze mari, cele mai frumoase întâi |
| Cardurile și banda de pe pagina brandului | `arc_schimba_pagini`, `page: "pagina-brand"` | vezi [pagini.md](pagini.md) |

## Colecție (`kind: "colectie"`)

| Câmp | În unealtă | Exemplu bun |
|---|---|---|
| Brand, obligatoriu | `brand` | `atelier-luxus` |
| Nume, obligatoriu | `name` | „Edges”, fără brand |
| Adresă | `slug` | automat `brand-nume`: `atelier-luxus-edges` |
| Familie de produse, obligatoriu la una nouă | `family` | `electric` (prize, întrerupătoare, rame), `smart-keypad`, `floor-box`, `lighting`, `bath-tap`. Decide ce detalii au codurile; nu se mai schimbă cât colecția are coduri |
| Configurabilă | `configurable` | `true` doar la rame compuse de client (Vectis) |
| Stiluri | `styles` | `minimal`, `lux`, `colorat`, `retro`, `industrial`, `smart` |
| Materiale | `materials` | `alama`, `aluminiu`, `portelan`, `ceramica`, `plastic`, `sticla`, `lemn`, `piatra`, `otel` |
| Potrivit pentru (camere) | `rooms` | `living`, `dormitor`, `baie`, `bucatarie`, `hol` |
| Doze | `wallBoxes` | `rotunda-germana` (cea obișnuită la noi), `modulara-italiana`, `speciala` |
| Montaj | `mountings` | `incastrat`, `aparent`, `pardoseala`, `blat`, `accesoriu` |
| Clasic sau smart | `classicSmart` | `clasic`, `smart` |
| Descriere | `description` | 1 sau 2 propoziții |
| Variante și funcții | `functionsSummary` | „Prize, întrerupătoare cu manetă, butoane, USB” |
| Materiale și finisaje | `materialsSummary` | „Alamă masivă, 18 finisaje” |
| Date tehnice și compatibilitate | `techData` | „Doză rotundă Ø60, adâncime minimă 40 mm” |
| Prioritate, intern | `priority` | `mvp` (la lansare), `faza-2`, `faza-3` |
| Zona de preț, intern | `priceTier` | `€`, `€€`, `€€€`, `€€€€`, `de-stabilit` |
| Ce mai e de făcut, observații, interne | `todo`, `notes` | „De cerut poze de la furnizor.” |

Produsele moștenesc de la colecție stilurile, materialele, camerele, montajul, dozele și „clasic sau smart”. Completează-le bine aici și nu le mai repeți.

## Finisaj (`kind: "finisaj"`)

| Câmp | În unealtă | Exemplu bun |
|---|---|---|
| Brand, obligatoriu | `brand` | finisajele sunt pe brand: „Alb” la două branduri = două finisaje |
| Cod, obligatoriu | `code` | codul producătorului (`BB`) sau al nostru (`periat-auriu`) |
| Nume, română obligatoriu | `name` | „Alamă periată” / „Brushed brass” |
| Culoare | `hex` | `#e9c174`, mereu 6 cifre; din ea se desenează mostra |
| Familie de culoare (filtru) | `filterColor` | `alb`, `negru`, `gri`, `bej`, `auriu`, `cupru`, `bronz`, `argintiu`, `maro`, `colorat` |
| Grup | `group` | `baza` (mat), `periat`, `efect` (patină, de mână), `ral-ncs`, `metal` |
| Aspect | `finishType` | `mat`, `lucios`, `periat`, `patinat`, `texturat`, `ral-ncs` |
| Notă pentru client | `note` | „Lucrat manual, fiecare ramă e ușor diferită.” |
| Nume confirmat | `confirmed` | `true` doar când omul a verificat la producător; atunci sunt obligatorii și `hex`, și `filterColor` |
| Mostră | `arc_adauga_poze`, `target: "finisaj"` | cheia: `atelier-luxus/BB` |
| Textură (desen ramă) | `arc_adauga_poze`, `target: "textura"` | cheia: `atelier-luxus/BB`; o poză cu materialul, fără margini |

## Modul (`kind: "modul"`), doar la aparataj electric

| Câmp | În unealtă | Exemplu bun |
|---|---|---|
| Nume, obligatoriu | `name` | „Priză Schuko (F)” / „Schuko socket (F)” |
| Adresă | `slug` | automat din nume |
| Tip de produs, obligatoriu | `productType` | `prize` |
| Cum se desenează, obligatoriu | `drawing` | `maneta`, `maneta-dubla`, `clapeta`, `buton`, `buton-patrat`, `buton-rotund`, `buton-dot`, `variator`, `priza`, `rj45`, `tv`, `usb`, `modul` (generic), `capac` |
| Standard priză | `socket` | `F` (Schuko, România), `E` (franceză), `G` (britanică), `J` (elvețiană / italiană) |
| Substantiv feminin | `feminine` | `true` la „manetă”, „priză” (dă „priză neagră”); `false` la „buton” |
| Explicație pentru client | `hint` | „Aprinzi aceeași lumină din două locuri” |
| Cod în linkul configuratorului | `configCode` | `cap-scara`; doar dacă se alege în configurator; nu se mai schimbă |
| Manete / clape | `levers` | `"0"`, `"1"`, `"2"` (text) |
| Cum comută | `switchType` | `simplu`, `dublu`, `cap-scara`, `cruce`, `trei-pozitii`, `sonerie`, `jaluzele`, `buton` |
| Mufe | `dataPorts` | `rj45-5e`, `rj45-6`, `tv`, `sat`, `hdmi`, `rj11`, `usb-a`, `usb-c`, `usb-ac` |
| Protecție | `ipRating` | „IP44” |

Un desen care nu e în listă cere programator. Până atunci merge desenul `modul`, generic, dacă omul e de acord.

## Culoare de piesă (`kind: "culoare-piesa"`)

Culoarea manetei sau a inserției de priză, nu a ramei.

| Câmp | În unealtă | Exemplu bun |
|---|---|---|
| Nume, obligatoriu | `name` | „Auriu” / „Gold” |
| Adresă | `slug` | automat din nume |
| Forma la feminin | `nameFem` | „Aurie”, pentru „manetă aurie” |
| Culoare, obligatoriu | `hex` | `#b89a62` |
| Familie de culoare, obligatoriu | `filterColor` | `auriu` |
| Metalic | `metal` | `true` la auriu, crom |
| Mostră | `arc_adauga_poze`, `target: "culoare-piesa"` | cheia: adresa culorii |

## Rând într-o listă (`kind: "lista"`)

`list` e una dintre: `product-types`, `filter-colors`, `styles`, `materials`, `rooms`, `wall-boxes`, `mountings`, `classic-smart`. `name` obligatoriu, `slug` automat. `hint` (o explicație scurtă) merge la `product-types`, `styles`, `wall-boxes`, `mountings`, `classic-smart`. `hex` doar la `filter-colors`, unde e obligatoriu. `mood` (atmosfera, o frază) doar la `styles`; poza unui stil: `arc_adauga_poze`, `target: "stil"`.

Listele sunt filtrele site-ului: un rând nou apare acolo când are produse. Folosește întâi ce există și adaugă doar dacă omul e sigur că nimic nu se potrivește.

```json arc_adauga_baza
{
  "dryRun": true,
  "items": [{ "kind": "lista", "list": "materials", "name": { "ro": "Beton", "en": "Concrete" } }]
}
```

## Serie configurabilă (`kind: "serie"`)

La o serie existentă trimiți numele, `slug` și ce se adaugă. `frameFinishes`, `modules`, `leverColors` și `socketColors` **se adaugă** la cele de acum; scoaterea unui rând se face în panou.

| Câmp | În unealtă | Exemplu bun |
|---|---|---|
| Nume, obligatoriu | `name` | „Round” |
| Adresă | `slug` | `vectis-round` |
| Șablon, obligatoriu la una nouă | `template` | `vectis-round` |
| Cum aprinzi lumina, obligatoriu la una nouă | `actuation` | `maneta`, `clapeta`, `buton`, `rotativ`, `tactil` |
| Formă, obligatoriu la una nouă | `shape` | `rotunda`, `patrata`, `colturi-rotunjite`, `capsula`, `dreptunghiulara` |
| Orientări, obligatoriu la una nouă | `orientations` | `["orizontal", "vertical"]` |
| Posturi, minim și maxim | `gangsMin`, `gangsMax` | 1 și 5 |
| Un post, între doze (mm), obligatorii la una nouă | `moduleMm`, `pitchMm` | din fișa tehnică, ex. 80 și 71 |
| Grosime, rază colț (mm), capete rotunde | `thicknessMm`, `cornerMm`, `cornerFull` | din fișa tehnică |
| Lungimea reală pe posturi (mm) | `framesMm` | câte una pentru fiecare număr de posturi, sau niciuna |
| Adâncime doză | `boxDepth` | „43–61 mm” |
| Dimensiuni de confirmat | `sizesApprox` | `true` dacă nu sunt din fișa tehnică |
| Finisaje ramă, obligatoriu la una nouă | `frameFinishes` | codurile: `["periat-auriu", "negru"]` |
| Ce se poate pune pe ramă, obligatoriu la una nouă | `modules` | slug-urile modulelor care au `configCode`: `["intrerupator-simplu", "priza-f"]` |
| Culori manetă, culori capac priză | `leverColors`, `socketColors` | `[{ "color": "auriu" }]`; `hex` doar dacă nuanța diferă la seria asta |

O serie nouă se face împreună cu Razvan și se pune pe site din panou.

# Produse: `arc_adauga_produse`

## Șablon (un rând din `products`)

| Câmp | În unealtă | Exemplu bun |
|---|---|---|
| Colecție, obligatoriu | `collection` (și `brand`, dacă numele se repetă) | `atelier-luxus-edges` |
| Nume, obligatoriu | `name` | „Noor”, nu „Noor priză bronz” |
| Nume în engleză | `nameEn` | gol la nume proprii; „Reading lamp” la „Lampă de citit” |
| Adresă (în link) | `slug` | automat `brand-nume`: `atelier-luxus-noor`; trimite-l mereu la un produs existent |
| Cod șablon (producător) | `modelCode` | `N12` |
| Descriere pentru site | `description` | „Priză din alamă masivă, turnată și finisată de mână. Fiecare piesă e unică.” |
| Subtitlu | `subtitle` | „priză din alamă masivă” / „solid brass socket”: literă mică, fără punct |
| Ce alege clientul | `variantLabel` | „Finisaj”, „Standard priză”, „Capac” |
| Tip de produs | `productTypes` | `intrerupatoare`, `variatoare`, `prize`, `date-media`, `rame`, `tastaturi-smart`, `pardoseala`, `iluminat`, `montaj`. La `rame`, codurile fără module se numesc „ramă dublă” |
| Detalii tehnice | `specs` | Material: Alamă masivă; Montaj: Îngropat, doză standard; Curent: 16 A / 250 V |
| Stiluri, camere, materiale, montaj, doze, clasic sau smart | `styles`, `rooms`, `materials`, `mountings`, `wallBoxes`, `classicSmart` | gol = ca la colecție; doar dacă produsul e altfel |
| Casă inteligentă | `smart` | doar tastaturi: `{ "protocols": ["knx"], "keys": "2, 4, 6, 8" }`, plus `externalConfigurator`, linkul configuratorului producătorului |
| Observații interne | `notes` | „Prețul nou vine în ianuarie.” Nu apar pe site |
| Demonstrativ | `demo` | se trimite doar `false`, când omul confirmă că datele sunt cele reale |
| Poza principală | `arc_adauga_poze`, `target: "produs"` | rezerva paginii |
| În realitate (galerie) | `arc_adauga_poze`, `target: "galerie"` | piesa montată, într-o cameră |
| Pe site | `arc_pune_pe_site` | |
| Se potrivește cu | `related` | 2 până la 4 produse de cerut împreună, după adresă: la priza Antica, `["antica-toggle-white"]`. Le propui tu, cu motivul; se adaugă la cele de acum. Alege doar produse cu `onSite: true` în `arc_panou`: celelalte se salvează, dar clientul nu le vede până nu au pagină pe site. Se văd jos pe pagina produsului și în fereastra lui, în ordinea din panou, cel mult 8. Sub 4, pagina se completează singură cu produse în același stil; fereastra le arată doar pe cele alese. Legătura e într-un singur sens: la celălalt produs se pune separat. La o serie Vectis, apare pe toate paginile seriei, fără completare automată. O serie Vectis propusă la alt produs deschide configuratorul |
| Carduri în plus în catalog | `extraCards` | `[{ "code": "al-n12-120-bl" }]`: încă un card, cu alt finisaj al aceluiași produs; `photo` doar dacă vrei altă poză decât a codului |
| Desenul (cât nu sunt poze) | `illustration` | `{ "shape": "rotunda", "device": "priza" }`; `plate`, `accent`, `frame` sunt culori. `shape`: `rotunda`, `patrata`, `colturi-rotunjite`; `device`: `maneta`, `rotativ`, `clapeta`, `priza`, `buton`, `tastatura`, `doza-pardoseala`, `lampa` |
| Familii de culoare (filtru) | `filterColors` | gol = din finisajele codurilor; aproape mereu așa e bine |
| Disponibilitate, intern | `availability` | `stoc`, `la-comanda` (implicit), `personalizabil` |

O descriere bună spune ce e, din ce e făcut și la ce folosește. Slab: „Un produs premium de excepție, pentru cei mai exigenți clienți.”

## Cod (un rând din `codes`)

`codeDefaults` primește câmpurile care sunt la fel la toate codurile: detaliile, `finish`, `kind`, `currency`, `availability`. O valoare de pe cod câștigă.

| Câmp | În unealtă | Exemplu bun |
|---|---|---|
| Cod ARC, obligatoriu | `code` | `al-n12-120-bb`: unic, în forma codurilor existente la brand, nu se schimbă după lansare |
| Cod producător | `manufacturerCode` | `N12-120-BB`: exact ca la furnizor |
| Finisaj | `finish` | `BB` |
| Eticheta pe pagina produsului | `label` | gol = numele finisajului; „Pin”, „Franceză (E)” când diferă altceva |
| Tip | `kind` | `produs` (implicit); `rama-configurata` = ramă Vectis fotografiată; `rama`, `mecanism`, `maneta`, `accesoriu` = componente |
| Preț de listă, fără TVA | `price` | `89`, împreună cu moneda; intern |
| Monedă | `currency` | `EUR` sau `RON` |
| Disponibilitate | `availability` | `stoc`, `la-comanda`, `nu-se-mai-face` (scos din fabricație); intern |
| Observații | `notes` | „Producătorul nu îl mai face din nov. 2026 (lista 2027).” Interne |
| Poză | `arc_adauga_poze`, `target: "cod"` | fără ea clientul vede doar un desen sau o culoare |
| Denumire | automat | din șablon, finisaj, posturi și module |
| Brand, colecție, familie | automat | din șablon |
| Verificat | `verified` | `true` doar dacă omul a comparat codul cu piesa reală |
| Pe site (la un singur cod) | `onSite` | `false` ascunde doar codul acesta; la cererea omului |

Detaliile depind de familia colecției și nu se amestecă: `posts` la o doză de pardoseală e refuzat.

| Familia | Câmpuri | Exemplu bun |
|---|---|---|
| Aparataj electric | `posts` (1 până la 8), `orientation` (`H`, `V`), `edge` (`dreapta`, `tesita`), `devices` | 2 posturi, orizontal, manetă aurie + priză neagră |
| în `devices` | `module`, `color` (culoarea piesei), `qty`, `variant` (litera din codul producătorului: C, K, R, LT) | `{ "module": "maneta", "variant": "LT" }` |
| Tastatură smart | `keys`, `protocols` (`knx`, `qbus`, `230v`), `backlight` | 4 taste, KNX, iluminată |
| Doză de pardoseală | `outlets` | 2 |
| Iluminat și accesorii | `lightingKind` | `lampa`, `cablu`, `rozeta`, `altele` |
| Baterie de baie | `height` (`standard`, `high`), `handle` (`sus`, `lateral`, `fara`), `shape` (`rotunda`, `patrata`), `crystals` | înaltă, mâner lateral, rotundă |

La un cod electric nou fără `posts` și `orientation`, se pun singure 1 și orizontal.

Un cod apare pe site când are poză, e bifat „Pe site” (implicit da) și e pe un șablon pus pe site, cu colecția și brandul la fel.

# Poze: `arc_adauga_poze`

| Câmp | Ce pui |
|---|---|
| `url` | link https direct spre poză sau link Google Drive public |
| `photo` | în loc de `url`: numele fișierului, dacă poza e deja în panou (`arc_pagini`, `page: "poze"`) |
| `target` | `cod`, `produs` (poza principală), `galerie` („în realitate”), `brand`, `galerie-brand`, `finisaj` (mostra), `textura`, `culoare-piesa`, `stil`, `biblioteca` (doar o urcă, pentru [pagini.md](pagini.md)) |
| `key` | la `cod`: Codul ARC exact; la `produs` și `galerie`: adresa șablonului; la `brand` și `galerie-brand`: adresa brandului; la `finisaj` și `textura`: `brand/COD`; la `culoare-piesa` și `stil`: adresa lor; la `biblioteca`: numele dorit |
| `alt` | ce se vede, RO (obligatoriu la `url`) și EN: „Priză Noor din alamă, din față” / „Noor brass socket, front view” |

O poză are cel mult 25 MB. Una deja pusă se înlocuiește cu `overwrite: true`, doar cu acordul omului. Pozele de pe calculator sau telefon intră prin linkul din `arc_produs_stare`, numite după cod.

# În panou, dacă omul vrea să lucreze singur

Branduri și colecții › Branduri, Colecții · Catalog › Șabloane de produs, Coduri produse · Catalog › Șabloane de produs › „+ Produs nou (cu codurile lui)” · Baza › Finisaje, Module, Culori piese · Configurator › Serii configurabile · Pagini site › Poze. „Cum se face?” de pe fiecare ecran are pașii.
