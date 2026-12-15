# Sistemske nastavitve

**Dostop:** Sistem → Nastavitve

V tem razdelku upravljate osnovne podatke podjetja, aktivacijo modulov, nastavitve za pošiljanje e‑pošte in e‑poštne predloge, nadgradnjo sistema in digitalno podpisovanje dokumentov.

<div class="op-video">
  <div class="op-video__label">Video vodnik</div>
  <div class="op-video__body">
    <strong>Optima Prevent – nastavitve sistema</strong>
    <span>Predstavitev sistemskih nastavitev po zavihkih · 3:09</span>
  </div>
  <a class="md-button md-button--primary" href="https://www.youtube.com/watch?v=eVbxF2XpZ9I" target="_blank" rel="noopener">Predvajaj video</a>
</div>

---

## Podjetje (Company)

!!! note "Vir podatkov o podjetju"
    Ko je v aplikaciji določena lastniška stranka (OWN), se naziv, davčna številka in naslov v dokumentih ter glavi e-pošte berejo iz te stranke in njene glavne poslovne enote. V zavihku **Podjetje** so zato ta polja samo za branje; urejate jih v **Stranke → lastniška stranka**. Zavihek ostaja namenjen telefonu, e-pošti, spletni strani, odgovorni osebi, logotipu in podpisu.

### Osnovni podatki

| Polje | Opis |
|-------|------|
| **Ime podjetja** | Polno ime matične družbe |
| **DDV številka** | Identifikacijska številka za DDV |
| **Matična številka** | Registrska številka podjetja |
| **Naslov** | Naslov sedeža podjetja |
| **Kraj** | Mesto / poštna številka sedeža |
| **Telefon** | Stacionarna telefonska številka |
| **Mobilni** | Mobilna telefonska številka |
| **E‑pošta** | Javni kontaktni e-poštni naslov |
| **Spletna stran** | URL spletnega mesta podjetja |
| **Odgovorna oseba** | Ime in priimek odgovorne osebe |

### Logotip in elektronski podpis

- **Logotip** – naloži se slikovna datoteka (PNG/JPG); prikaže se v poročilih in na prijavnem zaslonu aplikacije.
- **Elektronski podpis** – slikovna datoteka podpisa odgovorne osebe; prikaže se na dokumentih in nalepkah. To ni isto kot digitalni podpis.
- **Digitalni podpis** – v sistemu je na voljo samodejno digitalno podpisovanje PDF dokumentov z osebnim digitalnim certifikatom. Certifikat je shranjen v datoteki s končnico `.p12` (običajno SIGENCA), ki je zaščitena z geslom; `.p12` označuje le obliko datoteke, v kateri je certifikat shranjen. Nastavi se v **Nastavitve → Potrdila / Akreditacije**.

<div class="op-video">
  <div class="op-video__label">Video vodnik</div>
  <div class="op-video__body">
    <strong>Optima Prevent – digitalno podpisovanje in akreditacije</strong>
    <span>Nastavitev digitalnega podpisa, potrdil in akreditacij · 3:11</span>
  </div>
  <a class="md-button md-button--primary" href="https://www.youtube.com/watch?v=XrPHFFFbCVo" target="_blank" rel="noopener">Predvajaj video</a>
</div>

### Poslovne enote (Business Units)

Tabela prikazuje vse poslovne enote matične družbe. Vsaka enota ima svoje ime, naslov in kontaktne podatke.

!!! note "Opomba"
    Dodajanje in brisanje poslovnih enot je omejeno, kadar je sistem aktivno povezan z osrednjo licenčno storitvijo in obstaja lastniška stranka. Poslovne enote se navezujejo na obveščanje in poročila po enotah.

## E-poštni računi

**Dostop:** Sistem → Nastavitve → zavihek **E-poštni računi**

E-poštni računi so ločeni od osnovnih podatkov podjetja. V zavihku **Podjetje** ni več polj SMTP; vsa pošiljanja se nastavijo tukaj. Vsak račun določa pošiljatelja, način pošiljanja, naslov za odgovore in privzeto identiteto.

Sistem za samodejno pošto uporabi **privzeti aktivni SMTP račun**. Brez aktivnega SMTP računa se samodejna pošta ne pošilja: periodična in dogodkovna obvestila ter e-test vabila in opomniki se preskočijo, ročni gumb **Pošlji zdaj** pa prikaže opozorilo.

### Upravljanje računov

- **Dodaj račun** – odpre obrazec za nov pošiljateljski račun.
- **Uredi** – spremenite podatke obstoječega računa. Prazno polje za geslo ali API ključ ohrani obstoječo skrivnost.
- **Privzeto** – račun postane privzeti pošiljatelj. Privzet je lahko samo eden; račun mora biti aktiven in vrste SMTP.
- **Test** – pošlje testno sporočilo; prejemnik je privzeto prijavljeni uporabnik, naslov pa lahko spremenite. Ob uspehu sta prikazana tudi dejanski **From** in **Reply-To**.
- **Izbriši** – računa ni mogoče izbrisati, če je edini; ob brisanju privzetega računa sistem izbere naslednji aktivni SMTP račun.
- **Aktiven** – neaktivni račun se ne uporablja za pošiljanje.
- **Privzet** – privzeti račun se uporabi, kadar za posamezni scenarij ni drugega pravila.

Administratorji lahko račune dodajajo in urejajo. Samo **superadmin** lahko s gumbom **Pokaži** razkrije shranjeno geslo ali API ključ.

### Polja računa

| Polje | Opis |
|-------|------|
| **Ime računa** | Naziv, ki ga vidijo skrbniki (npr. *Splošni pošiljatelj*). |
| **Koda** | Kratka enolična oznaka; če je prazna, se ustvari iz imena. |
| **Način pošiljanja** | `SMTP` za dejansko pošiljanje. `MailerSend API` je za zdaj samo shranjevanje ključa za prihodnjo uporabo. |
| **Strežnik (host)** | Naslov SMTP strežnika; privzeto `smtp.mailersend.net`. |
| **Vrata** | Privzeto `587` za TLS; `465` za SSL. |
| **Šifriranje** | `TLS`, `SSL` ali brez. |
| **Uporabniško ime** | Uporabniško ime za SMTP prijavo. |
| **Geslo** | SMTP geslo. Shranjeno je šifrirano; ob urejanju ga prazno polje ne spremeni. |
| **MailerSend API ključ** | Neobvezno za prihodnje API pošiljanje; shranjeno je šifrirano. |
| **Pošiljatelj (e-pošta)** | Naslov v polju From. Domena mora biti verificirana pri ponudniku pošte. |
| **Ime pošiljatelja** | Prikazno ime pošiljatelja. |
| **Odgovori na** | Naslov Reply-To; če je prazen, se uporabi pošiljateljev naslov. |
| **Povratna pot** | Neobvezna povratna pot (Return-Path). |
| **Dnevna omejitev** | Zgornja meja dnevnega pošiljanja (privzeto 30). Uporablja se pri CRM kampanjah; preflight upošteva nižjo od omejitve kampanje in tega računa. Ob doseženi omejitvi se nov paket ne pošlje; počakajte na naslednji dan ali omejitev dvignite. |
| **Aktiven** | Vklopi ali izklopi račun. |
| **Privzet** | Označi privzeti račun. |

### MailerSend in lastni SMTP

Privzete vrednosti za MailerSend so:

| Ponudnik | Strežnik | Vrata | Šifriranje |
|----------|----------|-------|------------|
| MailerSend | `smtp.mailersend.net` | `587` | `tls` |
| Lastni SMTP (cPanel) | `mail.vasadomena.si` | `587` | `tls` |
| Brevo | `smtp-relay.brevo.com` | `587` | `tls` |

Za pošiljanje iz druge domene dodajte ločen račun in domeno najprej verificirajte pri ponudniku. Naslov v polju **Pošiljatelj** mora biti dovoljen za ta račun; sistema ne omejujemo na vnaprej določeno domeno.

!!! warning "MailerSend API še ni aktiven"
    Polje **MailerSend API ključ** je pripravljeno za kasnejšo integracijo, vendar API pošiljanje v tej različici ni omogočeno. Račun z načinom `MailerSend API` ne more biti privzet in testno pošiljanje ne bo uspelo. Za produkcijsko pošiljanje uporabite `SMTP`.

!!! warning "Microsoft 365 in Google Workspace"
    Ponudniki poslovne e-pošte zaradi omejitev osnovne avtentikacije in 2FA pogosto ne dovoljujejo neposrednega SMTP pošiljanja. Za sistemsko pošto uporabite namenski SMTP ali MailerSend.

### Scenariji in privzeti račun

Sistem ima rezervirane scenarije pošiljanja: `system`, `transactional`, `campaign`, `etest`, `notification`, `invoice`, `support` in `test`. Ob nadgradnji so vsi scenariji vezani na privzeti račun; upravljanje posameznih scenarijev v uporabniškem vmesniku še ni na voljo. Pri posamezni CRM kampanji lahko izberete drug poštni račun; če ga ne izberete, se uporabi scenarij `campaign` oziroma privzeti račun.

### Varnost in razkritje skrivnosti

Geslo SMTP in API ključ sta shranjena z reverzibilnim šifriranjem, ker ju SMTP oziroma API potrebuje za dejansko prijavo. Enosmerni hash (na primer bcrypt) za to ni primeren, ker bi onemogočil pošiljanje. Skrivnosti se ne izpisujejo v dnevnikih; razkrije jih lahko samo superadmin.

## Prijava z Microsoft 365 (SSO)

Namestitev lahko poleg prijave z geslom omogoči prijavo z Microsoft računom (Microsoft Entra ID). Uporabnik na prijavni strani klikne **Prijava z Microsoft 365** in se prijavi z obstoječim službenim računom; gesla v aplikaciji ne vnaša.

Zavihek je viden samo uporabnikom s skupino **superadmin**.

| Polje | Opis |
|---|---|
| **Omogoči prijavo z Microsoft 365** | Vklop ali izklop gumba na prijavni strani. |
| **Tenant ID** | ID najemnika iz Entra ID (GUID ali domena, npr. `podjetje.onmicrosoft.com`). |
| **Client ID** | ID aplikacije iz Entra ID (App registration). |
| **Client secret** | Skrivnost aplikacije, shranjena šifrirano. Če polje pustite prazno, se obstoječa vrednost ne spremeni. |
| **Redirect URI** | Prikazan naslov; v Entra ID ga vnesete kot Redirect URI tipa *Web*. Uporabite gumb za kopiranje. |

Gumb **Preveri povezavo** preveri, ali je najemnik dosegljiv in ali se vneseni Tenant ID ujema z izdajateljem. Pod obrazcem je seznam zadnjih poskusov prijave (uspešni in neuspešni), kar pomaga pri odkrivanju napak.

!!! warning "Prijava z geslom ostane omogočena"
    Če SSO ni pravilno nastavljen ali Microsoft ni dosegljiv, se uporabniki še vedno prijavijo z e-pošto in geslom. Prijave z geslom ne ukinjajte, dokler SSO ne deluje zanesljivo.

Povezava uporabnika: v [Uporabniki](uporabniki.md#dodajanje-in-urejanje-uporabnika) pri posameznem uporabniku vnesite **Microsoft Entra ID (object id)** – *Object ID* iz Entra ID (Users → izbrani uporabnik → Object ID).

Opombe:
- Sistem uporabnikov ne ustvarja samodejno; uporabnik mora v aplikaciji obstajati in biti povezan.
- Onemogočen uporabnik se ne more prijaviti niti prek Microsofta.
- Odjava je lokalna: uporabnik se odjavi iz aplikacije, seja v Microsoftu ostane odprta.
- Mobilni vmesnik (`/mobile`) uporablja prijavo z e-pošto in geslom.
- Vrednosti, shranjene v tem zavihku, prevladajo nad morebitnimi vrednostmi v datoteki `.env`.

## E-poštne predloge

Vsebino e-poštnih sporočil urejate v **Sistem → Predloge → E-poštne predloge**. Predloge ne določajo pošiljateljskega računa – ta je vedno izbran v **E-poštni računi** – določajo pa zadevo in telo sporočila. Kampanje uporabljajo predloge iz modula **Kampanje** in izbrani poštni račun; potek pošiljanja je opisan v poglavju [CRM → Kampanje](crm.md#kampanje).

Podrobnosti o poljih, spremenljivkah in predogledu so v poglavju [Urejanje predlog → E-poštne predloge](urejanje-podlog.md#e-postne-predloge).

## Znamke e-pošte

**Dostop:** Seznami → Znamke e-pošte

Znamka e-pošte določa logotip, naziv, slogan, naslov in kontaktne podatke v skupni glavi kampanjskih sporočil. Ustvarite lahko več znamk, eno označite kot privzeto, na posamezni kampanji pa izberete aktivno znamko. Podrobnosti in polja so opisana v [CRM → Znamke e-pošte](crm.md#znamke-e-poste).

---

## Moduli

### Pregled aktivnih modulov

Na zavihku **Moduli** je prikazan seznam vseh modulov, ki jih sistem podpira. Za vsak modul so prikazani:

| Stolpec | Opis |
|---------|------|
| **Ime modula** | Naziv in kratek opis funkcionalnosti |
| **Status** | Aktiven / Neaktiven (pogojeno z licenco) |
| **Nastavitve** | Gumb **Konfiguracija** – prikaže se le za module s konfiguracijo |

### Stanje licence

V zgornjem delu zavihka so prikazani status licence, trenutni paket, datum poteka in zadnja sinhronizacija:

| Podatek | Opis |
|---------|------|
| **Status licence** | Stanje licence (v lokalni namestitvi npr. `LOCAL`). |
| **Trenutni paket / načrt** | Naziv aktivnega licenčnega paketa |
| **Datum poteka** | Datum izteka licence; kadar je licenca trajna, je izpisano **Trajna licenca** in datum ni prikazan. |
| **Zadnja sinhronizacija** | Datum in čas zadnje uspešne sinhronizacije z licenčnim strežnikom |

Gumb **Sinhroniziraj licenco** ročno sproži preverjanje stanja licence pri osrednjem strežniku Optima Prevent. To je koristno po nakupu novega modula ali podaljšanju licence.

### Konfiguracija modulov

Klik na gumb **Konfiguracija** pri posameznem aktivnem modulu odpre modalno okno z nastavitvami, specifičnimi za ta modul.

**Primer – modul Ocene tveganj (Rass):**

V nastavitvah modula Rass je mogoče konfigurirati **dinamično formulo** za izračun ocene tveganja. Skrbnik vnese matematično formulo, ki se aplicira na vrednosti parametrov tveganja (verjetnost, pogostost, resnost ipd.). Rezultat je numerična vrednost, ki se prikaže v poročilih ocene tveganja.

**Modul Varstvo pred požarom (Vpp):**

Nastavitve določajo pravila za samodejno preverjanje dokumentacije požarnega varstva. Spremembe veljajo takoj po shranitvi.

| Nastavitev | Pomen | Privzeto |
|---|---|---|
| **Mejni datum ocene požarne ogroženosti** | Ocene, izdelane pred tem datumom, so označene kot neustrezne. Vnesete lahko obliko `2021-01-01` ali `1. 1. 2021`. | 1. 1. 2021 |
| **Stopnja, od katere je obvezen požarni načrt** | Vrednost od 1 do 6. Pri stopnji **Ni znano** se načrt ne zahteva. | 3 |
| **Strogi način** | Če je vklopljen, so tudi manjkajoči dokumenti prikazani rdeče. Privzeto so prikazani kot **Ni evidentirano** (oranžno). | izklopljeno |
| **Preverjaj datum požarnega reda** | Preveri, da požarni red ni starejši od ocene požarne ogroženosti. | vklopljeno |
| **Preverjaj obveznost evakuacijskega načrta** | Če je vklopljeno, manjkajoč evakuacijski načrt šteje kot manjkajoč dokument. | izklopljeno |

---

## Nadgradnja sistema

**Dostop:** Sistem → Nastavitve → zavihek Nadgradnja

Na tem zaslonu spremljate različico sistema in izvajate posodobitve.

### Prikaz različic

| Element | Opis |
|---------|------|
| **Nameščena različica** | Trenutna verzija, nameščena na strežniku (pridobljena iz baze) |
| **Razpoložljiva različica** | Najnovejša različica na centralnem strežniku Optima Prevent |
| **Gumb Posodobi** | Prikaže se, ko je na voljo novejša različica ALI ko superadmin želi znova namestiti trenutno verzijo |
| **Gumb Revert to …** | Prikaže se le superadminu, kadar je lokalna različica novejša od strežniške |
| **Dnevnik sprememb** | Na desni strani zaslona – seznam novosti in popravkov za vse objavljene različice |

### Postopek samodejne nadgradnje

Ko kliknete **Posodobi**, sistem samodejno izvede naslednje korake:

1. **Prenos paketa** z osrednjega strežnika Optima Prevent
2. **Odstranitev zastarelih datotek**, ki so bile opredeljene v paketu za nadgradnjo
3. **Razširitev nove kode** na strežnik
4. **Izvedba odvisnosti in migracij** – `composer update` ter Artisan ukazi (`migrate`, `cache:clear`, `config:cache` …)
5. **Posodobitev različice** v podatkovni bazi

!!! warning "Varnostno opozorilo"
    Pred vsako nadgradnjo naredite **varnostno kopijo podatkovne baze in datotek**. Nadgradnja je enosmerna – sistem po nadgradnji ne more samodejno povrniti prejšnje različice.

    Možnost povrnitve (**Revert to …**) je dostopna le superadminu in se **ne priporoča** v produkcijskem okolju.

---

## Digitalno podpisovanje dokumentov

**Dostop:** Nastavitve → Potrdila / Akreditacije

Sistem OP5 podpira samodejno digitalno podpisovanje vseh generiranih PDF dokumentov (zapisniki, poročila, potrdila). Uporablja osebni digitalni certifikat, shranjen v datoteki s končnico **`.p12`** (PKCS#12), ki je zaščitena z geslom. Najpogosteje gre za certifikat **SIGENCA**.

!!! note "Kaj je .p12?"
    Končnica **`.p12`** je samo oznaka oblike datoteke, v kateri je shranjen osebni certifikat skupaj z zasebnim ključem. Datoteka je zaščitena z geslom, ki ga določi izdajatelj certifikata (običajno SIGENCA). To ni posebna vrsta dokumenta ali potrdila.

### Postopek nastavitve

1. Odprite **Nastavitve → Potrdila / Akreditacije**
2. Kliknite **Dodaj nov zapis**
3. V polju **Tip** izberite **Digitalno potrdilo**
4. Naložite datoteko osebnega certifikata s končnico **`.p12`** (običajno SIGENCA)
5. Vnesite **geslo datoteke `.p12`**
6. Shranite zapis

Po uspešni shranitvi sistem ob vsakem generiranju PDF dokumenta le-tega **samodejno digitalno podpiše**. Za podpisovanje se uporabi certifikat tipa **Digitalno potrdilo**, ki je izdan za **Sistem**.

### Pomen digitalnega podpisa

**Digitalno podpisan dokument je po veljavnosti enak originalnemu dokumentu.** Z digitalnim podpisom je zagotovljeno, da je dokument pristen in da po podpisu ni bil spremenjen; zato ga stranki ni treba posebej podpisovati ali overjati v papirni obliki.

V PDF dokumentu je vgrajen digitalni podpis, v vidnem podpisu pa so izpisani:

- **Digitalni podpis** (razlog podpisa),
- podjetje oziroma podpisnik,
- datum in čas podpisa.

!!! info "Preverjanje podpisa in dostop za stranke"
    Veljavnost digitalnega podpisa stranka ali prejemnik preveri v bralniku PDF (na primer Adobe Acrobat Reader) ali prek modula **Izdani dokumenti**. Digitalno podpisan dokument je v portalu stranke obravnavan enako kot vsak drug izvirni dokument.

---

## Številčenje dokumentov

**Dostop:** Sistem → Številčenje

Modul za samodejno številčenje omogoča definiranje pravil oštevilčevanja za vsako vrsto dokumenta posebej. To je referenčno mesto za nastavitev števcev, ki jih pred prvo produkcijsko uporabo samo preverite še v okviru [začetne nastavitve](zacetna-nastavitev.md#avtomaticno-stevilcenje-dokumentov).

!!! note "ERP in CRM številčenje"
    Ponudbe, pogodbe, projekti in delovni nalogi se številčijo samodejno v svojih modulih in niso del tega seznama. Ponudbe in pogodbe dobijo `PON-YYYY-NNNNN` oziroma `POG-YYYY-NNNNN` ob shranjevanju, projekti `PR-YYYY-NNNNN`, delovni nalogi pa `DN-YYYY-NNNNN` v CRM.

### Parametri oštevilčevanja

| Parameter | Opis |
|-----------|------|
| **Leto** | Vključi letnico v številko dokumenta (npr. `2024`) |
| **Stranka** | Vključi kratico ali šifro stranke |
| **Tip dokumenta** | Vključi oznako tipa dokumenta |
| **Zaporedna številka** | Samodejno naraščajoče zaporedje znotraj parametrov |

### Dokumenti s samodejnim številčenjem

- Delovna oprema in certifikati delovne opreme
- Zapisniki pregledov delovne opreme
- Zapisniki pregledov varnostne opreme
- Skupine tečajev in potrdila udeležencev
- Meritve
- Dokumenti ocen tveganj
- Pregledi SAPZ
- Zapisniki VPP pregledov
- Evakuacijske vaje

V seznamu so samo števci, ki jih moduli dejansko uporabljajo. Opuščeni števci so odstranjeni iz sistema.

---

## AI

AI funkcije so neobvezne. Omogoči jih superadmin ali administrator v zavihku **AI**; ko AI ni omogočen, se v aplikaciji ne prikažejo gumbi ali kartice z oznako AI.

V zavihku nastavite ponudnika, model za besedilo, neobvezni model za slike in API ključ ter preverite povezavo. Gumb **Preveri povezavo** pošlje kratko testno sporočilo in preveri, ali model vrne besedilo. Za Gemini uporabite stabilen model, na primer `gemini-flash-lite-latest`; za skeniranje nalepk izberite model, ki podpira slike. Administrator lahko nastavitve ureja; celoten ključ lahko razkrije samo superadmin.

AI pomočnik omogoča tudi pogovor o naloženem dokumentu (PDF, DOCX ali TXT do 20 MB) s citati strani in način **Zakonodaja** za kratke AI odgovore o slovenski zakonodaji in postopkih. Podrobnosti so v poglavju [AI funkcije](ai-funkcije.md).

Podrobna navodila, vključno z uporabo na nadzorni plošči, v mobilni aplikaciji, pri ponudbah, v CRM, v poročilih požarne varnosti, pri dokumentih in pravnih AI odgovorih, so v poglavju [AI funkcije](ai-funkcije.md).
