# Paginile site-ului: `arc_pagini` și `arc_schimba_pagini`

Pozele de inspirație, prima pagină, filtrele de la Produse, paginile de brand și atenționările pentru client. Exemplele marcate „inventat” nu există.

## Ce e altfel decât la produse

- La produse completezi ce e gol. Aici **ce trimiți înlocuiește ce era**, iar clientul vede în câteva secunde.
- Mereu în ordinea asta: `arc_pagini` (cum e acum) › lămurești ce vrea omul, câte un lucru pe mesaj › `arc_schimba_pagini` cu `dryRun: true` › arăți `changes` (`now` = acum, `after` = după) › „Salvez?” › după „da”, aceeași cerere cu `dryRun: false` › dai linkul din `link`.
- Trimiți doar ce se schimbă. Ce nu trimiți rămâne.
- O cerere se salvează toată sau deloc.
- Spune omului ce dispare: dacă în `now` e un rând care nu mai e în `after`, îl numești. „Scot Alkri de pe prima pagină. E bine?”

## Pozele pe care le folosești

O pagină folosește doar poze **deja urcate în panou**, după numele fișierului (`noor-living.webp`).

- **Omul are pozele pe calculator**: îi dai linkul `upload` din `arc_pagini` (`page: "poze"`). Acolo apasă „Încărcare în masă”, trage pozele, scrie la fiecare ce se vede în ea și salvează. Apoi le găsești cu `arc_pagini`, `page: "poze"`: cele mai noi vin primele.
- **Omul are un link**: `arc_adauga_poze`, `target: "biblioteca"`, `key` = numele dorit. Răspunsul dă numele fișierului, în `photo`.
- **Poza decupată** (`cutout`): produsul singur, fără fundal, PNG sau WebP transparent. E obligatorie la o ramă Vectis și la un cod fără poză; altfel se ia poza codului.

## Inspirație (`page: "inspiratie"`)

Poze din case reale, cu produsele care se văd în ele. Clientul apasă pe produs și ajunge la el.

| Întrebi | Câmp | De ce |
|---|---|---|
| Ce poză? | `photo` | o cameră adevărată, minimum 1.600 px |
| Cum îi spunem? | `title` (RO și EN) | scurt și concret: „Alamă în living” |
| Ce cameră e? | `rooms` | clientul filtrează după cameră |
| Ce produse se văd? | `products` | fiecare cu `code` (codul ARC, finisajul exact) sau `frame` (ramă Vectis) |
| O punem pe site? | `onSite` | una nouă pornește ascunsă; `true` doar după un „da” separat |

La o ramă Vectis, omul o compune pe `/ro/configurator` și îți trimite linkul paginii: îl pui întreg la `frame`. La o poză existentă trimiți `slug` și doar ce se schimbă; `products` e mereu lista întreagă. Ordinea pozelor se schimbă din panou, trăgând rândurile.

```json arc_schimba_pagini
{
  "dryRun": true,
  "items": [
    {
      "page": "inspiratie",
      "title": { "ro": "Alamă în living", "en": "Brass in the living room" },
      "photo": "noor-living.webp",
      "rooms": ["living"],
      "products": [{ "code": "al-n12-120-bb" }]
    }
  ]
}
```

(`noor-living.webp` e inventat.)

## Prima pagină (`page: "prima-pagina"`)

- **Mozaicul** are 8 locuri cu formă fixă: 1, 4, 7 și 8 sunt late, 2, 3, 5 și 6 înalte. O poză înaltă într-un loc lat se taie mult: spune-i omului. Trimiți doar locurile schimbate, cu slug-ul pozei din Inspirație. O poză stă într-un singur loc: ca să schimbi două între ele, trimiți ambele locuri.
- **Brandurile**: `brands` e lista întreagă, în ordinea de pe pagină. Ce nu e în ea dispare de pe prima pagină, nu și din catalog.

```json arc_schimba_pagini
{
  "dryRun": true,
  "items": [{ "page": "prima-pagina", "mosaic": [{ "slot": 3, "photo": "dormitor-lemn-cupru" }] }]
}
```

## Pagina Produse (`page: "pagina-produse"`)

| Omul vrea | Câmp |
|---|---|
| să pornească sau să oprească un filtru, să-i schimbe titlul | `filters`: `{ "filter": "box", "enabled": false }` sau `"title": { "ro": "…", "en": "…" }` |
| altă ordine a filtrelor | `order`: cele care vin primele; restul rămân după ele |
| câte produse pe pagină, cât de mari | `perPage` (6 până la 96), `density` (`mari`, `normal`, `mici`) |
| „Poate te interesează” | `maybeLike`, `maybeLikeCount` (4 până la 12) |

Filtrele: `type` (Ce cauți?), `color` (Culoare), `shape` (Forma ramei), `size` (Mărimea ramei), `brand` (Brand), `box` (Tip doză), `mount` (Montaj), `usage` (Clasic sau smart).

## Pagina unui brand (`page: "pagina-brand"`)

- **Cardurile de colecții** (`collections`): `collection` sau `template` (un produs în loc de colecție), nume pe card, o frază, poză.
- **Banda care se rulează** (`band`): produse cu `code` sau `frame`, plus `mm`, latura scurtă, ca toate să apară la aceeași scară (Vectis 94, Atelier Luxus 86).
- `collectionsMode` și `bandMode`: `adauga` (implicit, la sfârșit), `scoate`, `inlocuieste` (lista trimisă e toată lista, în ordinea ei; un rând existent își păstrează textele și poza).
- Prezentarea cu poze mari: `arc_adauga_poze`, `target: "galerie-brand"`.

```json arc_schimba_pagini
{
  "dryRun": true,
  "items": [{ "page": "pagina-brand", "brand": "atelier-luxus", "bandMode": "scoate", "band": [{ "code": "al-n12-120-bb" }] }]
}
```

## Atenționări pentru client (`arc_adauga_baza`, `kind: "atentionare"`)

Un mesaj scurt care apare la toate produsele legate de el: „Priză franceză, nu Schuko”. Cele existente: `arc_pagini`, `page: "atentionari"`. Uită-te întâi acolo: poate lipsește doar o legătură.

| Întrebi | Câmp |
|---|---|
| Ce trebuie să știe clientul? | `title` (scurt) și `message` (1 sau 2 propoziții), RO și EN |
| E o verificare înainte de comandă sau doar bine de știut? | `level`: `atentie` sau `info` |
| Unde apare? | măcar una: `brands`, `collections`, `templates`, `modules`, `finishes` (ca `brand/COD`); se adaugă la cele de acum |
| O arătăm pe site? | `onSite`: una nouă pornește ascunsă |

```json arc_adauga_baza
{
  "dryRun": true,
  "items": [
    {
      "kind": "atentionare",
      "title": { "ro": "Lucrat manual", "en": "Hand-finished" },
      "message": { "ro": "Patina se aplică de mână, deci fiecare piesă e ușor diferită.", "en": "The patina is applied by hand, so every piece differs slightly." },
      "level": "info",
      "finishes": ["atelier-luxus/BB"]
    }
  ]
}
```

## Ce rămâne în panou

Ordinea pozelor de inspirație, ștergerea unei poze sau a unei atenționări, datele firmei, emailurile, conturile și programările.
