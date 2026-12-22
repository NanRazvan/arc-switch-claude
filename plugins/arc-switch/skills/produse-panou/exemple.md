# Exemple complete

Cereri gata de urmat ca formă. **Produsele, codurile și culorile marcate „inventat” nu există**: nu le salva și nu le da ca răspuns. Valorile adevărate vin din `arc_panou` și de la om.

Fiecare cerere e scrisă cu `dryRun: true`. După „da”, trimiți exact aceeași cerere cu `dryRun: false`.

Cuprins: [1 Produs nou cu un finisaj nou](#1-produs-nou-cu-un-finisaj-nou) · [2 Finisaje noi la un produs](#2-doar-finisaje-noi-la-un-produs-care-există) · [3 Produs incomplet](#3-completezi-un-produs-incomplet) · [4 Brand nou](#4-brand-nou-cu-o-colecție) · [5 Culoare de piesă și modul](#5-culoare-de-piesă-și-modul-noi) · [6 Finisaj Vectis într-o serie](#6-finisaj-vectis-adăugat-la-o-serie) · [7 Ramă Vectis fotografiată](#7-ramă-vectis-fotografiată) · [8 Doză de pardoseală](#8-doză-de-pardoseală) · [9 Tastatură smart](#9-tastatură-smart) · [10 Poze din linkuri](#10-poze-din-linkuri)

## 1. Produs nou cu un finisaj nou

Inventat: produsul „Aura” (A14) și finisajul SG. Reale: brandul, colecția Edges, finisajul BB.

**Omul:** „Am primit de la Atelier Luxus o priză nouă, Aura. A14-121-BB și A14-121-SG. Pune-o în panou.”

**Claude** cheamă întâi:

```json arc_panou
{ "brand": "atelier-luxus" }
```

La Noor vede `codeExample`, de exemplu codul ARC `al-n12-120-bb`, codul producătorului `N12-120-BB`. Deci codul ARC = `al-` + codul producătorului, cu litere mici.

```json arc_verifica_coduri
{ "codes": ["A14-121-BB", "A14-121-SG", "al-a14-121-bb", "al-a14-121-sg"] }
```

**Claude:** „Am înțeles: o priză nouă, Aura, cu 2 coduri. Brandul Atelier Luxus și finisajul BB (Bronz „bouchonné”) există deja. O luăm pe rând, în 5 pași:
1. **Colecția**: de acolo ia produsul doza și montajul.
2. **Finisajul SG**, care e nou: clientul alege după culoare.
3. **Produsul și codurile**: ce vede clientul și ce comandă echipa.
4. **Pozele**, câte una pe cod.
5. **Pe site**, când îți place cum arată.

Nu salvez nimic fără acordul tău. **Pasul 1, colecția:** o pun în **Edges**, lângă Noor și Facet?”

**Omul:** „Da.”

**Claude:** „Am notat: Edges. **Pasul 2 din 5, finisajul SG.** Are nevoie de un nume, ca să-l recunoască clientul. Propun „Auriu satinat”, în engleză „Satin gold”. E bine?”

**Omul:** „Da, auriu satinat.”

**Claude:** „Notat. Tot la SG: din culoare se desenează mostra, adică bulina pe care apasă clientul. Ai codul ei de la producător, de forma #c2a368?”

**Omul:** „Nu o știu, pune tu.”

**Claude:** „Pun #c2a368 ca propunere, la filtrul „Auriu”, și îl las neconfirmat până îl verifici la producător. Salvez întâi finisajul, fiindcă produsul se leagă de el.” Apoi proba pentru bază:

```json arc_adauga_baza
{
  "dryRun": true,
  "items": [
    {
      "kind": "finisaj",
      "brand": "atelier-luxus",
      "code": "SG",
      "name": { "ro": "Auriu satinat", "en": "Satin gold" },
      "hex": "#c2a368",
      "filterColor": "auriu",
      "group": "metal"
    }
  ]
}
```

**Claude:** „Proba a trecut: un finisaj nou, SG, Auriu satinat / Satin gold, #c2a368. Îl salvez?” **Omul:** „Da.” Claude trimite aceeași cerere cu `dryRun: false`.

**Claude:** „Am salvat finisajul. **Pasul 3 din 5, produsul.** La celelalte produse Atelier Luxus, 121 e priză Schuko și 120 e franceză. Aura 121 e deci Schuko?”

**Omul:** „Da, schuko.”

**Claude:** „Notat. Mai am nevoie de descriere, adică textul de sub nume. Propun: „Priză din alamă masivă, cu margini subțiri. Se montează în doza rotundă obișnuită.” E corect?”

**Omul:** „Da.” La fel întreabă, pe rând, de detaliile tehnice și de preț; omul spune „nu le știu” și „fără preț”, iar Claude le trece la „de completat”. Apoi face proba produsului:

```json arc_adauga_produse
{
  "dryRun": true,
  "products": [
    {
      "brand": "atelier-luxus",
      "collection": "atelier-luxus-edges",
      "name": "Aura",
      "modelCode": "A14",
      "description": {
        "ro": "Priză din alamă masivă, cu margini subțiri. Se montează în doza rotundă obișnuită.",
        "en": "A solid brass socket with slim edges. Fits the standard round wall box."
      },
      "subtitle": { "ro": "priză din alamă masivă", "en": "solid brass socket" },
      "variantLabel": { "ro": "Finisaj", "en": "Finish" },
      "productTypes": ["prize"],
      "specs": [
        { "label": { "ro": "Material", "en": "Material" }, "value": { "ro": "Alamă masivă", "en": "Solid brass" } },
        { "label": { "ro": "Montaj", "en": "Mounting" }, "value": { "ro": "Îngropat, doză standard", "en": "Flush, standard back box" } }
      ],
      "codeDefaults": { "posts": 1, "orientation": "H", "devices": [{ "module": "priza-f" }] },
      "codes": [
        { "code": "al-a14-121-bb", "manufacturerCode": "A14-121-BB", "finish": "BB" },
        { "code": "al-a14-121-sg", "manufacturerCode": "A14-121-SG", "finish": "SG" }
      ]
    }
  ]
}
```

**Claude:** „Proba a trecut, nu am salvat încă nimic.

| Produs | Cod | Finisaj | Pe ramă |
|---|---|---|---|
| Aura (nou) | A14-121-BB | Bronz „bouchonné” | priză Schuko |
| | A14-121-SG | Auriu satinat | priză Schuko |

Va mai lipsi poza la ambele coduri, plus detaliile tehnice, când le afli. Salvez?”

**Omul:** „Da, e bine.” Claude salvează cu `dryRun: false`, apoi cere starea:

```json arc_produs_stare
{ "template": "atelier-luxus-aura" }
```

**Claude:** „Salvat: Aura, cu 2 coduri, ascuns de pe site. Mai e nevoie de poze, câte una pe cod. Deschide linkul de mai jos și trage acolo fișierele, numite după cod: `A14-121-BB.jpg`, `A14-121-SG.jpg`, apoi apasă butonul „Pune 2 poze”. Spune-mi «gata» după.” (Dă linkul `photoUpload` primit de la unealtă.)

**Omul:** „Gata.” Claude cheamă din nou `arc_produs_stare` și vede poza la ambele coduri.

**Claude:** „Nu mai lipsește nimic obligatoriu. Ar ieși mai bine cu o poză a prizei montate într-o cameră, dar se poate adăuga și mai târziu. Pun Aura pe site?” **Omul:** „Da, pune pe site.”

```json arc_pune_pe_site
{ "template": "atelier-luxus-aura", "onSite": true }
```

**Claude:** „Aura e pe site: (linkul paginii).”

## 2. Doar finisaje noi la un produs care există

Noor există; finisajele BM și LM există la brand. Codurile noi sunt inventate. La un produs care există trimiți doar colecția, numele, `slug` și ce adaugi: restul rămâne neatins.

```json arc_adauga_produse
{
  "dryRun": true,
  "products": [
    {
      "collection": "atelier-luxus-edges",
      "name": "Noor",
      "slug": "atelier-luxus-noor",
      "codeDefaults": { "posts": 1, "orientation": "H", "devices": [{ "module": "priza-e" }] },
      "codes": [
        { "code": "al-n12-120-bm", "manufacturerCode": "N12-120-BM", "finish": "BM" },
        { "code": "al-n12-120-lm", "manufacturerCode": "N12-120-LM", "finish": "LM" }
      ]
    }
  ]
}
```

Dacă Noor e deja pe site, spune: „Cele două coduri apar acolo imediat ce primesc poză.”

## 3. Completezi un produs incomplet

**Omul:** „Ce mai lipsește la Antica Old, cea neagră?” Sunt două șabloane numite „Antica Old”: îl alegi după cod sau slug.

```json arc_produs_stare
{ "code": "30.112.2" }
```

Să zicem că răspunsul arată lipsă subtitlul și detaliile tehnice (stare inventată).

**Claude:** „Antica Old neagră are nume, descriere, poză și cod. Obligatoriu nu lipsește nimic. Recomandat:
1. **Subtitlul**, lângă nume. Propun „întrerupător rotativ din ceramică” / „ceramic rotary switch”. E bine?
2. **Detaliile tehnice**. La cea albă scrie „Curent: 10 A / 250 V”. E la fel și la cea neagră?”

După răspuns, trimiți doar ce lipsea:

```json arc_adauga_produse
{
  "dryRun": true,
  "products": [
    {
      "collection": "alkri-antica",
      "name": "Antica Old",
      "slug": "antica-old-rotary-black-surface",
      "subtitle": { "ro": "întrerupător rotativ din ceramică", "en": "ceramic rotary switch" },
      "specs": [
        { "label": { "ro": "Curent", "en": "Rating" }, "value": { "ro": "10 A / 250 V", "en": "10 A / 250 V" } },
        { "label": { "ro": "Material", "en": "Material" }, "value": { "ro": "Ceramică", "en": "Ceramic" } }
      ]
    }
  ]
}
```

**Dacă un câmp e deja completat altfel**, proba îl pune la `kept`. Întrebi: „Acum subtitlul e «rotativ negru», eu propun «întrerupător rotativ din ceramică». Îl schimb?” Doar după „da”, o cerere numai cu acel câmp:

```json arc_adauga_produse
{
  "dryRun": true,
  "overwrite": true,
  "products": [
    {
      "collection": "alkri-antica",
      "name": "Antica Old",
      "slug": "antica-old-rotary-black-surface",
      "subtitle": { "ro": "întrerupător rotativ din ceramică" }
    }
  ]
}
```

Listele (`specs`, `devices`, `styles`) se înlocuiesc întregi: cu `overwrite`, trimiți lista completă, nu doar rândul nou.

## 4. Brand nou cu o colecție

Totul inventat: brandul „Nordika”, colecția „Fjord”, finisajele. Ordinea contează: brandul, apoi colecția, apoi finisajele. Un brand nou îl anunți și lui Razvan: pagina brandului se aranjează în panou.

```json arc_adauga_baza
{
  "dryRun": true,
  "items": [
    {
      "kind": "brand",
      "name": "Nordika",
      "pattern": "variante",
      "country": { "ro": "Danemarca", "en": "Denmark" },
      "website": "https://nordika.example",
      "tagline": { "ro": "Prize și întrerupătoare din aluminiu, simple.", "en": "Simple aluminium switches and sockets." },
      "story": {
        "ro": "Un atelier mic din Danemarca. Face prize și întrerupătoare din aluminiu, cu forme simple.",
        "en": "A small Danish workshop making simple aluminium switches and sockets."
      },
      "highlights": [
        { "ro": "Aluminiu masiv", "en": "Solid aluminium" },
        { "ro": "Pentru doza rotundă obișnuită", "en": "Fits the standard round box" }
      ]
    },
    {
      "kind": "colectie",
      "brand": "nordika",
      "name": "Fjord",
      "family": "electric",
      "styles": ["minimal"],
      "materials": ["aluminiu"],
      "rooms": ["living", "dormitor"],
      "wallBoxes": ["rotunda-germana"],
      "mountings": ["incastrat"],
      "classicSmart": ["clasic"]
    },
    {
      "kind": "finisaj",
      "brand": "nordika",
      "code": "AL",
      "name": { "ro": "Aluminiu natur", "en": "Natural aluminium" },
      "hex": "#c9cbcc",
      "filterColor": "argintiu",
      "finishType": "mat"
    },
    {
      "kind": "finisaj",
      "brand": "nordika",
      "code": "GR",
      "name": { "ro": "Grafit", "en": "Graphite" },
      "hex": "#4a4b4d",
      "filterColor": "gri",
      "finishType": "mat"
    }
  ]
}
```

După salvare, produsul. O colecție nouă primește singură adresa `brand-nume`, aici `nordika-fjord`. Brandul nou nu are încă o formă de cod: propui codul producătorului și ceri acordul o dată.

```json arc_adauga_produse
{
  "dryRun": true,
  "products": [
    {
      "collection": "nordika-fjord",
      "name": "Fjord 1",
      "description": { "ro": "Priză Schuko cu ramă din aluminiu.", "en": "Schuko socket with an aluminium frame." },
      "subtitle": { "ro": "priză din aluminiu", "en": "aluminium socket" },
      "productTypes": ["prize"],
      "codeDefaults": { "posts": 1, "orientation": "H", "devices": [{ "module": "priza-f", "color": "negru" }], "currency": "EUR" },
      "codes": [
        { "code": "FJ1-AL", "manufacturerCode": "FJ1-AL", "finish": "AL", "price": 48.5 },
        { "code": "FJ1-GR", "manufacturerCode": "FJ1-GR", "finish": "GR", "price": 48.5 }
      ]
    }
  ]
}
```

La final, primul produs al brandului pe site deschide și brandul, și colecția. Întrebi anume: „Nordika și colecția Fjord sunt ascunse. Le pun și pe ele pe site, odată cu Fjord 1?” După „da”:

```json arc_pune_pe_site
{ "template": "nordika-fjord-1", "onSite": true, "includeParents": true }
```

## 5. Culoare de piesă și modul noi

Inventat: culoarea „Șampanie” și modulul de priză cu USB-C. Le adaugi doar dacă omul spune că producătorul le are. Modulul folosește un desen pe care site-ul îl știe deja (`priza`). `configCode` se pune numai dacă modulul se alege în configurator și nu se mai schimbă după.

```json arc_adauga_baza
{
  "dryRun": true,
  "items": [
    {
      "kind": "culoare-piesa",
      "name": { "ro": "Șampanie", "en": "Champagne" },
      "nameFem": "Șampanie",
      "hex": "#d8c3a0",
      "filterColor": "auriu",
      "metal": true
    },
    {
      "kind": "modul",
      "name": { "ro": "Priză Schuko cu USB-C", "en": "Schuko socket with USB-C" },
      "productType": "prize",
      "drawing": "priza",
      "socket": "F",
      "feminine": true,
      "dataPorts": ["usb-c"],
      "hint": { "ro": "Priză obișnuită, cu încărcare pentru telefon.", "en": "A regular socket that also charges your phone." },
      "configCode": "priza-f-usb-c",
      "levers": "0"
    },
    {
      "kind": "serie",
      "name": "Round",
      "slug": "vectis-round",
      "modules": ["priza-schuko-cu-usb-c"],
      "socketColors": [{ "color": "sampanie" }]
    }
  ]
}
```

Ultimul rând le pune în seria Round. Fără el, ele există în bază, dar clientul nu le poate alege în configurator. La serie, modulul se scrie cu slug-ul lui, nu cu `configCode`. Seria e deja pe site: apar imediat după salvare.

## 6. Finisaj Vectis adăugat la o serie

Inventat: „Alamă periată”. Codul e al nostru, de forma `periat-…`, ca la celelalte finisaje Vectis. Lista seriei crește: ce e acum rămâne.

```json arc_adauga_baza
{
  "dryRun": true,
  "items": [
    {
      "kind": "finisaj",
      "brand": "vectis",
      "code": "periat-alama",
      "name": { "ro": "Alamă periată", "en": "Brushed brass" },
      "hex": "#b8995e",
      "filterColor": "auriu",
      "group": "periat",
      "finishType": "periat",
      "confirmed": true
    },
    { "kind": "serie", "name": "Round", "slug": "vectis-round", "frameFinishes": ["periat-alama"] },
    { "kind": "serie", "name": "Cube", "slug": "vectis-cube", "frameFinishes": ["periat-alama"] }
  ]
}
```

`confirmed: true` apare aici pentru că, în exemplu, omul a spus: „am verificat în catalogul Vectis, numele și culoarea sunt bune”. Fără fraza asta, câmpul nu se trimite. Întreabă în ce serii există finisajul; nu presupune că în toate.

## 7. Ramă Vectis fotografiată

Cod inventat, în forma celor reale (`vectis-cube-1-alb-maneta-alb`). O ramă reală, cu poză, e un cod cu `kind: "rama-configurata"` pe șablonul seriei. `devices` în ordinea de pe ramă, de la stânga la dreapta sau de sus în jos; suma lor e cât numărul de posturi.

```json arc_adauga_produse
{
  "dryRun": true,
  "products": [
    {
      "collection": "vectis-toggle-click",
      "name": "Round",
      "slug": "vectis-round",
      "codes": [
        {
          "code": "vectis-round-3v-tesit-periat-auriu-maneta-auriu-2priza-f-negru",
          "kind": "rama-configurata",
          "finish": "periat-auriu",
          "posts": 3,
          "orientation": "V",
          "edge": "tesita",
          "devices": [
            { "module": "maneta", "color": "auriu" },
            { "module": "priza-f", "color": "negru", "qty": 2 }
          ]
        }
      ]
    }
  ]
}
```

## 8. Doză de pardoseală

Produs inventat, în colecția reală Rond › Floor. La familia asta, codul are `outlets` (câte prize sau module încap), nu `posts` și `devices`.

```json arc_adauga_produse
{
  "dryRun": true,
  "products": [
    {
      "collection": "rond-floor",
      "name": "Floor Duo",
      "description": {
        "ro": "Două prize ascunse în podea, sub un capac rotund. Pentru mese în mijlocul camerei.",
        "en": "Two sockets hidden in the floor, under a round lid. For tables in the middle of the room."
      },
      "subtitle": { "ro": "doză de pardoseală cu 2 prize", "en": "floor box with 2 outlets" },
      "variantLabel": { "ro": "Capac", "en": "Lid" },
      "productTypes": ["pardoseala"],
      "codeDefaults": { "outlets": 2 },
      "codes": [
        { "code": "RF-DUO-BR", "finish": "auriu", "label": { "ro": "Alamă", "en": "Brass" } },
        { "code": "RF-DUO-SS", "finish": "argintiu", "label": { "ro": "Inox periat", "en": "Brushed stainless steel" } }
      ]
    }
  ]
}
```

Codul producătorului nu e completat la Rond în panou: dacă lista îl are, îl trimiți la `manufacturerCode`.

## 9. Tastatură smart

Produsul QPLATE există; finisajul și codurile sunt inventate. Finisajul se salvează întâi:

```json arc_adauga_baza
{
  "dryRun": true,
  "items": [
    {
      "kind": "finisaj",
      "brand": "alphaplate",
      "code": "ANT",
      "name": { "ro": "Antracit", "en": "Anthracite" },
      "hex": "#3b3d40",
      "filterColor": "gri"
    }
  ]
}
```

La `smart` (pe produs) spui ce sisteme și ce numere de taste există în total; pe fiecare cod, câte taste are el.

```json arc_adauga_produse
{
  "dryRun": true,
  "products": [
    {
      "collection": "alphaplate-qplate",
      "name": "QPLATE",
      "slug": "alphaplate-qplate",
      "productTypes": ["tastaturi-smart"],
      "smart": { "protocols": ["knx", "qbus"], "keys": "4, 8" },
      "codeDefaults": { "finish": "ANT", "protocols": ["knx", "qbus"], "backlight": true },
      "codes": [
        { "code": "QPLATE-4-ANT", "keys": 4, "label": { "ro": "Antracit, 4 taste", "en": "Anthracite, 4 keys" } },
        { "code": "QPLATE-8-ANT", "keys": 8, "label": { "ro": "Antracit, 8 taste", "en": "Anthracite, 8 keys" } }
      ]
    }
  ]
}
```

Eticheta nu e cerută aici de panou (numărul de taste diferă), dar ajută clientul să le deosebească. O tastatură poate sta pe site și fără coduri cu poză, dacă are sistemul, descrierea și tipul de produs; una nouă are totuși nevoie de un cod ca să se creeze.

## 10. Poze din linkuri

Linkuri inventate. Arăți întâi lista („Noor BM primește N12-120-BM.jpg …”), ceri „da”, apoi:

```json arc_adauga_poze
{
  "items": [
    {
      "url": "https://poze.example/noor/N12-120-BM.jpg",
      "target": "cod",
      "key": "al-n12-120-bm",
      "alt": { "ro": "Priză Noor în bronz mediu, din față", "en": "Noor socket in medium bronze, front view" }
    },
    {
      "url": "https://drive.google.com/file/d/EXEMPLU/view",
      "target": "galerie",
      "key": "atelier-luxus-noor",
      "alt": { "ro": "Priză Noor pe un perete verde, lângă o noptieră", "en": "Noor socket on a green wall, next to a nightstand" }
    },
    {
      "url": "https://poze.example/finisaje/BM.jpg",
      "target": "finisaj",
      "key": "atelier-luxus/BM",
      "alt": { "ro": "Mostră de bronz mediu", "en": "Medium bronze sample" }
    }
  ]
}
```

La `cod`, cheia e codul ARC exact, nu codul producătorului. Dacă unele poze nu merg, repeți doar pe acelea.
