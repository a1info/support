# Požarna varnost

<div class="op-video">
  <div class="op-video__label">Video vodnik</div>
  <div class="op-video__body">
    <strong>Optima Prevent – požarna varnost</strong>
    <span>Trgovina AAB Kranj: nastavitve objekta in pregled evidenc · 5:14</span>
  </div>
  <a class="md-button md-button--primary" href="https://www.youtube.com/watch?v=7Nd3ARDi_3Q" target="_blank" rel="noopener">Predvajaj video</a>
</div>

Modul **Požarna varnost** omogoča celovito vodenje evidenc požarne varnosti v skladu z načrtom požarne varnosti posameznega objekta.

!!! tip "Samodejno shranjevanje"
    Med izpolnjevanjem se obrazec samodejno shranjuje kot osnutek. Če se stran zapre ali seja poteče, ga ob vrnitvi obnovite. Podrobnosti: [Samodejno shranjevanje in osnutki](samodejno-shranjevanje.md).

---

## Pregled modula

Modul pokriva vse ključne evidence, ki jih zahteva zakonodaja s področja varstva pred požarom:

- dokumentacijo požarnega varstva (ocena požarne ogroženosti, požarni red, požarni načrt, evakuacijski načrt),
- evidence aktivne požarne zaščite (APZ),
- ročne gasilnike,
- usposabljanja zaposlenih,
- vaje evakuacije,
- kurilne in dimne naprave,
- strelovode,
- elektro naprave,
- odgovorne osebe,
- hidrantne liste,
- evidenco požarov in eksplozij.

### Dostop

**Glavni meni → Požarna varnost → Seznam objektov**

!!! info "Aktivna stranka"
    Prikazani objekti so odvisni od trenutno izbrane stranke. Pred pregledom ali vnosom preverite, da imate v orodni vrstici izbrano ustrezno stranko.

---

## Objekti požarne varnosti

Vsaka stranka ima lahko enega ali več objektov požarne varnosti. Vsak objekt je osnovna enota, na katero se navezujejo vse evidence.

### Dodajanje novega objekta

Kliknite gumb **Dodaj objekt** na seznamu objektov.

### Dodajanje stanovanjske stavbe

Če objekt ni povezan s stranko-podjetjem, ampak gre za stanovanjsko stavbo, uporabite gumb **Nova stanovanjska stavba** na **desni strani** seznama objektov.

| Gumb | Namen |
|---|---|
| **+ / Dodaj objekt** | Doda objekt k trenutno izbrani stranki. |
| **Nova stanovanjska stavba** | Odpre obrazec s skupno evidenco **Stanovanjske stavbe** in pripravljeno novo lokacijo. |

Postopek:

1. Kliknite **Nova stanovanjska stavba**.
2. Izpolnite podatke o objektu (naziv, stopnja ogroženosti, površina, etaže, kataster itd.).
3. V razdelku **Lokacija** izberite **Novo lokacijo** ali **Obstoječo lokacijo**.
4. Pri novi lokaciji se naziv predlaga iz naslova; vnesite naslov, PŠ in mesto.
5. Shranite in objektu dodajte gasilnike, hidrante ter preglede.

!!! info "Lastnik in najemnik"
    Pri stanovanjskih stavbah se polji **Lastnik objekta** in **Uporabnik / najemnik** ne prikazujeta. Stavba je lokacija oziroma objekt, ne stranka.
    Če ima stavba upravnika ali lastnika, ki je že stranka v sistemu, uporabite običajni postopek **Dodaj objekt** z izbiro te stranke.

Podrobnosti: [Fizične osebe in stanovanjske stavbe](fizicne-osebe-in-stavbe.md).

### Nastavitve objekta (Uredi)

Na strani objekta z gumbom **Uredi** odpremo nastavitve objekta v dveh zavihkih:

**Zavihek Objekt**

- **Naročnik in stranke:** aktivnost objekta, stranka, lokacija, lastnik objekta ter uporabnik oziroma najemnik objekta.
- **Podatki o objektu:** naziv objekta, stopnja požarne ogroženosti, število oseb v objektu, bruto tlorisna površina, višina objekta, število etaž, namen uporabe, lastnosti uporabnikov in opis.
- **Usposabljanja VPP ODG:** izbira enega ali več tipov usposabljanj za začetno gašenje in evakuacijo.

**Zavihek Dodatno**

- **Kataster:** katastrska občina (številka in naziv), številka stavbe in številka parcele.
- **Opisi:** evakuacijske poti ter uporabljeni predpisi oziroma zakoni.
- **Dokumentacija objekta:** izkaz požarne varnosti, gradbeno dovoljenje in uporabno dovoljenje.

Spremembe potrdimo z gumbom **Shrani**, prekinemo pa jih z **Prekliči**.

### Pregled objekta in evidence

Na strani objekta so na vrhu prikazani osnovni podatki (stranka, poslovna enota, naslov, stopnja požarne ogroženosti, število etaž, bruto površina, namen uporabe in status) ter kazalniki:

| Kazalnik | Pomen |
|----------|-------|
| **Zapadlo** | Število evidenc oziroma pregledov z poteklo veljavnostjo. |
| **V 30 dneh** | Število evidenc, ki jim veljavnost poteče v naslednjih 30 dneh. |
| **Aktivna sredstva** | Število aktivnih gasilnikov, hidrantov in sistemov APZ. |
| **Odprti zapisniki** | Število odprtih VPP zapisnikov oziroma pregledov. |

Evidence so združene v tri razdelke:

- **Gasilna sredstva:** gasilniki, hidranti in SAPZ.
- **Ljudje in vaje:** VPP usposabljanja, odgovorne osebe in vaje evakuacije.
- **Evidence in dokumenti:** požari in eksplozije, strelovodi oziroma električne naprave, kurilne in dimne naprave, zapisniki pregledov in dokumenti objekta.

Vsaka vrstica prikazuje število zapisov, status zadnjega pregleda oziroma veljavnost ter opravila za ogled in dodajanje. Gumb **Nov pregled** odpre obrazec za nov VPP pregled, spustni meni **Dodaj** pa omogoča hiter vnos posamezne evidence. Spustni meni z ikono PDF ponuja izvoze v PDF za posamezne evidence.

### Polja pri vnosu objekta

| Polje | Opis |
|-------|------|
| **Stranka / PE** | Izberite stranko in poslovno enoto, ki ji objekt pripada. |
| **Lastnik objekta** | Lastnik iz šifranta strank. Pri novem objektu se privzeto izpolni z izbrano stranko; izbiro lahko spremenite ali počistite. |
| **Uporabnik / najemnik objekta** | Uporabnik oziroma najemnik iz šifranta strank. Neobvezno polje. |
| **Naziv objekta** | Opisno ime objekta (npr. »Skladišče – Kranj«). |
| **Stopnja požarne ogroženosti** | Vrednost od 1 do 6 ali **Ni znano**. Od 3. stopnje dalje je obvezen tudi požarni načrt. |
| **Število oseb** | Največje število oseb, ki so hkrati prisotne v objektu. |
| **Bruto površina, višina, število etaž** | Osnovne značilnosti objekta. |
| **Namen uporabe in opis namena** | Namembnost objekta in dodatne lastnosti uporabnikov. |
| **Kataster** | Katastrska občina (številka in naziv), številka stavbe in številka parcele. |
| **Opis** | Splošen opis objekta. |
| **Usposabljanja VPP ODG** | Izberite enega ali več tipov usposabljanja; iskanje poteka po nazivu. Naziv v poročilih se prevzame iz opisa tipa usposabljanja. |
| **Dokumentacija objekta** | Besedilna polja za izkaz požarne varnosti, gradbeno dovoljenje in uporabno dovoljenje. |

!!! info "Vaje evakuacije"
    Evidenca vaj evakuacije je na voljo pri vsakem objektu. Pogostost vaj določite glede na stopnjo požarne ogroženosti in zahteve požarnega reda.

---

## Dokumentacija požarnega varstva

Sistem za vsak objekt preveri, ali so evidentirane predpisane vrste dokumentov in ali ustrezajo pravilom. Status se izračuna samodejno iz vrste dokumenta in datuma izdelave; dokumenta ni treba posebej potrjevati.

### Vrste dokumentov in pravila

| Vrsta dokumenta | Kdaj je obvezna | Pravilo |
|---|---|---|
| **Ocena požarne ogroženosti** | Vedno | Izdelana mora biti na mejni datum ali po njem (privzeto **1. 1. 2021**). Starejša ocena je označena kot **neustrezna**. |
| **Požarni red** | Vedno | Datum izdelave mora biti enak ali novejši od datuma ocene požarne ogroženosti. |
| **Požarni načrt** | Ko je stopnja požarne ogroženosti **3 ali višja** | Manjkajoč načrt je označen kot **ni evidentiran**. Pri stopnji **Ni znano** se obveznost ne preverja. |
| **Evakuacijski načrt** | Se privzeto ne preverja | Dokument se evidentira, obveznost pa se ne ocenjuje. Preverjanje lahko vklopite v nastavitvah modula. |

Nastavitve preverjanja določite v **Nastavitve → Sistem → zavihek Moduli** pri modulu **Varstvo pred požarom (Vpp)** z gumbom **Konfiguracija**:

| Nastavitev | Pomen |
|------------|-------|
| **Najstarejši dovoljeni datum ocene požarne ogroženosti** | Datum v obliki `Y-m-d`; starejše ocene so označene kot neustrezne (privzeto 1. 1. 2021). |
| **Požarni načrt je obvezen od stopnje požarne ogroženosti** | Število od 1 do 6; prazno ali 0 pomeni, da požarni načrt ni obvezen. |
| **Strogi način** | Vklopljeno: manjkajoči dokumenti so označeni kot neustrezni (rdeče). Izklopljeno: prikažejo se kot »ni evidentirano« (oranžno opozorilo). |
| **Datum požarnega reda glede na oceno** | Vklopljeno: datum požarnega reda mora biti enak ali novejši od datuma ocene požarne ogroženosti. |
| **Preverjaj obveznost evakuacijskega načrta** | Vklopljeno: evakuacijski načrt se ocenjuje kot obvezen dokument. Izklopljeno: prikazan je kot »ni ocenjeno«. |

### Statusi

| Status | Pomen |
|---|---|
| **Ustrezno** | Dokument je evidentiran in izpolnjuje pravilo. |
| **Ni evidentirano** | Obveznost velja, dokumenta pa v sistemu ni. To ni napaka, ampak opozorilo za dopolnitev. |
| **Neustrezno** | Dokument je evidentiran, a ne izpolnjuje pravila (npr. ocena je starejša od mejnega datuma ali je požarni red starejši od ocene). |
| **—** | Obveznost za ta objekt ne velja. |

!!! info "Opozorila ne blokirajo dela"
    Manjkajoč ali neustrezen dokument ne preprečuje shranjevanja objekta ali evidenc. Sistem prikaže opozorilo, odločitev pa ostane na uporabniku.

### Dodajanje dokumenta

1. Odprite objekt.
2. V razdelku **Dokumentacija požarnega varstva** pri manjkajoči vrsti kliknite **Dodaj dokument** – vrsta dokumenta se predizbere.
3. Vnesite naziv, datum izdelave in po potrebi veljavnost v mesecih.
4. Priložite datoteko in shranite.

Dokumente lahko dodate tudi s splošnim gumbom **Dodaj dokument** v razdelku **Dokumenti objekta**, kjer je prikazan seznam vseh prilog objekta.

!!! tip "Vrste dokumentov"
    Vrste dokumentov so šifrant: **Ocena požarne ogroženosti**, **Požarni red**, **Požarni načrt**, **Evakuacijski načrt**, **Vaje evakuacije**, **Izračun gasilnih aparatov** in **Ostalo**. Če v sistemu ustvarite novo vrsto dokumenta, je samodejno preverjanje ne zajame.

### Kje vidite stanje

- **Objekt** – značka v kartici **Dokumentacija požarnega varstva** in status vsake vrste z datumom izdelave.
- **Seznam objektov** – stolpec **Dokumentacija**: zelena kljukica pomeni ustrezno, oranžen klicaj ni evidentirano, rdeč klicaj neustrezno. Filter **Dokumentacija** omogoča prikaz samo objektov z določenim statusom (npr. **Ni evidentirano**).
- **Nadzorna plošča** – kazalnik **VPP opozorila** prikaže število objektov, ki potrebujejo dopolnitev.
- **Kartica stranke** – v povzetku je prikazano razmerje med objekti z opozorili in vsemi objekti stranke.

---

## Mobilni pregled objektov

V mobilni aplikaciji odprite **Požarna varnost** oziroma naslov `/mobile/vpp`. Prikaže se seznam objektov požarne varnosti za izbrano stranko. Na vrhu lahko izberete drugo stranko ali **Vse stranke** in iščete po nazivu objekta, stranki ali lokaciji.

Vsaka kartica objekta prikazuje:

- naziv objekta, stranko in lokacijo,
- skupno število aktivne opreme,
- število opreme po statusih.

Klik na objekt odpre pregled stanja s skupnimi števili in tremi razdelki: **Gasilniki**, **Hidranti** in **SAPZ**. Vsak razdelek prikazuje število opreme, statusno vrstico in števila po statusih. S klikom na **Prikaži postavke** se odpre seznam posameznih naprav z datumom veljavnosti in zadnjim pregledom.

| Status | Pomen |
|---|---|
| **V redu** | Pregled je opravljen in veljavnost je daljša od 30 dni. |
| **V 30 dneh** | Veljavnost pregleda poteče v naslednjih 30 dneh. |
| **Zapadlo** | Datum veljavnosti je potekel. |
| **Brez pregleda** | Za opremo ni pregleda, ni datuma veljavnosti ali rezultat ni določen. |
| **Ni opravil** | Zadnji pregled ni bil uspešen. |

Gumb **Gasilni aparati** v pregledu objekta odpre seznam gasilnikov, filtriran na izbrani objekt. Za ogled objektov in statusov potrebujete dovoljenje **view_vpp**, za vnos pregledov gasilnikov pa **manage_vpp**.

!!! info "Hidranti in APZ"
    Mobilna aplikacija za hidrante in APZ prikazuje števila, statuse in seznam postavk. Vnos pregledov zanje poteka v spletnem vmesniku. Podroben potek mobilnega dela je opisan v [priročniku za mobilno aplikacijo](../manual-mobile-sl.md).

---

## Evidence v okviru objekta

Ko odprete posamezni objekt, imate na voljo naslednje zavihke z evidencami:

| Evidenca | Opis |
|----------|------|
| **Aktivna požarna zaščita (APZ)** | Sistemi aktivne požarne zaščite (javljalniki, sprinklerji itd.). Tipi APZ se upravljajo v **Požarna varnost → Tip APZ**. |
| **Ročni gasilniki** | Seznam prenosnih in prevoznih gasilnikov z datumi pregledov. Model in proizvajalca izberete iz šifranta **Gasilniki in modeli**; na voljo je tudi uvoz gasilnikov iz datoteke CSV ali Excel. Za uvoz sta potrebna izbrana stranka in lokacija ter dovoljenje **manage_vpp**. |
| **Usposabljanje zaposlenih** | Evidenca povezav na usposabljanja za začetno gašenje in evakuacijo. Tipe usposabljanj izberete na objektu, izvedba pa poteka v glavnem modulu Usposabljanja. |
| **Vaje evakuacije** | Evidenca letnih vaj z datumom, opisom in priponkami. |
| **Kurilne in dimne naprave** | Kotli, peči in dimne naprave z datumi čiščenja in pregledov. |
| **Strelovodi** | Inštalacije za zaščito pred strelo z datumi meritev in pregledov. |
| **Elektro naprave** | Električne inštalacije. Povezano z modulom **EKO/VZD – Meritve** za pregled meritev. |
| **Odgovorne osebe za PV** | Seznam oseb, ki so odgovorne za požarno varnost v objektu (ime, kontakt, vloga). |
| **Hidrantni list** | Evidence hidrantnega omrežja in hidrantnih pregledov. |
| **Požari in eksplozije** | Zapis vseh incidentov v objektu z datumom, opisom in škodo. |

!!! tip "Veljavnost in Periodika"
    Vsaki evidenci (npr. pregled gasilnikov, meritev strelovoda) določite veljavnost v mesecih. Ko veljavnost poteče, se vnos samodejno pojavi v modulu **Analitika → Periodika** in v **CRM → Periodika** koledarju.

---

## Šifranti gasilnikov in modeli

Šifrant je skupen vsem objektom in strankam.

**Dostop:** **Požarna varnost → Šifranti → Gasilniki in modeli**

V šifrantu lahko:

- iščete po proizvajalcu, modelu ali iskalnem ključu,
- filtrirate po proizvajalcu,
- dodajate in urejate modele,
- dodate novega proizvajalca kar v obrazcu modela,
- model aktivirate ali deaktivirate,
- uvozite katalog iz Excela,
- izvozite trenutni katalog v Excel.

### Polja modela

- proizvajalec,
- model oziroma tip,
- iskalni ključ,
- gasilo,
- polnitev in enota,
- požarni razred,
- izvedba,
- opomba,
- aktivnost.

### Uvoz kataloga

Pri uvozu se podvojeni proizvajalci primerjajo brez razlikovanja velikih in malih črk. Če se v datoteki ponovi isti proizvajalec in iskalni ključ, se obdrži prva vrstica, ostale pa se preskočijo in prikažejo v povzetku.

Uvoz podpira tudi originalno GASILEC preglednico s stolpci `Sifrant_Modelov` in požarnim razredom `razred_pozarov`.

### Požarni razred in EG

Požarni razred (`A`, `B`, `C`, `D`, `F`) se prevzame iz stolpca **Požarni razred** oziroma `razred_pozarov`. Če podatka ni, ostane prazen.

V originalni Excel preglednici **pretvorba v EG** se iz kombinacije učinkovitosti A/B izračuna skupno število gasilnih enot. To ni požarni razred; zato se `EG A`/`EG B` ne uporabljata kot nadomestilo za požarni razred.

---

## Dodajanje novega gasilnika

1. Odprite objekt in zavihek **Ročni gasilniki**.
2. Kliknite **Dodaj gasilnik**.
3. V polju **Model** vpišite del imena proizvajalca, modela ali iskalnega ključa.
4. Iz rezultatov izberite ustrezen model. Ko ga izberete, se seznam rezultatov zapre, prikaže pa se izbrani model.
5. Če modela ni v šifrantu, kliknite **Nov model**. Vnesite proizvajalca (ali ustvarite novega), model, iskalni ključ, gasilo ter po želji polnitev in požarni razred. Model se takoj doda in izbere.
6. Ob izbiri modela se samodejno izpolnijo gasilo, polnitev in požarni razred, če so v šifrantu znani. Vrednosti lahko po potrebi ročno spremenite.
7. Vnesite serijsko številko, leto, nadstropje in prostor ter shranite.

!!! tip "Brez modela"
    Če modela ne poznate, ga lahko pustite prazen. Sistem ne ustvari lažnega modela `NODEF`; manjkajoči podatki ostanejo prazni.

!!! info "Zamenjava modela"
    Pri izbranem modelu kliknite **Zamenjaj**, če želite izbrati drugega ali počistiti izbiro.

---

## Pregledi gasilnikov in hidrantov

Pregledi se vnašajo na posameznem gasilniku ali hidrantu, skupni zapisnik pa se pripravi v **Požarna varnost → Zapisniki**.

### Pregled gasilnika

1. Odprite objekt in zavihek **Ročni gasilniki**.
2. Odprite posamezni gasilnik in kliknite **Dodaj pregled**.
3. Izberite vrsto pregleda, datum, skupni rezultat, veljavnost in izvajalca.
4. Za podroben vnos vklopite **Podroben pregled**.
5. Pri vsaki kontrolni postavki izberite rezultat in po potrebi vnesite vrednost ter opombo.
6. Shranite pregled.

!!! tip "Prvi pregled novega gasilnika"
    Pri prvem pregledu novega gasilnika je privzeto izbrana vrsta **Prvi pregled**. Pred shranjevanjem preverite, ali ustreza dejansko opravljenemu pregledu.

!!! tip "Terenski vnos in tiskanje nalepke"
    Gasilnike lahko pregledate tudi v mobilni aplikaciji Optima Prevent. Po shranjevanju pregleda lahko nalepko natisnete neposredno na tiskalniku Zebra ali jo prenesete kot PDF. Postopek je opisan v [priročniku za mobilno aplikacijo](../manual-mobile-sl.md).

### Uvoz ročnih gasilnikov

Uvoz je namenjen hitremu začetnemu vnosu večjega števila gasilnikov.

1. Odprite **Požarna varnost → Ročni gasilniki**.
2. Izberite stranko in lokacijo.
3. Kliknite ikono za uvoz in prenesite predlogo.
4. Izpolnite predlogo ter jo naložite nazaj.
5. Preverite zaznane stolpce in zaženite uvoz.

Gumb za uvoz je viden uporabnikom z dovoljenjem **manage_vpp**. Uvoz ne ustvari novega objekta požarne varnosti brez izbrane lokacije; če lokacija ni izbrana, sistem prikaže opozorilo.

### Pregled hidranta

1. Odprite objekt in zavihek **Hidrantni list**.
2. Odprite hidrant in kliknite **Dodaj pregled**.
3. Izberite vrsto pregleda:
   - **Redni letni pregled** – redni pregled hidranta;
   - **Preizkus hidrantnega omrežja** – prikažejo se polja za **tlak** in **pretok**.
4. Vnesite datum, skupni rezultat, veljavnost in izvajalca.
5. Po potrebi vklopite **Podroben pregled** in izpolnite kontrolne postavke.
6. Shranite pregled.

!!! info "Tlak in pretok"
    Polji za tlak in pretok se prikažeta samo pri vrsti pregleda **Preizkus hidrantnega omrežja**. Pri rednem pregledu hidranta se ne shranjujeta.

### Rezultat kontrolne postavke

Kontrolne postavke imajo tri možne rezultate:

| Rezultat | Pomen |
|---|---|
| **Ustreza** | Postavka je brez ugotovljene pomanjkljivosti. |
| **Delno ustreza** | Postavka je delno ustrezna; priporočena je opomba z opisom odstopanja. Opomba ni obvezna. |
| **Ne ustreza** | Postavka ni ustrezna. |
| **—** | Postavka še ni ocenjena. |

Skupni rezultat pregleda (**Ustreza / Ne ustreza**) se vpiše ločeno. Status **Delno ustreza** je namenjen posamezni kontrolni postavki in se prikaže v podrobnem pregledu ter v zapisniku.

### Zapisnik VPP pregledov

1. Odprite **Požarna varnost → Zapisniki**.
2. Kliknite **Dodaj zapisnik**.
3. Izberite stranko, poslovno enoto in objekt.
4. Vnesite datum ter oznako/številko zapisnika.
5. Označite preglede gasilnikov in hidrantov, ki jih želite vključiti v zapisnik. Izbirate lahko samo proste preglede ali preglede, ki že pripadajo temu zapisniku.
6. Vnesite izvajalce in morebitne časovne intervale.
7. Shranite zapisnik.

V seznamu zapisnikov sta na voljo izvoz v **PDF** in **DOCX**. Predloga lahko vsebuje samo gasilnike, samo hidrante ali oboje; izbrani pregledi določajo vsebino.

Zapisnik lahko vsebuje:

- povzetek pregleda in število naprav,
- ločene tabele gasilnikov in hidrantov,
- potrdili za gasilnike in hidrante,
- podroben prikaz vsake naprave z vsemi kontrolnimi postavkami,
- ugotovitve, ukrepe in podpise.

!!! tip "Ločeni ali skupni zapisniki"
    Za ločen zapisnik uporabite predlogo, ki vsebuje samo blok gasilnikov ali samo blok hidrantov. Za skupni zapisnik uporabite predlogo z obema blokoma; vsak tip pregleda se izpiše v svojem razdelku.

---

## Tipi APZ

Preden dodate sisteme aktivne požarne zaščite k objektu, morate definirati tipe APZ.

### Dostop

**Požarna varnost → Tip APZ**

### Upravljanje tipov

- Dodajte nove tipe (npr. »Avtomatski javljalnik dima«, »Sprinkler sistem«, »Plinsko gašenje«).
- Vsak tip ima naziv in opcijski opis.
- Tipi se nato izbirajo pri vnosu APZ evidence znotraj objekta.

!!! info
    Tipi APZ so skupni za vse objekte in stranke v sistemu. Priporočamo poenoteno poimenovanje.

---

## Izvozi in tisk

### PDF izvoz

Na vsakem seznamu evidenc (gasilniki, APZ, strelovodi itd.) je na voljo gumb za **izvoz v PDF**. Izpis vsebuje vse ključne podatke zapisov ter glavo z imenom objekta in stranke.

### Nalepke gasilnikov

Nalepka se vedno nanaša na posamezen pregled. V spletnem vmesniku jo prenesete kot PDF, v mobilni aplikaciji pa jo lahko pošljete neposredno v tiskalnik Zebra.

- velikost nalepke je **55 × 75 mm** (kartica 55 × 75 mm); tisk je omejen na notranje polje z **3 mm odmika** od roba,
- nalepka vsebuje QR kodo, podatke o gasilniku, datum pregleda in datum veljavnosti,
- na nalepki sta tudi logotip podjetja in podpis serviserja, če je ta vpisan,
- QR koda vodi v mobilno evidence; za ogled sta potrebna prijava in dovoljenje **view_vpp**,
- stare nalepke z javno ROA povezavo niso več podprte; nadomestite jih z novimi,
- v mobilni aplikaciji izberite konkreten pregled in kliknite **Natisni nalepko**,
- če tiskalnik ni dosegljiv, uporabite **PDF nalepka** – PDF se odpre v pregledovalniku na telefonu, od koder ga natisnete ali shranite.

Podrobna navodila za pripravo tiskalnika so v [priročniku za mobilno aplikacijo](../manual-mobile-sl.md).

### Usposabljanja – potrdila

Potrdila in zapisniki usposabljanj za požarno varnost se generirajo v **glavnem modulu Usposabljanja**, ne neposredno iz tega modula. Evidenca v požarni varnosti je le referenca na opravljeno usposabljanje.

### Vaje evakuacije – dokumenti

V seznamu **vaj evakuacije** sta na voljo ikona **Dok. za stranko (PDF)** in ikona **DOCX** s spustnim seznamom predlog:

- **Dok. za stranko (PDF)** – generira PDF dokument za stranko iz izbrane predloge (digitalno podpisan, če je podpisovanje nastavljeno) ali omogoča nalaganje **PDF po meri**.
- **DOCX** – generira datoteko DOCX za podpis in arhiv iz izbrane predloge.
- Predloga, ki je bila **zadnjič uporabljena** za posamezno vajo, je v seznamu označena s kljukico ✓.
- Ko je PDF za stranko ustvarjen, se na njegovem mestu prikažeta ikoni za prenos in brisanje.

Podrobnejši opis je v poglavju [Urejanje predlog → Generiranje dokumentov iz seznamov](urejanje-podlog.md).

---

## Povezava z modulom Usposabljanja

Usposabljanje zaposlenih za gašenje začetnih požarov in evakuacijo je tesno integrirano z modulom [Usposabljanje](usposabljanje.md). Celoten potek tečajev, e-testov, zapisnikov in potrdil se vodi tam.

### Nastavitev

1. Odprite objekt požarne varnosti.
2. V razdelku **Usposabljanja VPP ODG** izberite enega ali več tipov usposabljanja. Naziv v poročilih in potrdilih se prevzame iz opisa tipa v **Usposabljanje → Tipi usposabljanj**.
3. Ko se usposabljanje opravi prek modula Usposabljanja, se podatki samodejno zrcalijo v evidenco objekta.

### Potrdila in zapisniki

- Potrdila o usposabljanju in zapisniki skupin se generirajo izključno v **modulu Usposabljanja**.
- Iz evidence požarne varnosti lahko dostopate do povezanega zapisa v usposabljanjih s klikom na ikono povezave.

!!! tip
    Za celovit nadzor usposobljenosti zaposlenih za PV redno preverjajte **Analitika → Periodika → Usposabljanja**, podrobna navodila za samo izvedbo usposabljanj pa so v poglavju [Usposabljanje](usposabljanje.md).

---

## AI povzetek pregleda

V obrazcu skupine pregledov je ob polju **Opis** gumb **Povzetek (AI)**. Prikaže se samo, ko je AI omogočen. AI pripravi 2–3 odstavke iz izbranih pregledov, števila rezultatov in morebitnih opomb. Če je opis že izpolnjen, je pred zamenjavo potrebna potrditev.

Povzetek je del opisa in se uporabi v poročilu. Pred shranjevanjem ga preglejte.

Podrobnosti: [AI funkcije](ai-funkcije.md).
