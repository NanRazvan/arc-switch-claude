# Furnizori și documente

Ce e specific fiecărui furnizor și fiecărui fel de document. Regulile generale (ordinea în panou, denumirea automată, engleza, pozele) stau în SKILL.md; aici sunt doar indiciile.

O secțiune nouă se adaugă aici după ce a apărut un document real de la acel furnizor. Nu schimba regulile generale pentru un singur document. Ce scrie aici despre coduri e ce am văzut până acum: dacă documentul nou arată altfel, spune și întreabă, nu forța tiparul.

**Codul ARC, regula comună**: urmează forma codurilor care există deja la acel brand (caută 2–3 cu `arc_cauta`). Unde codurile existente sunt chiar codurile producătorului (Atelier Luxus, Brazier), folosește codul producătorului ca Cod ARC; codul propus automat de ecranul „Produs nou” (ex. `noor-bb`) se înlocuiește în tabel.

## Vectis (brand configurabil)

Vectis nu are „produse” fixe: clientul își compune rama în configurator. Ce primește Cătălin de la Vectis intră în alte locuri decât la ceilalți:

| Ce a venit | Unde intră |
|---|---|
| Finisaj nou de ramă | Baza › Finisaje (brand Vectis), apoi Configurator › Serii configurabile › seria › „Ce poate alege clientul” › Finisaje ramă |
| Modul nou (priză, buton, USB …) | Baza › Module, apoi seria › „Ce se poate pune pe ramă” |
| Culoare nouă de manetă sau priză | Baza › Culori piese, apoi seria (culorile manetelor / prizelor) |
| Poze cu rame reale | Catalog › Coduri produse › „Creați unul nou” (NU „Produs nou”): Tip „Ramă configurată”, șablonul seriei (ex. Vectis Round), finisajul, Detalii (posturi, orientare, margine, ce e pe ramă, cu culoarea piesei), poza |
| Serie nouă (ex. P1) | Serii configurabile + șablonul ei; se face rar, împreună cu Razvan (mărimi în mm, posturi, reguli) |

- `arc_catalog` îți dă seriile, modulele, finisajele și culorile Vectis de acum: compară lista furnizorului cu ele și marchează ce e nou.
- Ramele Vectis NU se găsesc cu `arc_cauta`; dublurile de rame fotografiate le verifică omul în Coduri produse (căutare după cod sau filtrul pe șablon).
- Codul ARC al ramelor fotografiate: ca la cele existente (întreabă omul un exemplu dacă nu-l are).
- Pozele: decupaje PNG transparente, din față; numele fișierului spune de obicei seria, posturile, finisajul. Citește-l și pune-l în coloana „Poză”.
- Fișierele DWG (desene tehnice) nu le poți citi: cere un PDF sau dimensiunile.

## Atelier Luxus (variante: un produs, mai multe finisaje)

- Colecții, ex. Edges și Heritage; modele Noor, Facet, Grace, Regent, Tiara, Carat, Hope. Verifică în panou în ce colecție e fiecare.
- Codul producătorului: `N12-120-BB` = cod șablon (`N12`, Noor) + aparatul și mărimea (`120`, `100LT` …) + codul finisajului (ultima bucată, `BB`). Literele din mijloc (C, K, R, LT …) merg la Detalii › Ce e pe ramă › „Variantă (din cod)”.
- Codul ARC = codul producătorului (așa sunt cele existente).
- „Cod șablon (producător)” pe șablon = prima bucată (`N12`): așa denumirea nu repetă codul.
- Finisajele: codul de două litere al producătorului (BB, BL, BM, BR, BZ, CF …). Unele coduri nu sunt confirmate încă (RB, VX, LG, PA): dacă apar, întreabă ce sunt; nu ghici numele.
- Pozele vin cu codul în numele fișierului, pe fundal alb, 4.000 px: bune, dar ideal decupate. Potrivește fiecare poză cu codul după nume și verifică vizual finisajul pe 2–3 mostre.

## Alkri (cod fix: un cod = un produs)

- Colecții: Antica (ceramică), Loftica (industrial, aparent), Gi Gambarelli (porțelan, cabluri textile, baze din lemn).
- Codurile arată ca `30.110.1`, `LF.300.2`, `00210`. La cele văzute, ultima cifră pare culoarea (`.1` alb, `.2` negru): confirmă cu omul înainte să o folosești la finisaj.
- Cablurile textile și rozetele sunt familia „Iluminat și accesorii”, nu aparataj electric: verifică familia colecției.
- Catalogul Alkri e mare (sute de coduri): propune omului să adauge întâi ce cer clienții, nu tot catalogul.

## Rond (variante)

- Colecții: Rond 3.0, Rond 2.0, Unifit, Floor (doze de pardoseală).
- Doza: „Doză specială” (doza proprie Rond; Unifit cu carotă Ø42). Pune-o pe colecție, nu pe fiecare produs.
- Variantele diferă des prin standardul prizei (franceză E, Schuko F) sau prin material (piatră), nu doar prin finisaj: folosește eticheta codului (ex. „Tip E (francez)”) și „Ce alege clientul” = „Standard priză”.
- Floor = familia „Doză de pardoseală” (câmpul: câte prize / module).

## Sumum (variante)

- Colecția Core: prize, butoane (Round, Pin, Hex), lumini, rame.
- Butoanele Round / Pin / Hex au același șablon și același finisaj: panoul cere **etichete diferite** pe coduri („Round”, „Pin”, „Hex”), altfel refuză („aceeași combinație”).
- Prizele cu decupaj rotund vin în Schuko (F), franceză (E), elvețiană (J): o etichetă pe standard.

## Alphaplate (sistem smart)

- Tastaturi QPLATE, KPLATE, HPLATE: familia „Tastatură smart” pe colecție.
- Pe șablon, tabul „Pagina de produs” › Casă inteligentă: Sisteme (KNX, Qbus, 230V), Număr de taste (ex. „2, 4, 6, 8”), linkul configuratorului producătorului.
- Pe cod, Detalii: Taste, Sisteme, Iluminată.
- Configurația exactă se face cu producătorul: pe site intră modelele și finisajele de bază, nu fiecare combinație de taste.

## Brazier

- Codul = cod model + cod finisaj, lipite (ex. `BZ1001BASICBE`); Codul ARC = același. Pe șablon, „Cod șablon (producător)” = codul modelului (ex. `BZ1001`), ca denumirea să nu-l repete.
- Variantele cu sufixul „-M” nu sunt lămurite: întreabă înainte să le adaugi.

## Felul documentului

### Listă de prețuri sau Excel de la furnizor

Un rând = un cod, de obicei. Găsește coloanele: cod, descriere, finisaj sau culoare, preț, unitate. Spune ce coloană ai folosit pentru ce. Prețul merge doar în tabul intern „Preț și stoc”, dacă omul îl vrea. Rândurile cu „discontinued”, „fuori produzione”, „épuisé” le marchezi, nu le adaugi.

### Catalog PDF

Citește tabelele pagină cu pagină; un produs are de obicei o poză, un cod de model și un tabel de finisaje sau variante. Descrierea pentru site o scrii tu, simplu (1–3 propoziții, fără jargon), din ce spune catalogul; detaliile tehnice (material, dimensiuni, IP, curent) merg la „Detalii tehnice”. Spune la ce pagină ai găsit fiecare produs.

### Poze (un dosar sau mai multe fișiere)

Potrivește fiecare poză cu un cod după numele fișierului; ce nu se potrivește, listează separat. Verifică: format (HEIC trebuie convertit), fundal (decupat sau alb), din față, mărime (minim 2.000 px pe latura lungă). O poză de ambient merge în galeria șablonului, nu pe cod. Pentru fiecare poză propune textul „Ce se vede în poză” (RO și EN).

### Mesaj sau email („a venit Noor în două finisaje noi”)

Puține date: fă tabelul cu ce reiese, iar restul (coduri, poze, descriere) trece la „Ce lipsește”. Nu completa coduri din memorie.
