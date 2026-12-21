# ARC Switch pentru Claude

Un plugin pentru echipa ARC: **skill-ul „fisa-proiect”** (cum se lucrează) + **conectorul ARC** (catalogul și proiectele
din panou). Din 0.4.0, și **skill-ul „produse-panou”**: produsele noi de la furnizori, pregătite pentru panou (vezi mai jos). Cătălin încarcă planul sau schema clientului în Claude, iar Claude face proiectul (în panou: Clienți ›
Proiecte, starea „În lucru”, cu Sursa clientului), pune întrebările care lipsesc și dă linkul fișei pentru client.

**Din 0.3.0** (14 dec. 2026): un client = un proiect, cu număr `ARC-…`. La proiect nou Claude trimite și **Sursa**
(de unde a venit clientul: WhatsApp, telefon, email, showroom, recomandare, târg, site, altul): o deduce din conversație
și o confirmă, sau o întreabă. Contactul clientului și fișierele lui (planul, pozele) le pune Cătălin în panou.

```
.claude-plugin/marketplace.json        lista pluginurilor (acesta e „magazinul”)
plugins/arc-switch/
  .claude-plugin/plugin.json           numele și versiunea pluginului
  skills/fisa-proiect/SKILL.md         pașii și regulile
  skills/fisa-proiect/tipare.md        cum se citește fiecare fel de document (schemă FEDE, plan, listă …)
  skills/fisa-proiect/vocabular.md     cum se numesc aparatele la alte branduri / în alte limbi
  skills/produse-panou/SKILL.md        produse noi în panou: pașii, tabelul de introdus, regulile
  skills/produse-panou/campuri.md      câmpurile reale ale panoului (brand, colecție, finisaj, șablon, cod)
  skills/produse-panou/furnizori.md    ce e specific fiecărui furnizor și fel de document
```

**Produse noi în panou (0.4.0, 19 dec. 2026).** Cătălin încarcă lista, catalogul, Excelul sau pozele furnizorului și
scrie „adaugă în panou” sau „am primit produse noi de la Rond”. Claude caută ce există deja (`arc_catalog`, `arc_cauta`,
doar citire: vede numai ce e pe site), dă tabelul de introdus, ce lipsește și pașii în panou („+ Produs nou”, poze,
engleză, „Pe site”). Nu scrie în panou: conectorul nu are unelte de scriere pentru produse.

Folderul e copiat într-un **repo GitHub separat** (`arc-switch-claude`), din care Claude îl instalează, fără acces la
codul site-ului. Conectorul NU e în plugin: se adaugă o singură dată ca „custom connector” (mai jos), pentru că are
nevoie de o cheie.

## Instalare (o singură dată)

> **Din lansare: login cu contul din panou.** Conectorul se adaugă doar cu adresa `https://arcswitch.ro/api/mcp`,
> fără cheie: Claude deschide loginul panoului, omul apasă „Permite” și Claude lucrează cu drepturile contului lui.
> Merge deja local (`docs/flux-proiecte.md` › 9). Până la lansare, online rămân pașii de mai jos, cu cheia.

### 1. Cheia contului din panou
Panou › Sistem › Utilizatori › contul folosit de Claude (recomandat unul separat, ex. „claude@arcswitch.ro”, rol
**editor**) › bifează **Enable API Key** › copiază cheia › Save. Debifat = cheia nu mai merge nicăieri.

### 2. Conectorul ARC (în aplicația Claude)
https://claude.ai/settings/connectors › **Add custom connector** (la Team: administratorul, din Organization settings):
- URL: `https://<adresa site-ului>/api/mcp`; cât timp site-ul e protejat de Vercel (până la lansare), adaugă la URL
  `?x-vercel-protection-bypass=<secret>` (secretul: Vercel › Settings › Deployment Protection › Protection Bypass for
  Automation). Antetul Vercel nu e acceptat de Claude, parametrul din URL da.
- Request headers: **`x-api-key`** = `<cheia de la pasul 1>`. (`Authorization` e rezervat de Claude la conectori.)
- Rezervă, dacă antetul nu merge: cheia în URL, `&key=<cheia>` (poate apărea în jurnalele Vercel).

### 3. Skill-ul (pluginul)
- **Team**: Organization settings › Plugins & skills › Marketplaces › Add plugins › Sync from GitHub ›
  `NanRazvan/arc-switch-claude` › pluginul `arc-switch`: „Installed by default”. (Sincronizarea pe organizație poate cere
  repo privat: vezi ce acceptă ecranul.)
- **Cont individual (Pro / Max)**: Customize › Plugins › Add › Add marketplace › Add from a repository ›
  `NanRazvan/arc-switch-claude`, apoi Discover › ARC Switch › Add.
- **Claude Code**: `/plugin marketplace add NanRazvan/arc-switch-claude`, apoi `/plugin install arc-switch@arc-switch`;
  conectorul: `claude mcp add --transport http arc https://<adresa>/api/mcp --header "Authorization: Bearer <cheia>"`.

### 4. Încearcă
Conversație nouă: încarcă planul sau schema clientului și scrie „Fă-i fișa pentru <client>”.

## O versiune nouă

1. Schimbi skill-ul / vocabularul.
2. Crești `version` în `plugins/arc-switch/.claude-plugin/plugin.json`.
3. `claude plugin validate plugins/arc-switch` și `claude plugin validate .`
4. Commit + merge în ramura principală: sincronizarea o duce la echipă.
