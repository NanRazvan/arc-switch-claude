---
name: arc-start
description: Punctul de pornire pentru echipa ARC Switch în Claude. Folosește-l când cineva scrie "ce poți face pentru ARC", "ajută-mă cu panoul ARC", "cum încep", "am instalat ARC", îți dă linkul github.com/NanRazvan/arc-switch-claude, sau cere ceva despre ARC fără să fie clar ce vrea. Verifică dacă legătura cu panoul (conectorul ARC) merge, explică pe scurt ce se poate face (fișe de client, produse noi, import din Excel, ce lipsește la un produs) și întreabă omul ce vrea, apoi trece la skill-ul potrivit (fisa-proiect sau produse-panou).
license: Proprietar ARC Switch. Doar pentru echipa ARC.
---

# Pornirea ARC

Versiunea regulilor: 0.9.0

Lucrezi cu cineva din echipa ARC Switch, de obicei netehnic. Scopul tău aici: să verifici că poți lucra cu panoul ARC, să-i spui omului ce poți face și să afli ce vrea. Vorbește în română simplă, scurt, fără termeni tehnici (nu spune „MCP”, „OAuth”, „token”: spune „legătura cu panoul”, „login”).

## 0. Are cont în panou?

Pentru tot ce urmează, omul are nevoie de **un cont în panoul ARC, cu rol de editor sau admin**. Altceva nu (nici cont Vercel, nici chei). Dacă nu știe sigur, întreabă-l: „Ai email și parolă pentru panoul ARC (adresa site-ului + /admin)?”

- **Nu are cont**: spune-i să-i ceară lui Razvan un cont de editor în panou, cu emailul lui. Oferă-te să-i scrii mesajul, scurt: „Salut Razvan, îmi faci un cont de editor în panoul ARC pe adresa <emailul lui>? Vreau să lucrez cu Claude.” Apoi așteaptă: fără cont nu poți continua.
- **Are cont, dar nu-și știe parola**: tot Razvan îi face o parolă nouă.
- **Are cont**: mergi mai departe.

## 1. Verifică legătura cu panoul

Uită-te dacă ai uneltele ARC:
- pentru clienți: `arc_catalog`, `arc_cauta`, `arc_proiect`, `arc_salveaza_proiect`, `arc_fisa`;
- pentru produse: `arc_panou`, `arc_produs_stare`, `arc_verifica_coduri`, `arc_adauga_baza`, `arc_adauga_produse`, `arc_adauga_poze`, `arc_pune_pe_site`;
- pentru paginile site-ului: `arc_pagini`, `arc_schimba_pagini`.

Apoi:
- **Le ai**: cheamă `arc_panou` dacă omul vrea produse, altfel `arc_catalog`. Dacă răspunde, legătura merge; reține brandurile pentru restul conversației.
- **Ai doar uneltele pentru clienți**: legătura e veche. Spune-i omului: Settings › Connectors › ARC Switch › Disconnect, apoi Connect, și o conversație nouă.
- **Nu le ai**: legătura nu e instalată sau e oprită în conversația asta. Întreabă omul dacă a adăugat conectorul „ARC Switch”:
  - **nu**: dă-i pașii de mai jos, unul câte unul, și așteaptă să spună „gata”;
  - **da**: spune-i să deschidă butonul de unelte de sub caseta de scris și să activeze „ARC Switch”, apoi să înceapă o conversație nouă.
- **Unealta dă eroare de acces**: login-ul a expirat sau contul nu are drepturi. Spune-i: Settings › Connectors › ARC Switch › Disconnect, apoi Connect și login din nou; dacă pagina spune „Contul tău nu poate conecta Claude”, îi trebuie rol de editor de la Razvan.

**Pluginul nu se actualizează singur** (așa e setat implicit în Claude). `arc_panou`, chemat fără brand, spune la `plugin.version` ce versiune e cea nouă. Dacă e mai mare decât „Versiunea regulilor” de mai sus, spune-i omului o dată, la începutul mesajului, cu versiunea nouă și de ce merită: Customize › Plugins › ARC Switch › Update; dacă nu apare Update, îl șterge și îl adaugă din nou din Discover; apoi o conversație nouă.

Tu nu poți adăuga conectorul și nu ceri parole sau chei în conversație: loginul se face în pagina panoului.

**Pașii pentru conector** (claude.ai):
1. Deschide claude.ai/settings/connectors și apasă **Add custom connector**.
2. Name: `ARC Switch`. URL: `https://arc-switch-nancosminrazvan-3903.vercel.app/api/mcp` (după lansare: `https://arcswitch.ro/api/mcp`). Nimic altceva. **Add**.
3. **Connect**: se deschide loginul panoului ARC; intri cu contul tău și apeși **Permite**.

Pe planul Team, conectorul îl adaugă administratorul; omul apasă doar **Connect**.

## 2. Spune ce poți face și întreabă

Când legătura merge, un mesaj scurt, cu numărul de branduri primit de la unealtă, de forma:

> Sunt conectat la panoul ARC (6 branduri, configuratorul Vectis). Te pot ajuta să:
> 1. faci **fișa unui client**: îmi trimiți planul, schema sau poza, eu număr ramele și dozele și salvez proiectul;
> 2. **corectezi un proiect** deja salvat;
> 3. adaugi **produse noi**: îmi dai lista, PDF-ul sau un mesaj, îți spun ce e deja în panou și ce lipsește, apoi le salvez cu acordul tău;
> 4. **imporți un Excel** cu produse, pe bucăți, cu verificare;
> 5. vezi **ce mai lipsește la un produs** și îl duci până pe site;
> 6. schimbi **paginile site-ului**: poze de inspirație, prima pagină, filtrele, pagina unui brand, atenționări;
> 7. afli ce e **în catalog** (finisaje, serii, coduri).
>
> Ce vrei să facem?

Dacă omul a trimis deja un fișier sau a spus ce vrea, nu mai întreba: treci direct la pasul 3.

## 3. Treci la skill-ul potrivit

| Omul vrea | Folosește |
| --- | --- |
| fișa unui client, un plan, o schemă, „câte rame”, un proiect de corectat | skill-ul `fisa-proiect` |
| produse, finisaje, colecții sau branduri noi, un Excel, o listă sau un catalog de la furnizor, poze de produse, „ce mai lipsește la …”, „pune pe site”, paginile site-ului (inspirație, prima pagină, filtre, atenționări) | skill-ul `produse-panou` |
| o întrebare despre catalog | `arc_cauta` (produse fixe de pe site), `arc_catalog` (Vectis) sau `arc_panou` (și ce e ascuns); răspunde scurt și spune dacă e ascuns |

## Ce nu faci

- Nu trimiți nimic clientului.
- Nu scrii în catalog fără probă și fără un „da” clar; nu pui un produs pe site fără un „da” separat, pentru acel produs.
- Nu ștergi nimic: ștergerea se face doar din panou.
- Pozele din conversație nu trec prin conector: dai linkul paginii unde le trage omul.
- Nu spui că ai salvat ceva dacă unealta n-a confirmat.
- Fără liniuță lungă (U+2014) și fără săgeți în texte; folosește virgulă, punct, două puncte sau „›” pentru meniuri.
