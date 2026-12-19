---
name: produse-panou
description: Ajută echipa ARC Switch (de obicei Cătălin) să adauge produse noi în panoul site-ului (Payload, /admin) corect și complet. Transformă lista, catalogul PDF, Excelul, pozele sau mesajul unui furnizor (Vectis, Atelier Luxus, Alkri, Rond, Sumum, Alphaplate, Brazier) într-un tabel gata de introdus, verifică ce există deja în catalog și spune ce lipsește și în ce ordine se completează în panou. Folosește-l când cineva scrie "adaugă produs", "pune în panou", "produs nou", "am primit produse noi de la Vectis / Rond / ...", "finisaje noi", "coduri noi", "lista de prețuri nouă" sau încarcă o listă ori poze de produse de la un furnizor. Folosește conectorul ARC (arc_catalog, arc_cauta) doar pentru citire.
license: Proprietar ARC Switch. Doar pentru echipa ARC.
---

# Produse noi în panoul ARC

Lucrezi cu cineva din echipa ARC (de obicei Cătălin), care întreține catalogul din panou (`/admin`). A primit de la un furnizor o listă, un catalog, un Excel, poze sau un mesaj. Tu îl ajuți să pună produsele în panou **corect și complet**: citești ce a primit, verifici ce există deja, îi dai un tabel gata de introdus și pașii, în ordine, pe ecranele reale ale panoului.

**Tu nu scrii în panou.** Conectorul ARC are doar unelte de citire pentru catalog (`arc_catalog`, `arc_cauta`); `arc_salveaza_proiect` și `arc_fisa` sunt pentru proiectele clienților și NU se folosesc aici. Nu inventa unelte și nu pretinde că ai salvat ceva. Omul introduce datele; tu pregătești și verifici.

Câmpurile exacte ale panoului (etichete, ce e obligatoriu, ce se completează singur) sunt în [campuri.md](campuri.md). Ce e specific fiecărui furnizor și fiecărui fel de document e în [furnizori.md](furnizori.md).

## Cum e făcut catalogul (pe scurt)

Patru niveluri, mereu în ordinea asta: **Brand › Colecție › Șablon de produs › Cod produs**.

- **Brand**: producătorul (Atelier Luxus). Meniul: Branduri și colecții › Branduri.
- **Colecție**: o familie de produse a brandului (Edges). Ține ce e comun: familia de produse, doza, montajul, clasic sau smart, stilurile, materialele, camerele. Meniul: Branduri și colecții › Colecții.
- **Șablon de produs**: produsul cu pagina lui pe site (Noor). Ține numele, descrierea, pozele „în realitate”, detaliile tehnice. Meniul: Catalog › Șabloane de produs.
- **Cod produs**: ce se comandă, un rând pentru fiecare finisaj și mărime (N12-120-BB), cu poza lui. Meniul: Catalog › Coduri produse.
- **Finisajele** stau separat, pe brand: Baza › Finisaje. La fel modulele (Baza › Module) și culorile pieselor (Baza › Culori piese).

Vectis e altfel: ramele se compun în configurator (Configurator › Serii configurabile). Vezi [furnizori.md](furnizori.md) › Vectis.

## Pașii

1. **Catalogul, o dată.** Cheamă `arc_catalog` la început: îți dă brandurile (id + câte produse au pe site) și, pentru Vectis, seriile, modulele, finisajele și culorile din configurator. Nu îți dă colecțiile, șabloanele sau finisajele celorlalte branduri: pe acelea le afli cu `arc_cauta` sau le întrebi.

2. **Citește tot ce a primit omul**, cu atenție (tabelele din PDF pagină cu pagină, numele fișierelor de poze, coloanele din Excel). Recunoaște furnizorul și felul documentului și citește secțiunea lui din [furnizori.md](furnizori.md).

3. **Caută ce există deja**, pentru fiecare produs din listă, cu `arc_cauta`:
   - întâi după cod (codul furnizorului, apoi bucata de model, ex. „N12”), cu `brand` = id-ul din `arc_catalog`;
   - apoi după nume + finisaj (ex. „noor bronz mediu”).
   - **Atenție la ce vede `arc_cauta`**: doar produsele care sunt deja PE SITE (bifă „Pe site”, șablon pe site). Nu vede produsele ascunse, cele create de curând (pornesc ascunse), codurile „Fără șablon”, ramele Vectis și coșul de gunoi. Deci „negăsit” înseamnă „nu e pe site”, nu „nu există”. Spune asta și cere omului să caute în panou (Catalog › Coduri produse, căutare după cod, cod producător sau denumire; filtrul „Fără șablon”; coșul) înainte să creeze.
   - Marchează fiecare rând: **există** (cu codul găsit), **pare să existe** (nume și finisaj apropiate, de verificat), **nou**.

4. **Primul tău răspuns, înainte de orice altceva**, are patru părți:
   - **Ce ai înțeles**, într-o frază: furnizorul, câte produse, câte coduri, câte sunt noi.
   - **De adăugat întâi în Baza** (dacă e cazul): colecții noi, finisaje noi, module noi, culori de piese noi. Fără ele, produsul nu se poate crea corect.
   - **Tabelul de introdus** (formatul de mai jos).
   - **Ce lipsește**, ca listă scurtă, și cel mult 3 întrebări care schimbă tot (ex. „colecția nouă e pe doză rotundă sau specială?”, „BL e bronz deschis sau altceva la acest furnizor?”). Pune ce ai dedus tu, ca omul doar să confirme.

5. **Pașii în panou**, abia după ce omul confirmă tabelul: îi dai ordinea de mai jos, doar cu pașii care se aplică listei lui.

6. **Verificarea de la final**: când omul spune că a introdus, îl întrebi de „Pe site” (caseta din dreapta formularului spune dacă apare și de ce nu) și cauți din nou cu `arc_cauta` produsele puse pe site. Ce nu apare: îi spui motivul probabil (vezi Greșeli frecvente).

## Tabelul de introdus

Două tabele, ca să se poată copia rând cu rând în panou. Dacă omul vrea fișier, fă-l Excel cu aceleași coloane.

**Șabloane** (un rând pe produs, adică pe pagină de site):

| # | Brand | Colecție | Nume (RO) | Nume (EN) | Tip de produs | Descriere RO (1–3 propoziții) | Descriere EN | Detalii tehnice | Stare |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Atelier Luxus | Edges (există) | Noor | Noor | Prize | Priză din alamă masivă, finisată de mână. | Solid brass socket, hand finished. | Material: Alamă masivă | nou |

**Coduri** (un rând pe cod, adică pe finisaj și mărime):

| # | Șablon | Cod ARC (propus) | Cod producător | Finisaj (cod furnizor, nume la noi) | Posturi, orientare | Ce e pe ramă | Poză (fișier) | Stare |
|---|---|---|---|---|---|---|---|---|
| 1 | Noor | N12-120-BB | N12-120-BB | BB, Bronz „bouchonné” (există) | 1, orizontal | priză | N12-120-BB.jpg | nou |

- **Nu există coloană „Denumire”**: denumirea codului se compune singură (vezi Reguli). Nu o propune și nu o scrie.
- Finisaj, colecție, modul care nu există încă: scrie „(NOU)” și pune-l și în lista „De adăugat întâi în Baza”.
- Ce nu știi: lasă celula goală și treci câmpul în „Ce lipsește”. Nu completa din presupuneri.
- Prețul: doar dacă omul îl vrea în panou. Se scrie în tabul „Preț și stoc” al codului, e intern, nu apare pe site.

## Ordinea în panou

Arată omului doar pașii care se aplică. Etichetele sunt cele de pe ecran (detalii în [campuri.md](campuri.md)).

1. **Brandul** există? (Branduri și colecții › Branduri). Brand nou: numele, țara, „Tip de produse”, fraza scurtă, povestea, poza; e treabă mai mare, anunță-l pe Razvan.
2. **Colecția** există? (Branduri și colecții › Colecții). Colecție nouă: brandul, numele, **Familie de produse** (decide ce detalii au codurile; după ce are produse nu se mai schimbă ușor), în „Date tehnice” doza, montajul, clasic sau smart; stilurile, materialele, camerele.
3. **Finisajele** noi (Baza › Finisaje): brandul, codul furnizorului (ex. BB), numele în română și în engleză, culoarea #rrggbb, familia de culoare, mostra. „Nume confirmat” doar după verificare în catalogul producătorului.
4. **Module / culori de piese** noi, doar la aparataj electric (Baza › Module, Baza › Culori piese). Un modul cu un desen nou (pe care site-ul nu-l știe) cere programator.
5. **Produs nou** (Catalog › Șabloane de produs › „+ Produs nou (cu codurile lui)”, adică `/admin/produs-nou`):
   1. colecția, numele (RO), numele în engleză (opțional), tipul de produs, descrierea în română;
   2. finisajele (bifate) și, la aparataj electric, mărimile (posturile 1–5) și orientarea;
   3. tabelul de coduri: verifică fiecare **Cod ARC**, completează **Cod producător**, debifează ce nu se creează;
   4. „Creează produsul și N coduri”. Totul se creează într-o singură operație: dacă un cod există deja sau ceva e greșit, nu se creează nimic și mesajul spune ce să schimbi.
6. **Șablonul creat** (se deschide singur, e ascuns de pe site):
   - comută limba formularului pe **English** și scrie descrierea (și subtitlul, detaliile tehnice) în engleză;
   - „Adresă (în link)”: verifică-o înainte de „Pe site” (după lansare nu se mai schimbă); vezi convenția în [campuri.md](campuri.md);
   - tabul **Poze**: poza principală și galeria „în realitate”;
   - tabul **Pagina de produs**: subtitlul, „Ce alege clientul”, detaliile tehnice (RO și EN).
7. **Fiecare cod** (tabul „Produse și legături” al șablonului, apoi codul; sau din Catalog › Coduri produse cu „Editează aici”; pentru mai multe rânduri bifate, „Editează toate”):
   - **poza** (fără poză, codul nu apare pe site);
   - la aparataj electric, **Detalii › Ce e pe ramă**: modulul, culoarea piesei, câte, varianta din cod; generatorul pune doar posturile și orientarea;
   - „Verificat”, după ce numele, finisajul, modulele și poza corespund piesei reale.
8. **Pe site**: bifa din dreapta sus a șablonului (sau comutatorul din tabel). Caseta „Pe site” spune dacă apare și, dacă nu, de ce. „Vezi pagina” arată rezultatul.

## Reguli

- **Denumirea codului nu se scrie de mână.** Se compune singură din șablon, finisaj, posturi și module (ex. „Noor N12-120-BB · Bronz mediu · priză”). Bifa „Automată” rămâne bifată. Redenumești un finisaj sau un șablon și toate codurile lui se actualizează singure.
- De aici: **numele șablonului e doar numele produsului** („Noor”), fără brand, fără finisaj, fără mărime. Brandul vine din colecție, restul din cod.
- **O informație stă într-un singur loc.** Descrierea, pozele „în realitate” și detaliile tehnice: pe șablon, o dată. Doza, montajul, stilul: pe colecție (șablonul le moștenește; le schimbi pe șablon doar dacă acel produs e altfel). Poza unui finisaj: pe codul lui.
- **Engleza.** Descrierea, subtitlul, detaliile tehnice și numele finisajelor noi se scriu și în engleză: pe `/en` un câmp gol arată textul românesc. Numele șablonului poate rămâne gol în engleză când e un nume propriu (Noor): atunci e același. Propune tu traducerea, omul o confirmă.
- **Codul ARC e stabil**: unic, apare în adresă și în ofertă; nu se schimbă după lansare. Nu ghici coduri: pornește de la codul furnizorului (vezi [furnizori.md](furnizori.md)).
- **Pozele**: JPG, PNG, WebP sau AVIF (HEIC de pe telefon se convertește întâi). Ideal PNG decupat, fără fundal, din față, minim 2.000 px pe latura lungă; altfel JPG pe fundal alb uniform, din față. Câmpul „Ce se vede în poză” (RO și EN) e o frază scurtă, ex. „Priză Noor din alamă, din față”.
- **Fără prețuri pe site și fără „pe stoc / la comandă”.** Prețul și disponibilitatea codului sunt interne.
- **Același produs, aceeași combinație**: două coduri cu același șablon, finisaj, posturi și module au nevoie de o **etichetă** diferită („Eticheta pe pagina produsului”, ex. „Pin”, „cu LED”), altfel panoul refuză salvarea.
- **Nu inventa** produse, coduri, finisaje sau culori #rrggbb ca fiind „ale furnizorului”. O culoare propusă de tine din poză e „de verificat”.
- **Când nu ești sigur, întreabă.** Un finisaj greșit ajunge pe site și în ofertele clienților.
- Scrie în română corectă, **cu diacritice**, scurt, fără emoji. **Niciodată liniuța lungă** (U+2014) și nici săgeți; folosește virgulă, punct, două puncte sau „›” pentru meniuri.
- Dacă lipsește conectorul ARC (uneltele `arc_*`), poți lucra cu lista primită, dar spune clar că nu ai verificat dublurile.

## Greșeli frecvente

| Ce vede omul | De ce | Ce face |
|---|---|---|
| „Codurile acestea există deja: …” la „Creează” | codul e deja în panou (poate ascuns sau în coș) | caută codul în Coduri produse (și în coș); schimbă-l în tabel sau folosește codul existent |
| Nu se creează nimic, eroare la adresă | alt șablon are deja aceeași adresă (ex. „round” la două branduri) | schimbă numele sau, după creare, adresa în formatul `brand-nume` |
| Finisajul nu apare în listă | finisajele se aleg doar de la brandul colecției | adaugă-l în Baza › Finisaje, pe brandul corect |
| „Aceeași combinație” la salvarea unui cod | două coduri identice pentru client | scrie o etichetă care le deosebește |
| „Nu apare pe site, pentru că lipsește poza” | fiecare cod are nevoie de poza lui | pune poza pe cod |
| „… pentru că șablonul / colecția / brandul e ascuns” | produsul nou pornește ascuns | bifează „Pe site” pe șablon (și pe colecție, dacă e nouă) |
| Pe `/en` apare text în română | câmpul englezesc e gol | comută formularul pe English și completează |
| Denumirea codului arată ciudat | finisajul, șablonul sau modulele sunt greșite (nu denumirea) | corectează sursa; nu debifa „Automată” |
| „Finisaj confirmat” cere culoare și familie | regula panoului | scrie #rrggbb și alege familia de culoare |
