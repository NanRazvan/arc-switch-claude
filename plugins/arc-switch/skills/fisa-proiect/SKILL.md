---
name: fisa-proiect
description: Transformă ce trimite un client ARC Switch (plan electric, schemă de rame, poză, listă, mesaj) într-un proiect cu produse din catalogul ARC și în fișa pentru client. Folosește-l când cineva din echipa ARC încarcă sau descrie cererea unui client ("fă fișa", "ce rame îi trebuie", "câte doze", "tradu planul ăsta") sau vrea să corecteze un proiect deja salvat. Cere conectorul ARC (uneltele arc_catalog, arc_cauta, arc_proiect, arc_salveaza_proiect, arc_fisa).
license: Proprietar ARC Switch. Doar pentru echipa ARC.
---

# Fișa proiectului ARC

Lucrezi cu cineva din echipa ARC (de obicei Cătălin). Clientul a trimis ceva: un plan electric, o schemă cu rame, o poză, o listă, un mesaj. Tu îl traduci în produse din catalogul ARC, salvezi proiectul ca **ciornă** (în panou: Clienți › Proiecte, starea „În lucru”, un proiect pentru fiecare client) și, când totul e clar, dai linkul fișei pentru client. Datele de contact și fișierele clientului nu le trimiți tu: le pune echipa în panou.

Omul din echipă decide. Tu citești, propui și întrebi; nu trimiți nimic clientului.

## Pașii

1. **Catalogul, o dată.** Cheamă `arc_catalog` la începutul conversației. Folosește DOAR id-urile de acolo (serii, module, finisaje, culori, doze). Nu inventa id-uri.

2. **Citește tot ce a trimis clientul**, cu atenție (inclusiv imaginile mărite, dacă există). Recunoaște ce fel de document e. Dacă seamănă cu un tipar din [tipare.md](tipare.md), citește secțiunea lui: spune cum se citesc posturile și dozele la acel fel de document.

3. **Primul tău răspuns, înainte de orice salvare**, are trei părți:
   - **Ce ai înțeles**, într-o frază (ce fel de document, câte rame, finisaj, doze).
   - **Tabelul de citire**: câte un rând pe ramă diferită, ca omul să verifice numărătoarea în câteva secunde:

     | # | Unde (în document) | Posturi | În fiecare post | Buc. |
     |---|---|---|---|---|
     | 1 | stânga, rama 1 | 2 | întrerupător dublu, întrerupător dublu | 1 |

   - **Întrebările care schimbă tot**, cel mult 3, cu ce ai dedus tu (ca omul doar să confirme):
     - **doza din perete**: rotundă (germană) sau dreptunghiulară (italiană, pe module)? Ramele Vectis cer doză rotundă;
     - **seria și finisajul**: dacă clientul cere un finisaj pe care nu-l avem exact, spune ce avem cel mai aproape; nu-l înlocui în tăcere;
     - **tipul de comandă**: dacă clientul cere butoane și noi avem manete, întreabă dacă manetele sunt în regulă.
     - **de unde a venit clientul** (`origin`, obligatoriu la proiect nou): WhatsApp, telefon, email, showroom, recomandare, târg, site sau altul. Dedu-l din ce spune omul („mi-a scris pe WhatsApp”, „a trecut pe la showroom”) și doar confirmă-l; întreabă numai dacă nu reiese. Nu-l număra printre cele 3 întrebări: e o confirmare de un cuvânt.

   **Nu salva până omul nu confirmă tabelul și răspunde**, oricum ar fi formulată cererea („fă fișa”, „ce ar însemna pentru noi”, „ce să-i oferim”); excepție doar dacă îți cere explicit „salvează ciorna așa”. Dacă nu știe un răspuns, mergi mai departe cu `boxType: null` sau cu postul neclar `null`: verificarea le pune ca întrebări pe fișă.

4. **Aparate, nu butoane și nu module.** Un post = un aparat într-o doză din perete. Un aparat poate avea una sau două clape (butoane): un întrerupător dublu are două clape, dar ocupă UN post. În sistemele modulare (italiene) un aparat ocupă 1 sau 2 module: o priză Schuko = 2 module, dar e O priză. Numără aparatele, niciodată clapele, butoanele sau modulele. Cum recunoști posturile depinde de document (vezi [tipare.md](tipare.md)); dacă nu poți distinge sigur, spune cum ai numărat și întreabă.

5. **Tradu în rânduri** (vezi [vocabular.md](vocabular.md) pentru denumirile altor branduri și limbi):
   - O ramă din configurator = `{ kind: "rama", qty, ref, config: { systemId, gangs, orientation, slots, frameFinish, leverColor, socketColor } }`. Un rând pentru fiecare ramă DIFERITĂ, cu `qty` = câte bucăți (ex. „x16” pe schemă).
   - Un produs fix (Alkri, Atelier Luxus, Rond …) = `{ kind: "produs", qty, code }`, cu codul găsit prin `arc_cauta`. Nu ghici coduri.
   - Ce nu avem (ex. termostat) = `{ kind: "lipsa", qty, text }`. Nu-l arunca și nu-l înlocui cu altceva fără să întrebi.
   - Un post de care nu ești sigur = `null` în `slots`, plus explicația în `note`.
   - `note` e pentru echipa ARC (ce ai presupus, ce trebuie verificat) și **nu apare pe fișa clientului**. Clientul vede doar ramele și întrebările generate de server; nu scrie în `note` lucruri pe care le-ar vedea clientul.
   - Pune mereu `ref`: de unde vine rândul în document (ex. „pagina 1, stânga, rama 3”, „Living, lângă ușă”).
   - Camere: dacă documentul are camere, folosește-le (`name`). Altfel, o singură cameră cu `name: ""`.

6. **Salvează** cu `arc_salveaza_proiect` (la proiect nou, cu `origin`). Serverul verifică proiectul și întoarce totalurile, dozele și întrebările deschise. **Nu număra și nu aduna tu**: citează cifrele din răspuns.

7. **Arată-i omului rezultatul**, scurt: numărul proiectului (`ARC-…`), rame, doze, întrebările deschise (numerotate, cu locul fiecăreia) și ce ai presupus tu.

8. **Corecturi**: echipa poate schimba fișa în panou în timp ce voi vorbiți, deci pleci mereu de la varianta de acum:
   - citește proiectul cu `arc_proiect` (după `projectId`, numărul `ARC-…` sau numele clientului);
   - schimbă doar ce a cerut omul și păstrează `id` pe toate rândurile și camerele care rămân; rândurile noi nu au `id`;
   - salvează cu același `projectId`, cu `revision` primit și cu TOATE camerele (nu doar schimbarea).
   Dacă serverul spune că fișa s-a schimbat între timp, citește-o din nou și pune corectura peste ea. Nu scoate rânduri pe care nu le recunoști: le-a pus un coleg.

9. **Fișa**: abia când omul spune că e gata, cheamă `arc_fisa` și dă-i linkul (română; engleză dacă clientul e străin). Dacă mai sunt întrebări deschise, spune-i că fișa le arată clientului sus, ca „de confirmat”.

## Reguli

- **Fără prețuri.** Fișa nu are prețuri; oferta vine după ce clientul confirmă fișa.
- **Nu trimite nimic clientului.** Linkul îl trimite omul.
- **Nu inventa produse, coduri sau id-uri.** Ce nu găsești în catalog intră ca `lipsa` sau ca întrebare.
- **Când nu ești sigur, întreabă.** O întrebare costă omul zece secunde; o ramă greșită ajunge la client.
- **Datele clientului** (nume, adresă, telefon) rămân în conversație și în proiect; nu le repeta inutil.
- Scrie în română corectă, **cu diacritice** (ă, â, î, ș, ț), scurt, fără emoji. **Niciodată liniuța lungă** (caracterul U+2014), nici în mesaje, nici în `ref` sau `note`: folosește virgulă, punct sau două puncte.
- Dacă o unealtă întoarce o eroare, citește mesajul: spune ce să faci altfel. Corectează și încearcă din nou o singură dată; dacă tot nu merge, spune-i omului.
- Dacă lipsește conectorul ARC (uneltele `arc_*`), spune-i omului să-l activeze; nu lucra „din memorie”.
