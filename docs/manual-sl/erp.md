# ERP (Upravljanje ponudb, pogodb, storitev in financ)

Modul **ERP** je namenjen centraliziranemu vodenju prodajnih aktivnosti. Omogoča upravljanje šifranta storitev, pripravo in izdajanje ponudb, vodenje dolgoročnih pogodb s strankami ter spremljanje obračunskih obdobij in pregled dokumentov, projektov in delovnih nalogov v modulu **Finance**.

!!! note "Povezava z Business Central"
    Za samodejni prenos sprejetih ponudb in aktivnih pogodb v Business Central
    glejte [ERP – Sinhronizacija z Business Central](erp-sinhronizacija.md).

---

## Pregled modula

ERP modul združuje naslednje sklope, ki med seboj sodelujejo pri pripravi prodajne in finančne dokumentacije:

- **Ponudbe:** priprava ponudb z izvozom v Word (Docx) in Excel.
- **Finance:** skupni pregled potrjenih dokumentov iz usposabljanja, delovne opreme in ERP ter pregled projektov in delovnih nalogov po statusu.
- **Pogodbe:** evidenca naročniških razmerij z obračunskimi obdobji, priponkami ter izvozom v Excel.
- **Storitve (šifrant):** osnovna baza storitev in produktov.
- **Cenik po strankah:** posebne cene in popusti storitev za posamezne stranke.

### Dostop in pravice

**Glavni meni → ERP**

Podmeni je razporejen: **Ponudbe → Finance → Pogodbe → Storitve → Cenik po strankah**.

Vidnost posameznih sklopov modula je odvisna od dodeljenih pravic:

| Pravica | Sklop |
|---------|-------|
| `view_erp_service` / `manage_erp_service` | Storitve (šifrant) |
| `view_erp_offer` / `manage_erp_offer` | Ponudbe in cenik po strankah |
| `view_erp_contract` / `manage_erp_contract` | Pogodbe |
| `view_erp_finance` / `manage_erp_finance` | Finance – dokumenti, projekti in naloge |

Pravice za Finance niso del privzetih pravic uporabnika/operaterja; privzeto jih imata **admin** in **superadmin**. Dodelite jih finančni vlogi. Pravice se dodeljujejo prek vlog uporabnikov (glejte poglavje *Uporabniki in pravice*). Modul ERP je vključen v licenčna paketa **1** in **9** (glejte poglavje *Sistemske nastavitve*).

---

## Storitve (Šifrant)

Preden začnete z ustvarjanjem ponudb in pogodb, uredite šifrant storitev. To omogoča hitro dodajanje postavk na dokumente brez ročnega vpisovanja cen.

### Dodajanje in urejanje storitve

| Polje | Opis |
|-------|------|
| **Naziv** | Ime storitve ali produkta (obvezno polje). |
| **Koda / Zunanja koda** | Interna šifra storitve ali šifra iz vašega računovodskega programa. |
| **Cena in davek** | Osnovna neto cena in stopnja davka (%). |
| **Merska enota** | Enota mere (npr. kos, ura, km, pavšal). |
| **Tip storitve** | Poljubna kategorizacija storitev. |
| **Status (Aktivno)** | Neaktivne storitve se ne prikazujejo pri izdelavi novih ponudb in pogodb. |

!!! tip "Hitro dodajanje"
    Ko storitev dodate v šifrant s ceno, se ob izbiri storitve na ponudbi ali pogodbi **cena samodejno izpolni**. Če za izbrano stranko obstaja zapis v **ceniku po strankah**, ima ta prednost pred ceno iz šifranta.

---

## Ponudbe (Offers)

### Ustvarjanje ponudbe

| Podatek | Opis |
|---------|------|
| **Številka ponudbe** | Ob shranjevanju sistem dodeli številko v obliki `PON-YYYY-NNNNN` (npr. `PON-2026-00001`). Če polje pustite prazno, se številka dodeli samodejno; lahko vnesete tudi svojo. Številka je enolična. |
| **Stranka** | Izbira naročnika iz baze strank. |
| **Posl. enota** | Izbrana poslovna enota stranke (uporabi se tudi na Word dokumentu). |
| **Datumi** | Datum izdaje in datum veljavnosti ponudbe. |
| **Opombe** | Poljuben tekst, ki se prikaže na dnu ponudbe. |

### Postavke ponudbe

Na ponudbo dodajate storitve iz šifranta. Za vsako postavko lahko določite:

- **Storitev** – izbira iz šifranta (obvezen podatek).
- **Naziv (po meri)** – po želji povozite naziv storitve na dokumentu.
- **Objekt dela** – povezava postavke na konkretno izvedeno delo stranke (delovno mesto, zapisnik delovne opreme, zapisnik varnostne opreme, izobraževanje, dokument OTV ali požarna varnost). Ob spremembi stranke se izbrani objekti počistijo, saj pripadajo prejšnji stranki.
- **Količina** – obvezno polje.
- **Cena** – sistem predlaga ceno (šifrant ali cenik stranke), lahko jo povozite.
- **Popust (%)** – popust v odstotkih.
- **DDV (%)** – stopnja davka; ob izbiri storitve se predlaga iz šifranta.

Pod tabelo postavk sistem sproti izračunava **Skupaj brez DDV**, **DDV** in **Skupaj z DDV**.

### Statusi ponudb

Status ponudbe spreminjate z gumbi ob trenutnem statusu. Sistem dovoljuje le predpisane prehode:

| Status | Možni prehodi | Pomen |
|--------|---------------|-------|
| **Osnutek** | → Poslano | Ponudba je v pripravi. |
| **Poslano** | → Sprejeto, Zavrnjeno, nazaj v Osnutek | Ponudba je poslana stranki. |
| **Sprejeto** | (končni status) | Stranka je ponudbo sprejela. |
| **Zavrnjeno** | → nazaj v Osnutek | Ponudba je zavrnjena; za ponovno oddajo jo vrnite v osnutek. |

### Povezava s CRM nalogami

Ponudbo lahko povežete z delovnimi nalogami v modulu **CRM**:

- **Ustvari nalogo** — gumb v glavi obrazca ponudbe ali ikona naloge na seznamu ponudb odpre okno za novo nalogo. Stranka, naziv in povezava na ponudbo se izpolnijo samodejno; naloga je privzeto označena kot **delovni nalog (DN)**.
- **Povezane naloge** — na dnu obrazca ponudbe je seznam nalog, povezanih s ponudbo (naziv, številka DN, termin, izvajalec, status); nalogo odprete in uredite z ikono svinčnika.
- Ob **brisanju ponudbe** se naloge ne izbrišejo — povezava na ponudbo se samo odstrani.

### Izvoz ponudbe

- **Word (Docx):** na seznamu ponudb izberite ikono Word in predlogo dokumenta. Privzeta predloga *Ponudba* samodejno izpolni glavo podjetja (naziv, naslov, registrska številka, e-pošta, spletna stran in logotip), podatke stranke in poslovne enote, tabelo postavk (količina, cena, popust, DDV, znesek vrstice) ter skupne zneske. Predloge urejate v poglavju *Urejanje predlog*, razpoložljive spremenljivke pa so opisane v poglavju *Legenda spremenljivk*; izpisani dokumenti se zabeležijo v evidenci izdanih dokumentov.
- **Excel:** z zelenim gumbom na seznamu izvozite seznam ponudb (številka, stranka, poslovna enota, datumi, status ter izračunani zneski).

### Dokumentni tok

Ponudbe lahko vključite v **dokumentni tok potrjevanja** (pošiljanje v potrditev, potrjevanje, zavrnitev, vrnitev v popravek). Možnost se prikaže, ko ima stranka nastavljen potek za modul ERP – glejte poglavje *Dokumentni tok in potrjevanje*. Potrjena ponudba se prikaže v **ERP → Finance**. Če stranka nima aktivnega toka, se ponudba samodejno potrdi.

---

## Pogodbe (Contracts)

### Podatki o pogodbi

| Polje | Opis |
|-------|------|
| **Številka** | Ob shranjevanju sistem dodeli številko v obliki `POG-YYYY-NNNNN` (npr. `POG-2026-00001`). Če polje pustite prazno, se številka dodeli samodejno; lahko vnesete tudi svojo. Številka je enolična. |
| **Stranka / Posl. enota** | Naročnik in izbrana poslovna enota. |
| **Naziv** | Ime ali predmet pogodbe (obvezno polje). |
| **Obdobje (obračunski cikel)** | Kako pogosto se storitev izvaja/zaračunava: **Mesečno, Letno, Ostalo**. |
| **Datum od – do** | Časovni okvir veljavnosti pogodbe. |
| **Šifra po meri** | Številka pogodbe iz fizičnega arhiva ali zunanjega sistema. |
| **Opombe** | Poljubno besedilo. |

### Statusi pogodb

| Status | Možni prehodi | Pomen |
|--------|---------------|-------|
| **Aktivno** | → Pavzirano, Zaključeno | Pogodba je v izvajanju. |
| **Pavzirano** | → Aktivno, Zaključeno | Izvajanje je začasno zaustavljeno. |
| **Zaključeno** | → Aktivno | Pogodba je potekla ali prekinjena; po potrebi jo ponovno aktivirate. |

### Postavke pogodbe

Postavke delujejo enako kot pri ponudbah: izbira storitve, **objekt dela**, količina, cena in popust. Cena se predlaga iz šifranta oziroma cenika stranke. Pod tabelo se izpiše **Skupaj**.

### Obračunska obdobja

Vsaki pogodbi lahko dodate **obračunska obdobja** za spremljanje zaračunavanja:

| Polje | Opis |
|-------|------|
| **Obdobje** | Oznaka obdobja (npr. `2026-10`). |
| **Znesek (€)** | Znesek za obdobje. |
| **Status** | **Odprto**, **Fakturirano** ali **Plačano**. |

Na seznamu pogodb se pri vsaki pogodbi izpiše seštevek **odprtih** (še nefakturiranih) zneskov.

### Upravljanje z datotekami (priponke)

Pri vsaki pogodbi lahko naložite poljubno število datotek (do 20 MB na datoteko) in jih tudi izbrišete neposredno v obrazcu. Ob brisanju pogodbe se datoteke izbrišejo iz sistema.

!!! tip "Digitalni arhiv"
    Po podpisu fizične pogodbe dokument skenirajte (PDF) in ga naložite med priponke pogodbe – arhiv bo vedno dostopen z enim klikom na seznamu pogodb (ikona sponke).

### Izvoz pogodbe

- **Excel:** z zelenim gumbom izvozite seznam pogodb (številka, naziv, stranka, poslovna enota, datumi, cikel, status, zunanja koda, skupaj in odprto za obračun).

### Dokumentni tok

Tudi pogodbe lahko vključite v dokumentni tok potrjevanja (enako kot ponudbe). Potrjena pogodba se prikaže v **ERP → Finance**; brez aktivnega toka se samodejno potrdi.

---

## Finance

**Glavni meni → ERP → Finance**

Finance je skupni pregled dokumentov in delovnih nalogov. Sestavljen je iz dveh zavihkov:

- **Dokumenti** — potrjeni dokumenti iz modulov **Usposabljanje**, **Delovna oprema** in **ERP** (ponudbe, pogodbe).
- **Projekti in naloge** — pregled projektov in delovnih nalogov po statusu.

### Dokumenti

- Privzeto so prikazani samo **potrjeni dokumenti**.
- Filter **Prikaži vse dokumente** je privzeto **izklopljen**. Ko ga vklopite, se prikažejo tudi osnutki, dokumenti v potrjevanju in zavrnjeni dokumenti.
- Iskanje po številki dokumenta, nazivu, izvorni kodi ali stranki; filtri po modulu in statusu financ.
- Klik na dokument odpre podrobnosti z zavihki **Vsebina dokumenta**, **Komentarji** in **Dokumentni tok**.
- Prikazano je **število pregledov** (delovna oprema), **število udeležencev** (usposabljanje) oziroma **število postavk** (ERP).
- Statusi financ: **Odprto**, **Narejeno**, **Preklicano**.
- Dokumenti, potrjeni brez aktivnega dokumentnega toka, so označeni z **Samodejno potrjeno**.
- Izdelava računov v tej različici še ni vključena; Finance je pregled potrjenih dokumentov ter projektov in delovnih nalogov.

### Projekti in naloge

Zavihek prikazuje dve tabeli:

- **Projekti** — vsi projekti ne glede na status; prikazani so številka projekta, naziv, stranka, skrbnik, status, zaključek, odstotek dokončanja in status financ.
- **Naloge** — samo **delovni nalogi (DN)**, ne pa tudi običajne naloge in opomniki. Prikazani so številka DN, naziv, projekt, stranka, izvajalec, status, zaključek in status financ.

Filtri in prikaz:

- **Status** — Vsi statusi, Planirano, Odprto, Končano, Preklicano. Izbrani status velja za obe tabeli.
- **Status v financah** — Odprto, Narejeno, Preklicano.
- **Iskanje** — po številki projekta/DN, nazivu, stranki, projektu ali opisu.
- Gumbi s števci pri statusih seštejejo projekte in delovne naloge. Vsaka tabela ima svoj seznam in ločeno številčenje strani.
- **Obstoječe naloge niso samodejno označene kot delovni nalogi.** Če jih želite prikazati tukaj, jih v CRM odprite, obkljukajte **Delovni nalog (DN)** in shranite.

Finančne akcije:

- Gumbi **Označi kot zaključeno**, **Prekliči** in **Ponovno odpri** so na voljo samo uporabnikom s pravico `manage_erp_finance`.
- Akcije so prikazane samo pri **končanih nalogah** oziroma pri projektih s statusom **Končano** ali **100 % dokončanjem**; preklicani zapisi ter planirani in odprti projekti brez 100 % dokončanja so v tem pogledu samo za branje.
- Označitev projekta v financah hkrati posodobi status financ pri vseh njegovih nalogah.

!!! tip "Povezava z dokumentnim tokom"
    Za nastavitev potrjevalcev, samodejno potrjevanje in komentarje glejte poglavje [Dokumentni tok in potrjevanje](dokumentni-tok.md).

!!! info "Izdane datoteke"
    Za pregled PDF/DOCX datotek, različic in objave stranki uporabite **Analitika → Izdani dokumenti**. Za stranko se objavijo samo potrjene, aktivne PDF datoteke; DOCX ostane intern. Podrobnosti so v poglavju [Izdani dokumenti in različice](izdani-dokumenti.md).

---

## Cenik po strankah {: #cenik }

**Glavni meni → ERP → Cenik po strankah**

Cenik omogoča, da za posamezno stranko določite **posebno ceno in popust** za storitev:

- **Dodajanje:** izberite stranko in storitev ter vnesite ceno in popust.
- **Urejanje:** z ikono svinčnika spremenite obstoječi zapis.
- **Brisanje:** z ikono koša odstranite zapis.

Cena iz cenika se **samodejno uporabi** ob izbiri storitve na ponudbi ali pogodbi za to stranko, prav tako pa se postavke preravnajo ob spremembi stranke na dokumentu.

---

## Nastavitve

- **Številčenje:** ponudbe in pogodbe dobijo številko samodejno ob shranjevanju (`PON-YYYY-NNNNN`, `POG-YYYY-NNNNN`). V *Sistemu številčenja* jih ne upravljate več. Projekti in delovni nalogi se številčijo v CRM (`PR-YYYY-NNNNN`, `DN-YYYY-NNNNN`).
- **Word predloge:** predloge za ponudbe pripravite v *Urejanje predlog* (vrsta predloge `offer`); razpoložljive spremenljivke so opisane v poglavju *Legenda spremenljivk*.
- **Dokumentni tok:** potek potrjevanja za posamezno stranko nastavite na strani *Dokumentni tok* (modul `ERP`). Če tok ni aktiven, se dokumenti samodejno potrdijo in prikažejo v Finance.
- **Pravice:** dostop do sklopov modula se ureja prek vlog uporabnikov (pravice `view_erp_*` / `manage_erp_*`). Za Finance sta namenjeni `view_erp_finance` in `manage_erp_finance`.

---

## AI predlog opombe

V obrazcu ponudbe je ob polju **Opomba** gumb **Predlog opombe (AI)**. Prikaže se samo, ko je AI omogočen. AI pripravi kratko opombo iz kupca in izbranih storitev; če je opomba že izpolnjena, je pred zamenjavo potrebna potrditev. Opombo vedno preglejte pred shranjevanjem.

Podrobnosti: [AI funkcije](ai-funkcije.md).
