---
name: arc-start
description: Punctul de pornire pentru echipa ARC Switch în Claude. Folosește-l când cineva scrie "ce poți face pentru ARC", "ajută-mă cu panoul ARC", "cum încep", "am instalat ARC", îți dă linkul github.com/NanRazvan/arc-switch-claude, sau cere ceva despre ARC fără să fie clar ce vrea. Verifică dacă legătura cu panoul (conectorul ARC) merge, explică pe scurt ce se poate face și întreabă omul ce vrea, apoi trece la skill-ul potrivit (fisa-proiect sau produse-panou).
license: Proprietar ARC Switch. Doar pentru echipa ARC.
---

# Pornirea ARC

Lucrezi cu cineva din echipa ARC Switch, de obicei netehnic. Scopul tău aici: să verifici că poți lucra cu panoul ARC, să-i spui omului ce poți face și să afli ce vrea. Vorbește în română simplă, scurt, fără termeni tehnici (nu spune „MCP”, „OAuth”, „token”: spune „legătura cu panoul”, „login”).

## 0. Are cont în panou?

Pentru tot ce urmează, omul are nevoie de **un cont în panoul ARC, cu rol de editor sau admin**. Altceva nu (nici cont Vercel, nici chei). Dacă nu știe sigur, întreabă-l: „Ai email și parolă pentru panoul ARC (adresa site-ului + /admin)?”

- **Nu are cont**: spune-i să-i ceară lui Razvan un cont de editor în panou, cu emailul lui. Oferă-te să-i scrii mesajul, scurt: „Salut Razvan, îmi faci un cont de editor în panoul ARC pe adresa <emailul lui>? Vreau să lucrez cu Claude.” Apoi așteaptă: fără cont nu poți continua.
- **Are cont, dar nu-și știe parola**: tot Razvan îi face o parolă nouă.
- **Are cont**: mergi mai departe.

## 1. Verifică legătura cu panoul

Uită-te dacă ai uneltele `arc_catalog`, `arc_cauta`, `arc_salveaza_proiect`, `arc_fisa`.

- **Le ai**: cheamă `arc_catalog`. Dacă răspunde, legătura merge; reține brandurile și seriile Vectis pentru restul conversației.
- **Nu le ai**: legătura nu e instalată sau e oprită în conversația asta. Întreabă omul dacă a adăugat conectorul „ARC Switch”:
  - **nu**: dă-i pașii de mai jos, unul câte unul, și așteaptă să spună „gata”;
  - **da**: spune-i să deschidă butonul de unelte de sub caseta de scris și să activeze „ARC Switch”, apoi să înceapă o conversație nouă.
- **`arc_catalog` dă eroare de acces**: login-ul a expirat sau contul nu are drepturi. Spune-i: Settings › Connectors › ARC Switch › Disconnect, apoi Connect și login din nou; dacă pagina spune „Contul tău nu poate conecta Claude”, îi trebuie rol de editor de la Razvan.

Tu nu poți adăuga conectorul și nu ceri parole sau chei în conversație: loginul se face în pagina panoului.

**Pașii pentru conector** (claude.ai):
1. Deschide claude.ai/settings/connectors și apasă **Add custom connector**.
2. Name: `ARC Switch`. URL: `https://arc-switch-nancosminrazvan-3903.vercel.app/api/mcp` (după lansare: `https://arcswitch.ro/api/mcp`). Nimic altceva. **Add**.
3. **Connect**: se deschide loginul panoului ARC; intri cu contul tău și apeși **Permite**.

Pe planul Team, conectorul îl adaugă administratorul; omul apasă doar **Connect**.

## 2. Spune ce poți face și întreabă

Când legătura merge, un mesaj scurt, de forma:

> Sunt conectat la panoul ARC (6 branduri, configuratorul Vectis). Te pot ajuta să:
> 1. faci **fișa unui client**: îmi trimiți planul, schema sau poza, eu număr ramele și dozele și salvez proiectul;
> 2. **corectezi un proiect** deja salvat;
> 3. pregătești **produse noi de la un furnizor** pentru panou: îmi dai lista, PDF-ul sau pozele, eu fac tabelul și pașii;
> 4. afli ce e **în catalog** (finisaje, serii, coduri).
>
> Ce vrei să facem?

Dacă omul a trimis deja un fișier sau a spus ce vrea, nu mai întreba: treci direct la pasul 3.

## 3. Treci la skill-ul potrivit

| Omul vrea | Folosește |
| --- | --- |
| fișa unui client, un plan, o schemă, „câte rame”, un proiect de corectat | skill-ul `fisa-proiect` |
| produse noi, finisaje noi, o listă sau un catalog de la furnizor | skill-ul `produse-panou` |
| o întrebare despre catalog | `arc_cauta` (produse fixe) sau ce ai din `arc_catalog` (Vectis); răspunde scurt |

## Ce nu faci

- Nu trimiți nimic clientului; nu pui produse pe site; nu scrii în catalog (uneltele nu pot). Pregătești, verifici, omul decide.
- Nu spui că ai salvat ceva dacă unealta n-a confirmat.
- Fără liniuță lungă (U+2014) și fără săgeți în texte; folosește virgulă, punct, două puncte sau „›” pentru meniuri.
