# ARC Switch pentru Claude

Pluginul echipei ARC Switch. Cu el, Claude lucrează direct cu panoul site-ului ARC: citește catalogul, face fișa de
proiect pentru un client și adaugă produse noi, pas cu pas, cu acordul tău.

Ai nevoie de un singur lucru: **un cont în panoul ARC, cu rol de editor sau admin**. Nu ai nevoie de chei, parole
noi sau programe instalate.

---

## Pentru Claude: ai primit linkul acestui repo

Un om din echipa ARC ți-a dat acest link ca să lucrezi cu panoul ARC. Urmează pașii, în ordine, și vorbește cu el în
română simplă, fără termeni tehnici.

1. **Întreabă dacă are cont în panoul ARC** (editor sau admin). Dacă nu, să-i ceară lui Razvan un cont de editor; oferă-te
   să-i scrii mesajul. Fără cont nu se poate continua. Alt cont (Vercel, GitHub) nu îi trebuie.
2. **Verifică ce e deja instalat.**
   - Ai uneltele `arc_catalog`, `arc_cauta`, `arc_proiect`, `arc_salveaza_proiect`, `arc_fisa` și, pentru produse, `arc_panou`,
     `arc_produs_stare`, `arc_verifica_coduri`, `arc_adauga_baza`, `arc_adauga_produse`, `arc_adauga_poze`,
     `arc_pune_pe_site`, `arc_pagini`, `arc_schimba_pagini`? Atunci conectorul e gata. Dacă ai doar primele cinci sau îți lipsește `arc_proiect`, omul îl reconectează (vezi „Probleme”).
   - Ai skill-urile `arc-start`, `fisa-proiect`, `produse-panou`? Atunci pluginul e gata.
   - Dacă ambele sunt gata, sari la pasul 5.
3. **Lipsește conectorul**: dă-i omului pașii din „Instalare › 1. Conectorul”, unul câte unul, și așteaptă să-ți
   spună că a terminat. Tu nu poți adăuga conectorul: se face din setările contului lui Claude.
4. **Lipsește pluginul**: dă-i pașii din „Instalare › 2. Pluginul”. Fără plugin poți lucra, dar fără regulile ARC:
   spune-i asta.
5. **Încearcă legătura**: cheamă `arc_catalog`. Dacă răspunde, spune-i omului ce ai găsit (câte branduri, ce serii
   Vectis). Dacă dă eroare de acces, vezi „Probleme”.
6. **Întreabă-l ce vrea să facă**, cu variantele din „Ce poți face”. Apoi urmează skill-ul potrivit.

Nu pretinde că ai făcut ceva ce uneltele nu fac. Nu ceri și nu primești parole sau chei în conversație: loginul se
face în pagina panoului, nu în chat.

---

## Instalare (o singură dată, cam 3 minute)

### 0. Contul din panou

Ceri de la Razvan un cont de **editor** în panoul ARC, pe emailul tău. Primești emailul și parola. Altceva nu îți
trebuie: nici cont Vercel, nici GitHub, nici chei.

Abonamentul Claude: **Pro** e suficient pentru o persoană ([claude.com/pricing](https://claude.com/pricing)).

### 1. Conectorul (legătura cu panoul)

1. Deschide [claude.ai/settings/connectors](https://claude.ai/settings/connectors).
2. Apasă **Add custom connector**.
3. **Name**: `ARC Switch`.
4. **URL**: `https://arc-switch-nancosminrazvan-3903.vercel.app/api/mcp`
   (după lansarea site-ului: `https://arcswitch.ro/api/mcp`).
5. Nu completa nimic altceva: fără antete, fără cheie. Apasă **Add**.
6. Apasă **Connect**. Se deschide pagina de login a panoului ARC: intri cu emailul și parola ta din panou.
7. Pe pagina „Conectează Claude” apeși **Permite**. Gata: Claude lucrează în numele contului tău, cu drepturile lui.

Pe planul **Team**, pașii 1–5 îi face o dată administratorul (Organization settings › Connectors), iar fiecare om
apasă doar **Connect** și se loghează.

**Claude Code** (terminal): `claude mcp add --transport http arc https://arc-switch-nancosminrazvan-3903.vercel.app/api/mcp`,
apoi `/mcp` › arc › **Authenticate**. Cere Claude Code actualizat.

### 2. Pluginul (regulile de lucru ARC)

- **Cont individual (Pro, Max)**: în Claude, **Customize › Plugins › Add › Add marketplace › Add from a
  repository**, scrii `NanRazvan/arc-switch-claude`, apoi **Discover › ARC Switch › Add**.
- **Team**: la fel, fiecare om în contul lui. Instalarea făcută de administrator pentru toți cere un repo privat, iar
  acesta e public.
- **Claude Code**: `/plugin marketplace add NanRazvan/arc-switch-claude`, apoi `/plugin install arc-switch@arc-switch`.

**Versiunile noi nu vin singure.** Claude ține implicit versiunea instalată. Când apare una nouă, Claude îți spune în
conversație și o iei așa:
- **claude.ai și aplicația Claude**: Customize › Plugins › ARC Switch › **Update**. Dacă nu apare Update, îl ștergi și îl
  adaugi din nou din Discover. Apoi începi o conversație nouă.
- **Claude Code**: o singură dată, `/plugin` › Marketplaces › arc-switch › pornești actualizarea automată. Fără ea:
  `/plugin marketplace update arc-switch`.

### 3. Încearcă

Conversație nouă, scrii: `Ce poți face pentru ARC?`. Claude verifică legătura și te întreabă ce vrei.

---

## Ce poți face

| Vrei să… | Scrie, de exemplu | Ce face Claude |
| --- | --- | --- |
| Faci fișa unui client | „Fă fișa pentru Popescu” + planul, schema sau poza | citește documentul, numără ramele și dozele, salvează proiectul ca ciornă în panou, dă linkul fișei |
| Corectezi un proiect | „La ARC-0012 sunt 3 rame duble, nu 2” | modifică ciorna și verifică din nou |
| Adaugi produse noi de la un furnizor | „Am primit produse noi de la Rond” + PDF, listă sau mesaj | spune ce e deja în panou și ce lipsește, te întreabă pe rând, face o probă și salvează după „da” |
| Imporți un Excel | „Am un Excel cu 300 de produse” + fișierul | potrivește coloanele, încearcă 2 sau 3 produse, apoi salvează pe bucăți și îți arată rândurile cu probleme |
| Completezi un produs | „Ce mai lipsește la Noor?” | arată ce e completat și ce lipsește, cu exemple, și completează cu tine |
| Adaugi finisaje, colecții, branduri, module | „Vectis are un finisaj nou, alamă periată” | le pune în bază și, la Vectis, în seriile din configurator |
| Pui poze | „Am pozele pentru Noor” | din linkuri le pune direct; pentru fișiere îți dă pagina unde le tragi pe toate odată |
| Pui un produs pe site | „Pune Noor pe site” | verifică să nu lipsească nimic obligatoriu și îl publică după „da” |
| Afli ce e în catalog | „Ce finisaje are Vectis Round?” | răspunde din catalogul de pe site |

**Tu hotărăști.** Înainte de orice salvare în catalog, Claude face o probă și îți arată ce s-ar schimba. Produsele noi
stau ascunse până spui „pune pe site”. Ce e deja completat în panou nu se schimbă fără acordul tău.

Ce **nu** face Claude:
- nu trimite nimic clientului; fișa o verifică omul înainte s-o trimită;
- nu șterge nimic: ștergerea se face din panou;
- nu inventează coduri, culori sau prețuri;
- nu poate prelua pozele trimise în conversație și nu citește fișiere DWG;
- nu poate adăuga un modul cu un desen complet nou: pentru asta e nevoie de programator.

---

## Securitate

- Claude lucrează **în numele contului tău** din panou, cu drepturile lui. Contul trebuie să fie editor sau admin.
- Loginul se face în pagina panoului. Parola nu trece prin Claude și nu stă în conector.
- Accesul se oprește singur dacă contul e șters din panou sau pierde rolul de editor.
- Repo-ul acesta e public: conține doar instrucțiuni, fără chei și fără date. Fără un cont în panou, conectorul
  refuză orice cerere.

## Probleme

| Ce vezi | Ce faci |
| --- | --- |
| „Contul tău nu poate conecta Claude” | contul nu e editor sau admin: cere-i lui Razvan rolul |
| Claude nu are uneltele `arc_…` | în conversație, butonul de unelte de sub caseta de scris › activează „ARC Switch” |
| Claude nu are `arc_panou`, `arc_adauga_produse` sau `arc_pagini` | conectorul e vechi: Settings › Connectors › ARC Switch › **Disconnect**, apoi **Connect**, și o conversație nouă |
| Eroare de acces după o vreme | Settings › Connectors › ARC Switch › **Disconnect**, apoi **Connect** din nou |
| „does not support dynamic client registration” (Claude Code) | actualizează Claude Code |
| „Conectarea n-a mers” | pornește conectarea din nou din Claude; dacă se repetă, spune-i lui Razvan |

---

## Pentru dezvoltatori

```
.claude-plugin/marketplace.json        lista pluginurilor (acesta e „magazinul”)
plugins/arc-switch/
  .claude-plugin/plugin.json           numele și versiunea pluginului
  skills/arc-start/SKILL.md            pornirea: verifică instalarea, întreabă omul ce vrea
  skills/fisa-proiect/                 planul clientului devine proiect și fișă (SKILL.md, tipare.md, vocabular.md)
  skills/produse-panou/                produsele în panou (SKILL.md, exemple.md, excel.md, campuri.md, furnizori.md)
```

Sursa stă în proiectul site-ului (folderul `claude/`); acest repo e copia publică din care Claude instalează
pluginul. Conectorul (`/api/mcp`) și loginul (OAuth prin WorkOS, conturile rămân în panou) sunt în codul site-ului:
`docs/flux-proiecte.md` › 5 și 9.

**O versiune nouă**: schimbi skill-ul, crești `version` în `plugins/arc-switch/.claude-plugin/plugin.json`, apoi
`npm run plugin:publish` din proiectul site-ului (validează și urcă aici).
