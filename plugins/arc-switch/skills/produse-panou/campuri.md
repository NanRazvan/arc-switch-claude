# Câmpurile panoului, pentru produse

Etichetele de pe ecran (în română), cu numele din cod între paranteze, ca să le poți căuta în panou sau să vorbești cu Razvan. „Obligatoriu” = panoul nu salvează fără el. „Automat” = nu se scrie de mână.

Când se schimbă câmpurile în panou (`payload/collections/catalog/`, `payload/collections/taxonomy/`, `payload/families/`, `payload/lib/generate-product.ts`), se actualizează și fișierul acesta.

## Brand (Branduri și colecții › Branduri)

| Câmp | Ce scrii |
|---|---|
| Nume (`name`) | obligatoriu, ex. „Atelier Luxus” |
| Cod (în adresă) (`slug`) | se scrie singur din nume, ex. `atelier-luxus`; nu se schimbă după lansare |
| Țara (`country`), Site producător (`website`) | RO și EN pentru țară |
| Tip de produse (`pattern`) | obligatoriu: Configurabil (ramă + module), Variante (același produs, mai multe finisaje), Cod fix (un cod = un produs), Sistem smart |
| O frază (`tagline`), Povestea (`story`), Puncte forte (`highlights`) | RO și EN |
| Poze: Poza principală (`image`), Pagina brandului (`gallery`) | |
| Pe site (`onSite`) | bifat implicit |

## Colecție (Branduri și colecții › Colecții)

| Câmp | Ce scrii |
|---|---|
| Nume (`name`) | obligatoriu, ex. „Edges” |
| Brand (`brand`) | obligatoriu |
| Adresă (`slug`) | gol = automat `brand-nume` |
| Familie de produse (`family`) | obligatoriu: Aparataj electric, Tastatură smart, Doză de pardoseală, Iluminat și accesorii, Baterie de baie. Decide ce detalii au codurile; nu se mai schimbă cât colecția are coduri |
| Configurabilă (`configurable`) | doar ramele modulare (Vectis) |
| Stiluri, Materiale (filtru), Potrivit pentru (camere) | șabloanele le moștenesc |
| Descriere (`description`) | notă pentru echipă, NU apare pe site |
| Date tehnice: Doze (`wallBoxes`), Montaj (`mountings`), Clasic sau smart (`classicSmart`) | doza: rotundă (germană), modulară (italiană), specială; montaj: încastrat, aplicat, pardoseală, blat, accesorii |
| Date tehnice: texte (`functionsSummary`, `materialsSummary`, `techData`) | RO și EN |
| Pe site (`onSite`) | bifat implicit; o colecție nouă se poate lăsa debifată până e gata |

## Finisaj (Baza › Finisaje)

| Câmp | Ce scrii |
|---|---|
| Brand (`brand`) | obligatoriu; finisajele sunt pe brand (același „Alb mat” la două branduri = două finisaje) |
| Cod (`code`) | obligatoriu: codul producătorului (ex. BB, OR) sau al nostru (ex. `periat-auriu`) |
| Cheie (`key`) | automat: `brand/cod`, unică |
| Nume (`name`) | obligatoriu, RO și EN |
| Familie de culoare (filtru) (`filterColor`) | obligatorie dacă e „Nume confirmat”; ex. Auriu |
| Grup (`group`) | De bază (mat), Periat, Efect / patină, RAL / NCS, Metal |
| Aspect (`finishType`) | Mat, Lucios, Periat, Patinat, Texturat, RAL / NCS |
| Culoare (`hex`) | #rrggbb; obligatorie dacă e „Nume confirmat”; din ea se desenează mostra |
| Mostră (`swatch`), Textură (`texture`) | poze, opționale |
| Notă pentru client (`note`) | ex. „Lucrat manual, fiecare ramă e ușor diferită.” |
| Nume confirmat (`confirmed`) | după verificare în catalogul producătorului |

## Ecranul „Produs nou” (`/admin/produs-nou`)

Butonul „+ Produs nou (cu codurile lui)” deasupra tabelului Catalog › Șabloane de produs. Creează șablonul și toate codurile într-o singură operație (toate sau niciunul).

| Pas | Ce cere |
|---|---|
| 1 Produsul | Colecția (obligatoriu, grupate pe brand), Nume (obligatoriu; dedesubt apare adresa `/products/<nume>`), Nume în engleză (opțional), Tip de produs (bife), Descriere pentru site (doar română) |
| 2 Variantele | Finisaje (doar ale brandului colecției); la aparataj electric și Mărimi (posturi 1–5) și Orientare (una pentru toate codurile) |
| 3 Codurile | un rând pe combinație: Se creează (bifă), Variantă, Cod ARC (propus automat: `nume-[Np-]codfinisaj`, editabil), Cod producător |

Ce face singur: șablonul **ascuns** (`onSite: false`), codurile de tip „Produs” cu finisajul și, la aparataj electric, posturile și orientarea; denumirile o dată la final. Ce NU face: descrierea în engleză, pozele, modulele de pe ramă, detaliile tehnice, eticheta, prețul. Refuză dacă un cod există deja (și în coș) sau apare de două ori.

Adresa: generatorul o face din nume (`noor`), dar șabloanele existente au forma `brand-nume` (`atelier-luxus-noor`). Recomandat: aceeași formă; schimb-o pe șablon, câmpul „Adresă (în link)”, înainte să-l pui pe site.

## Șablon de produs (Catalog › Șabloane de produs)

| Tab | Câmp | Ce scrii |
|---|---|---|
| Despre produs | Nume (`name`) | obligatoriu în română; gol în engleză = ca în română |
| | Colecție (`collection`) | obligatoriu |
| | Cod șablon (producător) (`modelCode`) | ex. N12 (Noor), BZ1001 (Manhattan); ajută la denumire (nu repetă codul) |
| | Adresă (în link) (`slug`) | unică; doar litere mici, cifre, „-” |
| | Descriere pentru site (`description`) | 1–3 propoziții simple, RO și EN |
| | Stiluri, Camere, Materiale, Montaj, Doze, Clasic sau smart | gol = ca la colecție (apare „Moștenit de la colecția …”); completezi doar dacă produsul e altfel |
| | Se potrivește cu (`related`) | alte șabloane de propus alături |
| Poze | Poza principală (card) (`image`) | rezerva paginii când codurile n-au poze |
| | În realitate (galerie) (`gallery`) | poze de ambient și detalii; gol = pozele brandului |
| În catalog | Card în plus (`extraCards`) | încă un card al aceluiași produs, pe alt cod |
| Produse și legături | Coduri produse, Serii configurabile, Atenționări | liste, doar de citit; de aici deschizi fiecare cod |
| Pagina de produs | Subtitlu (`subtitle`) | RO și EN, ex. „priză din alamă masivă” |
| | Ce alege clientul (`variantLabel`) | ex. „Finisaj”, „Standard priză” |
| | Tip de produs (`productTypes`) | Întrerupătoare, Variatoare, Prize, Internet / TV / USB, Rame, Tastaturi smart, Prize în pardoseală, Iluminat & accesorii, Montaj. „Rame” schimbă denumirea codurilor fără module în „ramă dublă” etc. |
| | Familii de culoare (filtru) (`filterColors`) | gol = din finisajele codurilor |
| | Disponibilitate (intern) (`availability`), Demonstrativ (`demo`) | interne, nu apar pe site |
| | Detalii tehnice (`specs`) | perechi „Ce” / „Cum”, RO și EN, ex. „Material” / „Alamă masivă” |
| | Desenul (`illustration`) | formă, ce e pe placă, culori; doar când nu avem poze |
| | Casă inteligentă (`smart`) | doar tastaturi smart: Sisteme (KNX, Qbus, 230V), Număr de taste, Configuratorul producătorului (link) |
| Intern | Observații interne (`notes`) | nu apar pe site |
| dreapta | Pe site (`onSite`) | plus caseta care spune dacă apare și de ce nu |

## Cod produs (Catalog › Coduri produse)

| Tab | Câmp | Ce scrii |
|---|---|---|
| Produs | Cod ARC (`code`) | obligatoriu, unic; nu se schimbă după lansare |
| | Cod producător (`manufacturerCode`) | ex. N12-120-BB; apare în detaliile tehnice și în cererea de ofertă |
| | Tip (`kind`) | aproape mereu „Produs”; Vectis fotografiat: „Ramă configurată”; restul (ramă, mecanism, manetă, accesoriu) sunt componente |
| | Denumire (`title`) + Automată (`autoTitle`) | AUTOMAT; „Automată” rămâne bifată |
| | Eticheta pe pagina produsului (`label`) | gol = numele finisajului; obligatorie în practică când două coduri au aceeași combinație |
| | Șablon de produs (`template`) | gol = cod „Fără șablon”, nu apare pe site |
| | Finisaj (`finish`) | doar finisajele brandului |
| | Detalii (`attributes`), după familia colecției | Aparataj electric: Posturi (1–8), Orientare (H / V), Margine (dreaptă / teșită), Ce e pe ramă (Modul, Culoare piesă, Câte, Variantă din cod, ex. C, K, R, LT). Tastatură smart: Taste, Sisteme, Iluminată. Doză de pardoseală: câte prize. Baterie baie: înălțime, mâner, formă, cristale. Iluminat: felul |
| | Poză (`image`) | fără ea codul nu apare pe site |
| Preț și stoc | Preț de listă (fără TVA), Monedă (EUR / RON), Disponibilitate | interne, nu apar pe site |
| | Verificat (`verified`) | după ce totul corespunde piesei reale |
| | Observații Cătălin (`notes`) | |
| Intern | Observații (noi) (`internalNotes`) | |
| | Brand, Colecție, Familie | AUTOMAT, din șablon |

Când apare un cod pe site: bifat „Pe site”, are poză, are șablon, iar șablonul, colecția și brandul sunt pe site și nimic nu e în coș.

## Modul (Baza › Module) și Culoare piesă (Baza › Culori piese)

Doar pentru aparataj electric. Modulul: numele (RO și EN), Tip de produs, Cum se desenează (doar desenele pe care le știe site-ul: manetă, clapetă, buton, variator, priză, internet, TV, USB, modul, capac …; un desen nou cere programator), Standard priză, Substantiv feminin (pentru denumire: „manetă aurie”, „buton auriu”). Culoarea piesei: numele, Forma la feminin, Familie de culoare, Metalic.

## Poză (Pagini site › Poze)

JPG, PNG, WebP, AVIF. Se încarcă direct din câmpul de poză al formularului (trage fișierul) sau aici. „Ce se vede în poză” (`alt`): o frază, RO și EN. Înlocuiești fișierul aici și se schimbă peste tot unde e folosit.
