# Delovna oprema

<div class="op-video">
  <div class="op-video__label">Video vodnik</div>
  <div class="op-video__body">
    <strong>Optima Prevent – delovna oprema</strong>
    <span>Evidenca opreme, pregledi, zapisniki in QR kode · 6:58</span>
  </div>
  <a class="md-button md-button--primary" href="https://www.youtube.com/watch?v=s827ArQUgWE" target="_blank" rel="noopener">Predvajaj video</a>
</div>

Modul Delovna oprema zagotavlja celovito evidenco strojev, naprav in orodij ter sledenje pregledom in certifikatom. Vključuje digitalni dostop prek QR kod za terensko delo.

---

## Pregled modula

| Komponenta | Opis |
|-----------|------|
| **Evidenca opreme** | Register vse delovne opreme z lastnostmi in fotografijami. |
| **Pregledi** | Evidenca prvih, periodičnih in kontrolnih pregledov. |
| **Zapisniki pregledov** | Združeni dokumenti, ki zajemajo več pregledov v en zapisnik. |
| **QR / ROA** | Hiter terenski dostop do podatkov opreme in pregled prek QR kode. |
| **Opravila** | Evidenca opravil oziroma vzdrževanja delovne opreme. |
| **Tipi opreme** | Šifrant tipov oziroma kategorij delovne opreme (za skrbnike). |

**Dostop:** Glavna navigacija → Delovna oprema

!!! info "Mobilni seznam in stranka"
    V mobilni aplikaciji je seznam dosegljiv prek kartice **Delovna oprema**. Na vrhu seznama izberite stranko ali **Vse stranke**; privzeto je izbrana aktivna stranka iz prijave. Izbira filtrira samo mobilni seznam in ne spremeni aktivne stranke v spletnem sistemu.

---

## Evidenca delovne opreme

**Dostop:** Delovna oprema → Seznam delovne opreme

### Seznam in skupne akcije

Na seznamu **Delovna oprema → Seznam del. opreme** so stolpci **Naziv**, **Posl enota**, **Oddelek**, **Obrat**, **Mikro lokacija**, **Serijska št**, **Inv. št**, **Interna šifra**, **Kategorija**, **Proizv.**, **Model**, **Pregled / Velja / Ustreza** in **Opravila**. Na voljo so iskalnik, **Filtri**, **Vidni stolpci**, gumb **+** za novo opremo in gumb za uvoz podatkov.

V vrstici opreme so ikone za **Dodaj pregled** (plus, odpre nov pregled s to opremo), kopiranje opreme, urejanje in brisanje. V meniju **Skupne akcije** (po označitvi kosov) so **Prikaži QR kode**, **Skupni pregled**, **Izvozi** (skrbniki), **Briši zgodovino sprememb**, **Brisanje** in **Brisanje kaskadno**.

### Polja evidence

| Polje | Obvezno | Opis |
|-------|:-------:|------|
| **Stranka** | ✅ | Lastnik opreme; privzeto aktivna stranka. |
| **Poslovna enota** | ✅ | Poslovna enota znotraj stranke. |
| **Obrat** | — | Obrat stranke. |
| **Oddelek** | — | Oddelek stranke. |
| **Naziv** | ✅ | Opisno ime naprave ali stroja. |
| **Kategorija** | — | Šifrant kategorij delovne opreme. |
| **Mikro lokacija** | — | Natančna lokacija znotraj objekta (npr. hala A, 1. nadstropje). |
| **Proizvajalec** | — | Ime proizvajalca ali dobavitelja. |
| **Model** | — | Oznaka modela opreme. |
| **Serijska št.** | — | Tovarniška serijska številka; ob vnosu se preveri morebitno ujemanje pri stranki. |
| **Leto izdelave** | — | Letnica proizvodnje. |
| **Inventar. št.** | — | Notranja inventarna oznaka organizacije. |
| **Interna šifra** | — | Notranja šifra opreme. |
| **Priložena dokumentacija** (`doc`) | — | Besedilo z navodili in dokumentacijo; gumb **Teksti po meri**. |
| **Tehnične značilnosti** (`descr`) | — | Tehnični opis opreme; gumb **Teksti po meri**. |
| **Pregled – Velja (mes)** | — | Privzeta periodika pregleda v mesecih. Uporabi se pri novem pregledu in kot začetna vrednost v skupnem pregledu; posamezni pregled jo lahko spremeni. |
| **Datum odpisa** | — | Datum, ko oprema ni več v aktivni uporabi. Oprema ostane v evidenci za zgodovinsko sledenje. |

### Opozorilo o podvojeni serijski številki

Ob vnosu serijske številke sistem sproti preveri vse kose opreme iste stranke. Če najde ujemanje, pod poljem **Serijska št.** prikaže rumeno opozorilo **Serijska številka že obstaja pri tej stranki** in seznam obstoječe opreme (naziv, poslovna enota, lokacija, inventarna številka, po potrebi oznaka **Odpisano**). Povezava v opozorilu odpre podrobnosti obstoječe opreme.

Opozorilo je informativno. Shranjevanje popolnoma enakega kosa (ista poslovna enota, naziv, inventarna in serijska številka) je blokirano s sporočilom, da takšna delovna oprema v tej poslovni enoti že obstaja. Če je serijska številka enaka, ostali podatki pa se razlikujejo, sistem opozori, vendar shranjevanje dovoli.

### Urejanje opreme – Teksti po meri in polja po meri

Obrazec za urejanje opreme ima dva zavihka: **Delovna oprema** in **Dodatno**.

- Ob poljih **Priložena dokumentacija** in **Tehnične značilnosti** je gumb **Teksti po meri**. Odpre seznam pripravljenih besedil za polje; z kljukicami izberemo enega ali več tekstov in kliknemo **Dodaj**, da se vstavi v polje (npr. v **Tehnične značilnosti** dodamo `Nosilnost A` in `Teh. Spec XY`).
- Zavihek **Dodatno** vsebuje priloge (**Izberi datoteke**) in razdelek **Polja po meri** s prilagojenimi polji za delovno opremo (v demo okolju npr. ZAP01, d2, `select dev 01`, Interna oznaka, ID številka, Nosilnost, Dolžina, Tehnične karakteristike 1–5, Nosilnost po kotom 90, Nosilnost pod kotom 45 in Nosilnost pod kotom 45–60).
- Spremembe se shranijo šele s klikom **Shrani**; **Preklic** ali zapustitev obrazca jih zavrže.
- Spustni meni ob gumbu **Shrani** ponuja še **Shrani in dodaj** (shrani opremo in odpre prazen obrazec za nov kos) ter **Shrani in ustvari pregled** (shrani opremo in takoj odpre obrazec pregleda z izbrano opremo).

### Ogled posameznega kosa opreme

Na detajlnem pogledu opreme so razpoložljive naslednje informacije in operacije:

- **Pregled podatkov** – vsa zgoraj navedena polja.
- **Zgodovina pregledov** – seznam vseh preteklih pregledov z datumi in rezultati.
- **QR koda** – generirana QR koda za nalepke in terenski dostop (ROA).
- **Akcije** – urejanje, odpis, tiskanje QR kode.

!!! info "Datum odpisa"
    Ko opremi nastavite datum odpisa, sistem jasno označi, da oprema ni več v aktivni uporabi. Vsi pretekli pregledi ostanejo shranjeni za revizijsko sled. V mobilni aplikaciji za opremo z datumom odpisa ni mogoče vnesti novega pregleda ali povezati QR štike.

---

## Pregledi delovne opreme

**Dostop:** Delovna oprema → Pregledi → **Dodaj pregled** (+)

### Načini za začetek pregleda

- **Seznam pregledov → +** odpre prazen obrazec pregleda z iskalnikom opreme.
- **Seznam del. opreme → ikona plus v vrstici opreme (Dodaj pregled)** odpre obrazec pregleda z že izbrano opremo.
- **Seznam del. opreme → označitev več kosov → Skupne akcije → Skupni pregled** odpre skupni obrazec za več kosov hkrati.
- **Obrazec opreme → Shrani in ustvari pregled** shrani opremo in odpre nov pregled z njo.

Na seznamu **Pregledi delovne opreme** so stolpci **Zapisnik** (številka zapisnika), **Št. potrdila**, **Naziv**, **Posl. enota**, **Mikro lokacija**, **Serijska št.**, **Inv. št.**, **Pregled**, **Velja (mes)**, **Ustreznost**, **Priloge** in **Opravila** (uredi, kopiraj, izbriši). Skrbniki imajo v **Skupnih akcijah** na voljo izvoz in brisanje.

### Polja pregleda

| Polje | Obvezno | Opis |
|-------|:-------:|------|
| **Stranka** | ✅ | Stranka, pri kateri se pregled izvaja (privzeto aktivna stranka). Ob spremembi se osveži nabor opreme. |
| **Preglednik** | ✅ | Uporabnik, ki je pregled opravil; privzeto prijavljeni uporabnik. |
| **Datum pregleda** | ✅ | Datum izvedbe pregleda; privzeto današnji dan. |
| **Stanje** | ✅ | Rezultat pregleda: **Ustreza**, **Ne ustreza**, **V popravilu / okvari** ali **Ni najdeno**. Neuspešna stanja nastavijo veljavnost na 0 in ne izdajo potrdila. |
| **Pregled – Velja (mes)** | ✅ | Veljavnost pregleda v mesecih. Ob izbiri opreme se predizpolni iz evidence opreme, sicer na 36 mesecev; sistem izračuna datum izteka. |
| **Št. potrdila** | — | Prikazano pri urejanju obstoječega pregleda; ročna številka potrdila. |
| **Mikro lokacija** | — | Predizpolnjena iz opreme; lahko jo spremenite (sprememba se zapiše tudi na opremo). |
| **Ugotovitev pregleda** (`result`) | — | Besedilno polje z gumbom **Teksti po meri**; privzeto se predizpolni iz pripravljenega besedila. |
| **Oprema** | ✅ | Izbor enega kosa opreme iz tabele (radijski gumb). Tabelo lahko iščete in razvrščate po stolpcih; prikazani so zadnji pregled in oznaka **Pregledano danes**. |

Obrazec ima poleg zavihka **Pregled** še:

- **Preizkusi** – seznam preizkusov, določenih za kategorijo izbrane opreme (npr. *Staticni preizkus*); s kljukicami označite izvedbo in uspešnost ter vpišete izmerjeno vrednost in referenco.
- **Dodatno** – priloge (**Izberi datoteke**), meritve **Volt** in **Ohm** ter **Polja po meri** (npr. Uporabnik OVO, ttt, select 01).

Na dnu obrazca so **Preklic**, **Shrani** in v spustnem meniju **Shrani in dodaj** (nov obrazec brez izbrane opreme).

!!! warning "Pregled na isti datum"
    Če za izbrano opremo na izbrani datum že obstaja drug pregled, se nad obrazcem prikaže rumeno opozorilo **Za to opremo je na izbrani datum že vnesen pregled** s podatki o vnosu (uporabnik, čas, status) in povezavo **Odpri pregled**. V tabeli izbire opreme je kos, pregledan danes, označen z **Pregledano danes**.

### Skupni pregled več kosov opreme

Za hkratno ustvarjanje pregledov za več kosov opreme:

1. Na seznamu **Delovna oprema → Seznam delovne opreme** označite želene kose.
2. Odprite **Skupne akcije → Skupni pregled**.
3. Preverite datum pregleda in po potrebi vnesite skupno veljavnost v polje **Pregled – Velja (mes)**.
4. V tabeli izbranih kosov lahko stolpec **Velja (mes)** uredite za vsak kos posebej.

Na obrazcu skupnega pregleda so **Stranka** (zaklenjena), **Preglednik**, **Datum pregleda**, neobvezno polje **Pregled – Velja (mes)** z namigom *Skupna vrednost (neobvezno)* in **Mikro lokacija**. Tabela prikazuje izbrane kose s stolpci **Naziv**, **Posl. enota**, **Mikro lokacija**, **Serijska št.**, **Zadnji pregled**, **Velja (mes)** (za vsak kos), **Ustreznost** (*Da / Ne*) in **Ugotovitev pregleda**. Zavihek **Preizkusi** združuje preizkuse po kategorijah opreme.

Vsak kos ima v stolpcu **Velja (mes)** privzeto vrednost iz svoje evidence opreme (polje **Pregled – Velja (mes)**). Če oprema nima določene periodike, sistem uporabi **36 mesecev**. Zgornje polje **Skupna vrednost (neobvezno)** je neobvezno: če vanj vnesete vrednost, se ta prenese na vse izbrane kose, posamezne vrednosti pa lahko nato še spremenite.

Na dnu obrazca sta gumba:

- **Shrani** – za vsak izbrani kos ustvari ločen pregled z lastno veljavnostjo in izračunanim datumom izteka ter se vrne na seznam pregledov.
- **Ustvari zapisnik** – ustvari preglede in takoj odpre nov obrazec zapisnika z ustvarjenimi pregledi, izbranim preglednikom in datumom. Če so izbrani kosi iz več poslovnih enot, sistem opozori, da jih ni mogoče združiti v en zapisnik, in odpre obrazec brez predizbrane poslovne enote.

Kosi, ki so odpisani ali pripadajo drugi stranki, se preskočijo z opozorilom **Izpuščena oprema: N**.

### Tipi pregledov

| Tip | Opis |
|-----|------|
| **Prvi** | Pregled pred prvo uporabo nove ali premeščene opreme. |
| **Periodični** | Redni pregled v skladu z zakonskimi zahtevami ali navodili proizvajalca. |
| **Kontrolni** | Izredni pregled po popravilu, nesreči ali sumu okvare. |
| **Ob postavitvi** | Pregled ob postavitvi nove ali premeščene opreme. |

### Preizkusi po meri

Za specifične tipe opreme (npr. dvigala, tlačne posode) je mogoče dodati **preizkuse po meri**:

**Dostop:** Seznami → Preizkusi po meri

Na strani izberete **Tip** (npr. Delovna oprema, Ocena tveganja, SAPZ, Gasilniki, Hidranti, Teh. varnost), po potrebi **Kategorijo**, vnesete **Naziv**, **Zap. št.**, **Opis** in označite **Aktivno**. Preizkusi po meri se prikažejo kot dodatna polja na obrazcu pregleda za ustrezen tip opreme.

### Kopiranje prejšnjega pregleda

!!! tip "Prihranek časa s kopiranjem"
    Če je rezultat pregleda enak ali podoben prejšnjemu (npr. periodični pregled brez sprememb), uporabite funkcijo **Kopiraj pregled**. Sistem prekopira vsebino prejšnjega pregleda, nastavi datum pregleda na današnji dan in znova izračuna datum veljavnosti. Spremenite samo morebitna odstopanja.

---

## Zapisniki pregledov

**Dostop:** Delovna oprema → Zapisniki

Zapisnik je uradni dokument, ki združuje enega ali več pregledov v en koheziven zapisnik za podpis in arhiviranje.

### Seznam zapisnikov

Na seznamu **Delovna oprema → Zapisniki** so stolpci **Št. zapisnika**, **Datum dokumenta**, **Posl. enota**, **Tip pregleda**, **Št. opreme** (skupaj ter uspešni / neuspešni / v popravilu, npr. `5 (5/0/0)`), po potrebi **Status**, **Preglednik**, **PDF**, **DOCX** in **Opravila** (ogled, urejanje, brisanje). Skrbniki imajo v **Skupnih akcijah** izvoz in brisanje. Gumb **+** odpre nov zapisnik.

### Ustvarjanje zapisnika

**Dostop:** Delovna oprema → Zapisniki → **+** oziroma **Ustvari zapisnik** na obrazcu skupnega pregleda.

Postopek:

1. **Izberite stranko** – določa, kateri pregledi so na voljo (privzeto aktivna stranka).
2. **Izberite preglede** – prikažejo se samo *prosti pregledi* (tisti, ki še niso vključeni v noben drug zapisnik).
3. **Dopolnite podatke:**

| Polje | Opis |
|-------|------|
| **Stranka** | Stranka zapisnika; privzeto aktivna stranka. |
| **Poslovna enota** | Poslovna enota; pri predizbiri iz skupnega pregleda se prenese, če so vsi pregledi iz iste enote. |
| **Tip pregleda** | Vrsta pregleda iz šifranta za zapisnike (npr. periodični, kontrolni, prvi). |
| **Datum zapisnika** | Datum sestave zapisnika (privzeto današnji dan). |
| **Izvajalci** | Tabela preglednikov: uporabnik ter začetek in konec (oblika `dd.mm.yyyy hh:mm`); nova vrstica se doda z gumbom **Dodaj**, vrstica se odstrani z ikono za brisanje. |
| **Merilniki** | Večizbirni seznam inštrumentov oziroma merilnikov, uporabljenih pri pregledu. |
| **Rezultat zapisnika** (`result`) | Besedilo z ugotovitvijo; gumb **Teksti po meri** za vstavljanje pripravljenih besedil. |
| **Pregledi** | Tabela prostih pregledov s potrditvenimi polji; vrstni red lahko spremenite z vlečenjem. Izbrani pregledi se povežejo z zapisnikom in dobijo zaporedno številko potrdila, če je še nimajo. |
| **Dodatno → Metodologija / Dokumentacija** (`descr`) | Metodologija in dokumentacija pregleda; gumb **Teksti po meri**. |
| **Dodatno → Podatki o predhodnih pregledih** (`info_last`) | Podatki o predhodnih pregledih. |
| **Dodatno → Akreditacije** | Večizbirni izbor certifikatov oziroma akreditacij. |
| **Dodatno → Priloge** | Datoteke (**Izberi datoteke**). |
| **Dodatno → Polja po meri** | Dodatna polja za zapisnik (v demo okolju npr. `dzap1`, `eee`, `NOVI`). |

Na dnu obrazca sta **Preklic** in **Shrani**. Po shranjevanju se odpre seznam zapisnikov.

### Operacije nad zapisnikom

| Operacija | Opis |
|----------|------|
| **Ogled** (ikona očesa) | Odpre podroben pregled zapisnika s seznamom pregledov, izvajalci, rezultatom in komentarji. |
| **Uredi** | Popravite podatke zapisnika in izbor pregledov. |
| **Izbriši** | Izbriše zapisnik; pregledi se sprostijo in jih je mogoče vključiti v drug zapisnik. |
| **Dok. za stranko (PDF)** | Spustni seznam predlog za generiranje **PDF dokumenta za stranko** (digitalno podpisanega, če je podpisovanje nastavljeno) ali nalaganje **PDF po meri**. V demo okolju so na voljo predloge **del gen**, **eko v1** in **eko v2**. |
| **DOCX** | Spustni seznam istih predlog za generiranje datoteke DOCX za podpis in arhiviranje. |

Ob kliku na predlogo v meniju **Dok. za stranko** se PDF pripravi v ozadju; ko je dokument ustvarjen, se v vrstici namesto menija prikažeta ikoni za prenos in brisanje. Predloga, ki je bila **zadnjič uporabljena** za ta zapisnik, je v meniju označena s kljukico ✓. Podrobnejši opis je v poglavju [Urejanje predlog → Generiranje dokumentov iz seznamov](urejanje-podlog.md).

### Potrjevanje in Finance

- Ob shranitvi zapisnika sistem ustvari dokument. Če ima stranka za modul **Delovna oprema** aktiven dokumentni tok, je dokument v osnutku in ga je treba poslati v potrditev.
- Če aktivnega toka ni, se dokument **samodejno potrdi**.
- Potrjen dokument se prikaže v **ERP → Finance**, kjer so vidni vsi pregledi, datumi, statusi in število pregledov.
- Komentarji na posamezen kos opreme so vidni tudi v Finance; status komentarja je **Odprto / Narejeno / Preklicano**.

!!! info "Avtomatično oštevilčenje"
    Če je oštevilčenje konfigurirano za tip pregleda, zapisnik ob shranitvi samodejno dobi zaporedno številko (npr. ZAP-DO-2024-042).

---

## QR kode – ROA (Remote Object Access)

Vsak kos delovne opreme ima svojo edinstveno **QR kodo**, ki omogoča hiter terenski dostop do podatkov brez prijave v spletni vmesnik.

### Kaj prikaže skeniranje QR kode?

- Osnovne informacije o opremi (naziv, model, serijska številka).
- Datum in rezultat **zadnjega pregleda**.
- Datum izteka veljavnosti pregleda.
- Fotografije opreme (če so naložene).

### Nastavitve javnega dostopa

| Nastavitev | Lokacija | Opis |
|-----------|---------|------|
| **Javni prikaz** | Sistemske nastavitve → ROA | Privzeto **omogočeno** – QR kodo lahko skenira vsakdo brez prijave. |
| **Zahtevaj prijavo** | Sistemske nastavitve → ROA | Če aktivirate, je za ogled podatkov potrebna prijava. |

### Ustvarjanje pregleda s terena

Za ustvarjanje novega pregleda neposredno prek QR kode je potrebna **prijava sistemskega uporabnika** (enkrat na sejo):

```
1. Skenirajte QR kodo na opremi.
2. Kliknite »Dodaj pregled«.
3. Ob prvem dostopu v seji se prikaže prijavni obrazec.
4. Po prijavi izpolnite in shranite pregled neposredno na terenu.
```

!!! tip "Nalepke z QR kodo"
    QR kodo natisnite iz detajlnega pogleda opreme in jo nalepite na fizično opremo. Priporočamo laminiranje za dolgo vzdržljivost v industrijskem okolju.

---

## QR »bulk« ustvarjanje

**Dostop:** Seznami → QR ustvarjanje

Funkcija za masovno ustvarjanje QR kod je namenjena organizacijam, ki uvajajo sistematično označevanje opreme.

### Postopek ustvarjanja

#### Možnost A – Generiranje novih QR kod

1. Določite **število** QR kod, ki jih želite ustvariti.
2. Sistem generira »prazne« QR kode brez dodelitve opremi.
3. Natisnite QR kode in jih nalepite na opremo.
4. Ob prvem skeniranju nalepke izberete:
   - **Dodaj novo opremo** – ustvarite nov zapis v evidenci.
   - **Dodeli obstoječi** – povežete kodo z že obstoječo opremo v sistemu.

#### Možnost B – Uvoz iz CSV/Excel

Ustvarite datoteko CSV ali Excel s stolpcem URL naslovov (obstoječe QR kode ali zunanji sistemi) in jo uvozite v sistem.

| Stolpec CSV | Opis |
|------------|------|
| `url` | URL naslov, ki ga QR koda kodira. |
| `naziv` | (Neobvezno) Opis ali naziv opreme. |

### Prilagoditev izpisa

Na izpisu QR kod je mogoče dodati:

- **Logotip** organizacije ali stranke.
- **Kontaktne informacije** (telefon, e-pošta).
- **Naziv opreme** ali inventarno številko.
- **Navodila** za skeniranje.

!!! tip "Priporočena velikost nalepke"
    Za zanesljivo skeniranje s pametnim telefonom priporočamo QR kode velikosti vsaj **3 × 3 cm**. Za hrupna ali umazana okolja izberite laminat ali kovinsko nalepko.

!!! warning "Dodelitev QR kode je enkratna"
    Ko je QR koda dodeljena določenemu kosu opreme, je ne morete prerazporediti na drugo opremo. Zagotovite pravilno dodelitev pred namestitvijo nalepke.
