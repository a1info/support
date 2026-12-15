# Zaposleni

## Pregled modula

Modul **Zaposleni** je namenjen upravljanju evidenc delavcev vaših strank. Zagotavlja centralno mesto za vodenje osebnih podatkov zaposlenih, njihovih delovnih mest in organizacijske umestitve.

Modul je **tesno povezan z ostalimi moduli** sistema OP5:

| Modul | Povezava |
|---|---|
| Usposabljanja | Zaposleni so udeleženci usposabljanj; generirajo se zapisniki in potrdila |
| OVO (Osebna varovalna oprema) | Evidenca izdane opreme posameznemu delavcu |
| Delovna oprema | Zadolževanje zaposlenih z delovno opremo (orodje, stroji, službena vozila) |
| Zdravniški pregledi | Sledenje veljavnosti zdravniških spričeval; prikaz dejavnikov tveganja na profilu zaposlenega |
| Delovne nezgode | Zaposleni nastopajo kot ponesrečenci ali priče |
| Ocene tveganja | Tipična delovna mesta zaposlenih so osnova za OT |

**Dostop:** Glavni meni → Zaposleni

---

## Seznam zaposlenih

Ko je v zgornjem meniju izbrana **aktivna stranka**, seznam prikazuje samo zaposlene te stranke. Brez izbire aktivne stranke so prikazani zaposleni vseh strank. Seznam omogoča enoten nabor orodij za delo s preglednicami – filtriranje, razvrščanje po stolpcih, izbiro vidnih stolpcev in skupne akcije (glejte [Navigacija in skupne akcije](navigacija.md)).

### Elementi seznama

- **Tabela zaposlenih** — priimek, ime, delovno mesto, poslovna enota, status (aktiven/neaktiven) in delovni status
- **Desni panel** — gumbi za akcije in možnosti filtriranja

### Možnosti filtriranja

| Filter | Opis |
|---|---|
| Aktivni / neaktivni | Prikaz samo aktivnih, samo neaktivnih ali vseh zaposlenih |
| Delovni status | Prikaz zaposlenih po trenutnem delovnem statusu (Aktiven, Bolniški dopust, Porodniški dopust …) |
| Poslovna enota | Filtrirajte zaposlene po določeni lokaciji stranke |
| Delovno mesto | Prikaz po vrsti delovnega mesta |
| Iskanje po imenu | Hitro iskanje po priimku ali imenu |

---

## Dodajanje zaposlenega

**Dostop:** Zaposleni → gumb »Dodaj novega« ali »+«

### Polja obrazca

| Polje | Tip | Obvezno | Opis |
|---|---|---|---|
| Ime | Besedilo | Da | Osebno ime |
| Priimek | Besedilo | Da | Priimek |
| Datum rojstva | Datum | Ne | Rojstni datum (za izračun starosti in dokumentacijo) |
| Spol | Izbor | Ne | Moški / Ženski |
| Naslov | Besedilo | Ne | Stalno bivališče |
| E-pošta | Besedilo | Ne | Elektronski naslov (za obvestila) |
| Telefon | Besedilo | Ne | Kontaktna telefonska številka |
| Delovno mesto | Izbor | Da | Tipično delovno mesto (TDM) — osnova za ocene tveganja |
| Poslovna enota | Izbor | Da | Lokacija oz. enota, kjer je zaposleni razporejen |
| Oddelek | Izbor | Ne | Organizacijska enota znotraj poslovne enote; določa tudi odgovorno osebo |
| Obrat | Izbor | Ne | Obrat oziroma proizvodna lokacija |
| Aktiven | Da/Ne | — | Status zaposlenega; privzeto: Da |
| Delovni status | Izbor | Ne | Trenutno delovno stanje zaposlenega (Aktiven, Bolniški dopust, Porodniški dopust, Starševski dopust, Izobraževalni dopust, Neplačani dopust); privzeto: Aktiven |
| Zunanji ID | Besedilo | Ne | Ključ zapisa v zunanjem sistemu (npr. kadrovskem); osnova za integracijo |
| Šifra DM | Besedilo | Ne | Šifra delovnega mesta iz kadrovskega sistema |
| Stroškovno mesto | Besedilo | Ne | Šifra in naziv stroškovnega mesta |
| Specifični dejavniki tveganja | Besedilo | Ne | Posebnosti zaposlenega (alergije, kronične bolezni …), ki se prenašajo v zdravniške preglede |

### Delovno mesto (TDM)

Polje **Delovno mesto** poveže zaposlenega s **tipičnim delovnim mestom (TDM)**. TDM je standardiziran profil delovnega mesta, ki določa:

- tveganja in nevarnosti,
- zahtevana usposabljanja,
- predpisane zdravniške preglede,
- potrebno osebno varovalno opremo.

!!! info "Pomembno"
    Pravilna dodelitev delovnega mesta je ključna za avtomatsko predlaganje usposabljanj in zdravniških pregledov pri posameznemu zaposlenemu.

!!! note "Integracija s kadrovskim sistemom"
    Za povezavo z zunanjim kadrovskim sistemom so namenjena polja **Zunanji ID**,
    **Šifra DM**, **Stroškovno mesto**, **Oddelek** in **Obrat**. Podrobnosti:
    [Integracije – tehnični pregled](integracije-tehnicni-pregled.md#kadrovski-sistem-hris).

### Preverjanje podvojenih zapisov

Sistem OP5 **samodejno preverja podvojene zapise** na podlagi kombinacije ime + priimek + datum rojstva. Pred dokončnim shranjevanjem preverite opozorilo o morebitnem duplikatu.

!!! warning "Duplikati"
    Kljub avtomatskemu preverjanju pred vnosom sami preverite, ali zaposleni že obstaja v sistemu — zlasti pri strankah z večjim številom zaposlenih ali pri ponovnem uvajanju.

### Dodajanje fizične osebe (brez stranke-podjetja)

Če oseba ni zaposlena pri stranki-podjetju, je ne dodajajte pod obstoječo stranko. Uporabite gumb **Nova fizična oseba** na **desni strani** seznama zaposlenih.

| Gumb | Namen |
|---|---|
| **+** | Doda zaposlenega k trenutno izbrani stranki. |
| **Nova fizična oseba** | Odpre obrazec s stranko **Fizična oseba** in pripravljeno novo lokacijo. |

Postopek:

1. Kliknite **Nova fizična oseba**.
2. Vnesite ime, priimek in po želji datum rojstva, EMŠO, e-pošto, telefon, naslov, PŠ in mesto.
3. V razdelku **Lokacija** izberite **Obstoječo lokacijo** ali **Novo lokacijo**.
4. Pri novi lokaciji se naziv predlaga iz naslova; vnesite še naslov, PŠ in mesto.
5. Shranite. Odpre se kartoteka fizične osebe.

!!! tip "Skupna lokacija"
    Več fizičnih oseb na istem naslovu lahko uporablja isto lokacijo. Če pri drugi osebi vnesete isti naslov, sistem obstoječo lokacijo ponovno uporabi.

Podrobnosti: [Fizične osebe in stanovanjske stavbe](fizicne-osebe-in-stavbe.md).

---

## Upravljanje zaposlenih

### Urejanje zapisa

- Kliknite na **ime zaposlenega** v seznamu ali na ikono za urejanje (svinčnik).
- Odpre se obrazec z vsemi polji — spremenite željene podatke in shranite.

### Delovni statusi

Poleg osnovnega statusa (aktiven/neaktiven) ima vsak zaposleni **delovni status**, ki opisuje njegovo trenutno delovno stanje:

| Status | Pomen |
|---|---|
| **Aktiven** | Zaposleni aktivno dela. |
| **Bolniški dopust** | Začasna odsotnost zaradi bolezni. |
| **Porodniški dopust** | Odsotnost zaradi porodniškega dopusta. |
| **Starševski dopust** | Odsotnost zaradi starševskega dopusta. |
| **Izobraževalni dopust** | Odsotnost zaradi izobraževanja. |
| **Neplačani dopust** | Odsotnost brez nadomestila. |
| **Neaktiven** | Zaposleni ni več v delovnem razmerju (sistem ga nastavi samodejno ob odznačitvi polja Aktiven). |

Delovni status nastavite ročno v obrazcu zaposlenega. Če uporabljate modul **HRM**, sistem status posodablja tudi samodejno iz potrjenih odsotnosti (glej poglavje [HRM](hrm.md)). Vsaka sprememba statusa se zabeleži v zgodovini zapisa (kdo in kdaj).

!!! info "Vpliv na preglede veljavnosti"
    Zaposleni z delovnim statusom, ki ni **Aktiven**, so v poročilu **Periodika (Analitika)** označeni z ustrezno značko, iz e-poštnih opomnikov o potekih veljavnosti pa so izključeni. Tako sistem ne »lovi« veljavnosti zaposlenih med odsotnostjo.

### Zadolževanje opreme (Delovna oprema)

Zaposlenemu lahko dodelite v uporabo delovno opremo (npr. orodje, merilnike, službeno vozilo). Več zaposlenih lahko souporablja isto opremo, hkrati pa lahko določite, kdo izmed njih je **odgovorna oseba** za to opremo.

**Postopek zadolžitve:**
1. V seznamu kliknite na ime zaposlenega, da odprete **Kartoteko zaposlenega (Ogled)**.
2. Izberite zavihek **Zadolžena oprema**.
3. Kliknite gumb **»+ Zadolži«**.
4. Odpre se iskalno okno, kjer lahko poiščete opremo (po nazivu, serijski ali inventarni številki). Prikazana je le oprema podjetja, v katerem je delavec zaposlen.
5. Izpolnite polja (označite ali je zaposleni odgovoren, vpišite datum zadolžitve in morebitno opombo).
6. Shranite.

*Opomba: Ko zaposleni vrne opremo, v urejanju zadolžitve vnesite »Datum vračila«. S tem se ohrani sledljivost, oprema pa ni več aktivno na delavcu.*

### Deaktivacija zaposlenega

Zaposlenih z obstoječo zgodovino **ni mogoče izbrisati** (če imajo na primer opravljene preglede, usposabljanja ali zadolženo opremo) — evidenca preteklih usposabljanj in dokumentov mora ostati nespremenjena.

Namesto brisanja zaposlene **deaktivirajte**:

1. Odprite zapis zaposlenega.
2. Odznačite polje **Aktiven**.
3. Shranite.

Ob deaktivaciji se delovni status samodejno nastavi na **Neaktiven**; ob ponovni aktivaciji se povrne na **Aktiven**.

Deaktiviran zaposleni:

- se ne prikazuje v operativnih pregledih in izbirah,
- ohrani vse zgodovinske zapise,
- ga je mogoče kadar koli **ponovno aktivirati**.

### PDF poročilo zaposlenega

Za vsakega zaposlenega je možno generirati **PDF poročilo z zgodovino** — pregled vseh povezanih evidenc:

- opravljenih usposabljanj in veljavnih potrdil,
- zdravniških pregledov,
- zadolžene delovne opreme in OVO,
- delovnih nezgod (kot ponesrečenec ali priča),
- trenutnega delovnega statusa zaposlenega.

Poročilo vsebuje glavo z logotipom in podatki vašega podjetja.

**Dostop:** Kliknite na zaposlenega → gumb »PDF poročilo« ali ikona za tiskanje.

---

## Povezava z IT računom

Sistem OP5 omogoča hitro **povezavo evidence zaposlenega z IT uporabniškim računom** za dostop do aplikacije.

### Postopek

1. Odprite zapis zaposlenega (zavihek Dodatno).
2. Obkljukajte gumb **»Ustvari uporabniški račun (Login)«**.
3. Sistem samodejno ustvari račun, kjer kot prijavno ime nastavi e-pošto zaposlenega.

### Prednosti povezave

- **Avtomatska sinhronizacija podatkov** — spremembe v evidenci zaposlenega se odrazijo na uporabniškem računu.
- **Dostop do HRM orodij** — omogoča zaposlenemu prijavo v portale za:
    - evidenco prisotnosti in delovnega časa,
    - vlogo za dopust in odsotnosti,
    - vpogled v lastna potrdila in dokumente.

!!! info "Podrobnosti"
    Za nastavitev pravic in vlog IT računov glejte razdelek **Uporabniki** v sistemski dokumentaciji.

---

## Uvoz zaposlenih iz Excel datoteke

Za masovni vnos zaposlenih (npr. pri novi stranki) uporabite **uvoz iz Excel datoteke**.

**Predloga:** `tplExcelImportEmp.xlsx` — v oknu za uvoz je na voljo povezava **Primer datoteke za uvoz**.

### Postopek uvoza

1. V OP5 izberite aktivno stranko (zgornji meni). Brez izbrane aktivne stranke je gumb za uvoz onemogočen.
2. Pojdite na **Zaposleni → Seznam zaposlenih** in kliknite ikono za uvoz (ob gumbu Dodaj).
3. V oknu **Zaposleni – Uvozi** prenesite predlogo s povezavo **Primer datoteke za uvoz**.
4. Odprite jo v LibreOffice Calc ali Excelu, vnesite ali prilepite podatke pod naslovno vrstico in shranite datoteko (`.xlsx`, `.xls` ali `.csv`, UTF-8).
5. V oknu za uvoz izberite datoteko in kliknite **Zaznaj stolpce in poveži**.
6. Preverite zemljevid stolpcev (**Stolpec v datoteki → Se poveže v**). Sistem stolpce samodejno poveže po imenu; povezave lahko ročno spremenite ali posamezen stolpec izključite z izbiro **Preskoci**.
7. Kliknite **Zaženi uvoz** in pregledajte rezultat (število uvoženih, preskočenih in neuspešnih vrstic).

### Povezava stolpcev (mapiranje polj)

Obvezna polja sta **Name (name)** in **Surname (surname)** (označena z `*`). Ostala standardna polja so neobvezna:

| Stolpec v datoteki | Polje v aplikaciji |
|---|---|
| `name`, `surname` | Ime, priimek (obvezno) |
| `persid` | EMSO |
| `address`, `zip`, `city` | Naslov, poštna številka, kraj |
| `tel`, `email` | Telefon, e-pošta |
| `note`, `descr` | Opomba, opis |
| `date_emp`, `date_wp` | Datum zaposlitve, datum na delovnem mestu |
| `edu_level`, `gender` | Izobrazba, spol |
| `datebirth` | Datum rojstva |
| `wp` | Delovno mesto |
| `nr_disability` | Stopnja invalidnosti |
| `s_tax` / `stax` | Davčna številka |
| `loc_id` | Lokacija (če je navedena) |

V zemljevidu se samodejno ponudijo tudi **polja po meri** za tabelo `custemployee` (npr. `rrrrr`, `tip delavca`), kar omogoča uvoz lastnih atributov skupaj s standardnimi podatki.

!!! tip "Preverite povezave pred uvozom"
    Okno zemljevida prikaže število zaznanih stolpcev, povezanih stolpcev in preskočenih stolpcev. Če je obvezno polje nepovezano, je gumb **Zaženi uvoz** onemogočen, dokler povezave ne dopolnite.


!!! important "UTF-8 kodiranje"
    Datoteko vedno shranite s kodiranjem **UTF-8**, da zagotovite pravilen prikaz šumnikov (č, š, ž). V LibreOffice izberite: Datoteka → Shrani kot → Format: CSV (UTF-8) ali ustrezni Excel format.

!!! tip "Testni uvoz"
    Pred uvozom celotnega seznama najprej uvozite 3–5 testnih vrstic in preverite rezultat. Tako hitro odkrijete morebitne napake v strukturi datoteke.

!!! note "Aktivna stranka"
    Pred uvozom preverite, da je v zgornjem meniju izbrana **pravilna aktivna stranka**. Uvoženi zaposleni bodo dodeljeni izbrani stranki in izbrani poslovni enoti.

!!! tip "Samodejna sinhronizacija namesto uvoza"
    Če se podatki o zaposlenih spreminjajo v drugem sistemu, uvoz ni edina
    možnost. Povezava je opisana v [Integracije – tehnični pregled](integracije-tehnicni-pregled.md#kadrovski-sistem-hris).