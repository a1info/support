# Delovna oprema

Modul Delovna oprema zagotavlja celovito evidenco strojev, naprav in orodij ter sledenje pregledom in certifikatom. Vključuje digitalni dostop prek QR kod za terensko delo.

---

## Pregled modula

| Komponenta | Opis |
|-----------|------|
| **Evidenca opreme** | Register vse delovne opreme z lastnostmi in fotografijami. |
| **Pregledi** | Evidenca prvih, periodičnih in kontrolnih pregledov. |
| **Zapisniki pregledov** | Združeni dokumenti, ki zajemajo več pregledov v en zapisnik. |
| **QR / ROA** | Hiter terenski dostop do podatkov opreme in pregled prek QR kode. |

**Dostop:** Glavna navigacija → Delovna oprema

!!! info "Mobilni seznam in stranka"
    V mobilni aplikaciji je seznam dosegljiv prek kartice **Delovna oprema**. Na vrhu seznama izberite stranko ali **Vse stranke**; privzeto je izbrana aktivna stranka iz prijave. Izbira filtrira samo mobilni seznam in ne spremeni aktivne stranke v spletnem sistemu.

---

## Evidenca delovne opreme

**Dostop:** Delovna oprema → Seznam delovne opreme

### Polja evidence

| Polje | Obvezno | Opis |
|-------|---------|------|
| **Stranka** | ✅ | Lastnik opreme. |
| **Poslovna enota** | — | PE znotraj stranke. |
| **Naziv opreme** | ✅ | Opisno ime naprave ali stroja. |
| **Serijska številka** | — | Tovarniška serijska številka. |
| **Inventarna številka** | — | Notranja inventarna oznaka organizacije. |
| **Tip / Model** | — | Šifrant tipa ali model opreme. |
| **Leto izdelave** | — | Letnica proizvodnje. |
| **Proizvajalec** | — | Ime proizvajalca ali dobavitelja. |
| **Slike** | — | Ena ali več fotografij opreme (JPG, PNG). |
| **Datum odpisa** | — | Datum, ko oprema ni več v aktivni uporabi. Oprema ostane v evidenci za zgodovinsko sledenje. |
| **Pregled – Velja (mes)** | — | Privzeta periodika pregleda v mesecih. Uporabi se pri novem pregledu in kot začetna vrednost v skupnem pregledu; posamezni pregled jo lahko spremeni. |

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

### Polja pregleda

| Polje | Obvezno | Opis |
|-------|---------|------|
| **Stranka** | ✅ | Stranka, pri kateri se pregled izvaja. |
| **Mikro lokacija** | — | Natančna lokacija znotraj objekta (npr. hala A, 1. nadstropje). |
| **Datum pregleda** | ✅ | Datum izvedbe pregleda. |
| **Veljavnost (mesecev)** | — | Rok veljavnosti pregleda v mesecih. Sistem samodejno izračuna datum izteka. Pri posameznem kosu se privzame periodika iz evidence opreme. |
| **Uporabnik / Naslov** | — | Odgovorna oseba ali naslov uporabnika opreme. |
| **Ustreza** | ✅ | Rezultat pregleda: **Da** (ustreza) ali **Ne** (ne ustreza). |
| **Oprema** | ✅ | Izbor enega kosa opreme iz tabele (en pregled = ena enota opreme). |

### Skupni pregled več kosov opreme

Za hkratno ustvarjanje pregledov za več kosov opreme:

1. Na seznamu **Delovna oprema → Seznam delovne opreme** označite želene kose.
2. Odprite **Skupne akcije → Skupni pregled**.
3. Preverite datum pregleda in po potrebi vnesite skupno veljavnost v polje **Pregled – Velja (mes)**.
4. V tabeli izbranih kosov lahko stolpec **Velja (mes)** uredite za vsak kos posebej.

Vsak kos ima v stolpcu **Velja (mes)** privzeto vrednost iz svoje evidence opreme (polje **Pregled – Velja (mes)**). Če oprema nima določene periodike, sistem uporabi **36 mesecev**. Zgornje polje **Pregled – Velja (mes)** je neobvezno: če vanj vnesete vrednost, se ta prenese na vse izbrane kose, posamezne vrednosti pa lahko nato še spremenite.

Ob shranjevanju se za vsak izbrani kos ustvari ločen pregled z lastno veljavnostjo in izračunanim datumom izteka. Ni treba vnaprej izbrati enotne veljavnosti za celoten zapisnik.

### Tipi pregledov

| Tip | Opis |
|-----|------|
| **Prvi** | Pregled pred prvo uporabo nove ali premeščene opreme. |
| **Periodični** | Redni pregled v skladu z zakonskimi zahtevami ali navodili proizvajalca. |
| **Kontrolni** | Izredni pregled po popravilu, nesreči ali sumu okvare. |

### Preizkusi po meri

Za specifične tipe opreme (npr. dvigala, tlačne posode) je mogoče dodati **preizkuse po meri**:

**Dostop:** Sistem → Nastavitve → Preizkusi po meri

Preizkusi po meri se prikažejo kot dodatna polja na obrazcu pregleda za ustrezni tip opreme.

### Kopiranje prejšnjega pregleda

!!! tip "Prihranek časa s kopiranjem"
    Če je rezultat pregleda enak ali podoben prejšnjemu (npr. periodični pregled brez sprememb), uporabite funkcijo **Kopiraj pregled**. Sistem prekopira vsebino prejšnjega pregleda, nastavi datum pregleda na današnji dan in znova izračuna datum veljavnosti. Spremenite samo morebitna odstopanja.

---

## Zapisniki pregledov

**Dostop:** Delovna oprema → Zapisniki

Zapisnik je uradni dokument, ki združuje enega ali več pregledov v en koheziven zapisnik za podpis in arhiviranje.

### Ustvarjanje zapisnika

**Dostop:** Delovna oprema → Zapisniki → **Dodaj zapisnik** (+)

Postopek:

1. **Izberite stranko** – določa, kateri pregledi so na voljo.
2. **Izberite preglede** – prikažejo se samo *prosti pregledi* (tisti, ki še niso vključeni v noben drug zapisnik).
3. **Dopolnite podatke:**

| Polje | Opis |
|-------|------|
| **Stranka / Poslovna enota** | Se prenese iz izbranih pregledov. |
| **Datum** | Datum sestave zapisnika. |
| **Tip pregleda** | Vrsta pregleda (npr. periodični, kontrolni). |
| **Merilniki** | Seznam inštrumentov in merilnikov, uporabljenih pri pregledu. |
| **Opombe** | Dodatne ugotovitve, priporočila ali pogoji. |

### Operacije nad zapisnikom

| Operacija | Opis |
|----------|------|
| **Uredi** | Popravite podatke, dokler zapisnik ni zaključen. |
| **Izbriši** | Možno le za nezaključene zapisnike. |
| **Dok. za stranko (PDF)** | Spustni seznam predlog za generiranje **PDF dokumenta za stranko** (digitalno podpisanega, če je podpisovanje nastavljeno) ali nalaganje **PDF po meri**. |
| **DOCX** | Spustni seznam predlog za generiranje datoteke DOCX za podpis in arhiviranje. |

V spustnem seznamu predlog je predloga, ki je bila **zadnjič uporabljena** za ta zapisnik, označena s kljukico ✓. Ko je PDF za stranko ustvarjen, se na njegovem mestu prikažeta ikoni za prenos in brisanje. Podrobnejši opis je v poglavju [Urejanje predlog → Generiranje dokumentov iz seznamov](urejanje-podlog.md).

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
