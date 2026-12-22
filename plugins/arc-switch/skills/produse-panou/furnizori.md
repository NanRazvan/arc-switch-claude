# Furnizori și documente

Ce e specific fiecărui furnizor și fiecărui fel de document. Regulile generale (pașii, proba, denumirea automată, engleza, pozele) stau în SKILL.md; aici sunt doar indiciile.

O secțiune nouă se adaugă aici după ce a apărut un document real de la acel furnizor. Nu schimba regulile generale pentru un singur document. Ce scrie aici despre coduri e ce am văzut până acum: dacă documentul nou arată altfel, spune și întreabă, nu forța tiparul.

**Codul ARC, regula comună**: urmează forma codurilor care există deja la acel brand (`codeExample` din `arc_panou` cu brandul). Codul exact al furnizorului merge la `manufacturerCode`. Formele de acum:

| Brand | Cod ARC | Cod producător |
|---|---|---|
| Atelier Luxus | `al-n12-120-bb` | `N12-120-BB` |
| Brazier | `BZ1001BASICBE` | același |
| Rond | `R2-USBC-BK` | necompletat |
| Sumum | `SU-HEX` | necompletat |
| Alkri | `LF.510.2` | necompletat |
| Vectis, rame fotografiate | `vectis-cube-1-alb-maneta-alb` | necompletat |

La un brand nou, propune codul producătorului exact cum e scris, cu majusculele lui, fără prefix. Arată regula omului o dată, cu un exemplu.

## Vectis (brand configurabil)

Vectis nu are „produse” fixe: clientul își compune rama în configurator. Ce vine de la Vectis intră în alte locuri decât la ceilalți:

| Ce a venit | Unde intră |
|---|---|
| Finisaj nou de ramă | `arc_adauga_baza`: `finisaj` (brand `vectis`), apoi `serie` cu `frameFinishes`, pentru fiecare serie care îl are |
| Modul nou (priză, buton, USB …) | `modul`, cu `configCode`, apoi `serie` cu `modules` |
| Culoare nouă de manetă sau priză | `culoare-piesa`, apoi `serie` cu `leverColors` sau `socketColors` |
| Poze cu rame reale | `arc_adauga_produse` pe șablonul seriei (ex. `vectis-round`): un cod cu `kind: "rama-configurata"`, finisajul, posturile, orientarea, marginea, ce e pe ramă cu culoarea piesei; apoi poza |
| Serie nouă (ex. P1) | șablonul, apoi `serie`; se face rar, împreună cu Razvan (mărimi în mm, posturi, reguli) |

- `arc_panou` cu brandul `vectis` îți dă toate finisajele lui, iar `arc_catalog` ce se poate alege acum în fiecare serie: compară lista furnizorului cu ele și marchează ce e nou. Exemplele 5, 6 și 7 din [exemple.md](exemple.md) sunt pentru Vectis.
- Seriile Vectis sunt deja pe site: ce adaugi la ele apare în configurator imediat după salvare. Întreabă în ce serii există finisajul sau modulul.
- Ramele Vectis NU se găsesc cu `arc_cauta`: dublurile le verifici cu `arc_verifica_coduri`.
- Codul ARC al ramelor fotografiate: ca la cele existente: seria, posturile (`1`, `2h`, `3v`), `tesit` dacă marginea e teșită, finisajul, ce e pe ramă.
- Pozele: decupaje PNG transparente, din față; numele fișierului spune de obicei seria, posturile, finisajul. Citește-l și potrivește-l cu codul.
- Fișierele DWG (desene tehnice) nu le poți citi: cere un PDF sau dimensiunile.

## Atelier Luxus (variante: un produs, mai multe finisaje)

- Colecții, ex. Edges și Heritage; modele Noor, Facet, Grace, Regent, Tiara, Carat, Hope. `arc_panou` cu brandul spune în ce colecție e fiecare.
- Codul producătorului: `N12-120-BB` = cod șablon (`N12`, Noor) + aparatul și mărimea (`120`, `100LT` …) + codul finisajului (ultima bucată, `BB`). Literele din mijloc (C, K, R, LT …) merg în `devices`, la `variant`. La cele din panou, `120` e priză franceză (E) și `121` e priză Schuko (F).
- Codul ARC NU e codul producătorului: e `al-` + codul producătorului cu litere mici. `N12-120-BB` are Codul ARC `al-n12-120-bb`, iar `N12-120-BB` merge la `manufacturerCode`. Excepție: litera din paranteză trece la sfârșit, `R12-100L(B)-BR` e `al-r12-100l-br-b`.
- „Cod șablon (producător)” (`modelCode`) = prima bucată: `N12`.
- Finisajele: codul de două litere al producătorului (BB, BL, BM, BR, BZ, CF …). Unele nu au încă un nume adevărat („Cod RB (de confirmat)”; la fel VX, LG, RA, HC): dacă apar, întreabă ce sunt; nu ghici numele. Când omul îl află, îl schimbi pe finisaj, cu acordul lui pentru `overwrite`.
- Pozele vin cu codul în numele fișierului, pe fundal alb, 4.000 px: bune, dar ideal decupate. Potrivește fiecare poză cu codul după nume și verifică vizual finisajul pe 2 sau 3 mostre.

## Alkri (cod fix: un cod = un produs)

- Colecții: Antica (ceramică), Loftica (industrial, aparent), Gi Gambarelli (porțelan, cabluri textile, baze din lemn).
- Codurile arată ca `30.110.1`, `LF.300.2`, `00210`. La cele văzute, ultima cifră pare culoarea (`.1` alb, `.2` negru): confirmă cu omul înainte să o folosești la finisaj.
- Cablurile textile și rozetele sunt familia „Iluminat și accesorii”, nu aparataj electric: verifică familia colecției.
- Catalogul Alkri e mare (sute de coduri): propune omului să adauge întâi ce cer clienții, nu tot catalogul.
- Același nume apare la mai multe șabloane („Antica Old”, „Loftica”): trimite mereu `slug`.

## Rond (variante)

- Colecții: Rond 3.0, Rond 2.0, Unifit, Floor (doze de pardoseală).
- Doza: „Doză specială” (doza proprie Rond; Unifit cu carotă Ø42). Pune-o pe colecție, nu pe fiecare produs.
- Variantele diferă des prin standardul prizei (franceză E, Schuko F) sau prin material (piatră), nu doar prin finisaj: folosește eticheta codului (`label`, ex. „Franceză (E) · în piatră”) și „Ce alege clientul” (`variantLabel`) = „Standard priză”.
- Floor = familia „Doză de pardoseală”: pe cod, `outlets` (câte prize sau module). Vezi exemplul 8 din [exemple.md](exemple.md).

## Sumum (variante)

- Colecția Core: prize, butoane (Round, Pin, Hex), lumini, rame.
- Butoanele Round / Pin / Hex au același șablon și același finisaj: panoul cere **etichete diferite** pe coduri („Round”, „Pin”, „Hex”), altfel refuză („aceeași combinație”).
- Prizele cu decupaj rotund vin în Schuko (F), franceză (E), elvețiană (J): o etichetă pe standard.

## Alphaplate (sistem smart)

- Tastaturi QPLATE, KPLATE, HPLATE: familia „Tastatură smart” pe colecție.
- Pe șablon, `smart`: sistemele (KNX, Qbus, 230V; obligatorii pentru site), numerele de taste (ex. „2, 4, 6, 8”), linkul configuratorului producătorului.
- Pe cod: `keys`, `protocols`, `backlight`. O tastatură poate sta pe site și fără coduri cu poză. Vezi exemplul 9 din [exemple.md](exemple.md).
- Configurația exactă se face cu producătorul: pe site intră modelele și finisajele de bază, nu fiecare combinație de taste.

## Brazier

- Codul = cod model + cod finisaj, lipite (ex. `BZ1001BASICBE`); Codul ARC = același. Pe șablon, `modelCode` = codul modelului (ex. `BZ1001BASIC`), ca denumirea să nu-l repete.
- Variantele cu sufixul „-M” nu sunt lămurite: întreabă înainte să le adaugi.

## Felul documentului

### Listă de prețuri sau Excel de la furnizor

Urmează [excel.md](excel.md): potrivirea coloanelor, baza întâi, o încercare pe 2 sau 3 produse, apoi loturi.

### Catalog PDF

Citește tabelele pagină cu pagină; un produs are de obicei o poză, un cod de model și un tabel de finisaje sau variante. Descrierea pentru site o scrii tu, simplu (1 până la 3 propoziții, fără jargon), din ce spune catalogul; detaliile tehnice (material, dimensiuni, IP, curent) merg la `specs`. Spune la ce pagină ai găsit fiecare produs.

### Poze (un dosar sau mai multe fișiere)

Potrivește fiecare poză cu un cod după numele fișierului; ce nu se potrivește, listează separat și propune numele corect. Pozele trimise în conversație nu trec prin conector: omul le trage în pagina din linkul dat de `arc_produs_stare`. Verifică: format (HEIC trebuie convertit), fundal (decupat sau alb), din față, mărime (minim 2.000 px pe latura lungă). O poză de ambient merge în galeria șablonului, nu pe cod. La pozele din linkuri propune textul `alt` (RO și EN).

### Mesaj sau email („a venit Noor în două finisaje noi”)

Puține date: uită-te întâi la produs cu `arc_produs_stare`, propune ce reiese, iar restul (coduri, poze, descriere) trece la „ce lipsește”. Nu completa coduri din memorie.
