# VZD / EKO meritve

<div class="op-video">
  <div class="op-video__label">Video vodnik</div>
  <div class="op-video__body">
    <strong>Optima Prevent – meritve delovnega okolja</strong>
    <span>Meritve delovnega okolja in okoljevarstvene meritve · 4:51</span>
  </div>
  <a class="md-button md-button--primary" href="https://www.youtube.com/watch?v=a6VzSROJTEo" target="_blank" rel="noopener">Predvajaj video</a>
</div>

## Pregled modula

Modul **EKO meritve** omogoča evidentiranje in upravljanje meritev delovnega okolja ter okoljevarstvenih meritev. Rezultati meritev so podlaga za oceno tveganja.

**Dostop:** Glavni meni → **Eko meritve → Delovno okolje** (`/mod-meas/menv`)

V meniju **Eko meritve** so na voljo naslednje vrste meritev:

| Vrsta meritve | Naslov modula | Namen |
|---|---|---|
| **Delovno okolje** | `Eko meritve → Delovno okolje` (`/mod-meas/menv`) | Mikroklima, toplotno udobje (PMV/PPD), osvetljenost in osvetlitev delovnih mest |
| **Meritve hrupa** | `Eko meritve → Meritve hrupa` (`/mod-meas/mnoise`) | Meritve hrupa v delovnem okolju |
| **Meritve elektrike** | `Eko meritve → Meritve elektrike` (`/mod-meas/melectric`) | Meritve električnih inštalacij |
| **Meritve strelovoda** | `Eko meritve → Meritve strelovoda` (`/mod-meas/melprotect`) | Meritve strelovodnih naprav |
| **Meritve pretoka zraka** | `Eko meritve → Meritve pretoka zraka` (`/mod-meas/mair`) | Meritve prezračevanja in pretoka zraka |

Vse vrste meritev uporabljajo enak osnovni tok: seznam meritev, obrazec meritve, merilna mesta oziroma meritve ter generiranje dokumentov. Spodaj je podrobneje opisana meritev delovnega okolja (`menv`), ki je dober zgled za vse ostale tipe.

### Pregled seznama

- Seznam prikazuje vse meritve; **skrbniki** vidijo meritve vseh uporabnikov, uporabniki pa svoje oziroma po dodeljenih pravicah.
- V vrstici meritve so na voljo opravila **Uredi**, **Kopiraj** in **Izbriši**.
- V stolpcu **PDF** je gumb **Dok. za stranko** za izdelavo PDF dokumenta iz predloge ali nalaganje PDF po meri. Ko je PDF izdelan, se prikažeta ikoni za prenos in brisanje.
- V stolpcu **DOCX** je spustni seznam DOCX predlog za ta tip meritve (za `menv` je to predloga `env`); izbrana predloga izdela dokument iz meritve.

### Filtri

| Filter | Opis |
|---|---|
| **Stranka** | Filtriranje po podjetju |
| **Tip meritve** | Filtriranje po vrsti meritve / pregleda |
| **Uporabnik** | Filtriranje po vnositelju (vidno skrbnikom) |

---

## Urejanje meritve delovnega okolja

V seznamu meritve kliknemo ikono **Uredi** v vrstici meritve. Odpre se obrazec z dvema zavihkoma: **Meritev delovnega okolja** in **Merilna mesta**.

### Zavihek Meritev delovnega okolja

Na prvem zavihku so splošni podatki meritve in parametri okolja.

#### Splošni podatki

| Polje | Opis |
|---|---|
| **Stranka** | Podjetje, za katerega se meritev opravlja (pri urejanju obstoječe meritve je polje zaklenjeno) |
| **Poslovna enota** | Poslovna enota oziroma lokacija stranke |
| **Tip pregleda** | Vrsta pregleda oziroma meritve |
| **Datum meritve** | Datum izvedbe meritve |
| **Datum zapisa** | Datum izdanega poročila o meritvi |
| **Velja (mes)** | Veljavnost meritve v mesecih; sistem iz datuma meritve izračuna datum poteka |
| **Št. zapisa** | Evidenčna številka meritve (pri novi meritvi se določi samodejno) |
| **Izvajalci in intervali** | Osebe, ki so izvedle meritev, ter začetek in konec posameznega intervala |
| **Akreditacije / certifikati** | Izbrani certifikati oziroma akreditacije, povezani z meritvijo |
| **Merilniki** | Uporabljeni merilniki (inštrumenti) za izvedbo meritve |
| **Podatki o predhodnih meritvah** | Referenca na prejšnjo meritev oziroma poročilo |

#### Parametri okolja

| Polje | Opis |
|---|---|
| **Čas meritve** | Ura oziroma čas izvedbe meritve |
| **Vremenske razmere** | Opis vremenskih razmer ob meritvi |
| **Zunanja temperatura (°C)** | Zunanja temperatura zraka |
| **Relativna vlaga (%)** | Relativna vlažnost zraka |
| **Hitrost gibanja zraka (m/s)** | Hitrost gibanja zraka |
| **Osvetljenost neba (LX)** | Osvetljenost neba oziroma okolja |

Pod parametri okolja so lahko prikazana tudi **Polja po meri** (dodatna polja, vezana na tabelo meritve).

#### Teksti po meri

Polji **Strokovna ocena / opis** in **Rezultat meritve** imata gumb **Teksti po meri**. Klik odpre seznam pripravljenih besedil za tabelo `measure`, polje in tip meritve (`envi`).

1. V seznamu označimo enega ali več pripravljenih besedil.
2. Kliknemo **Dodaj** – izbrana besedila se dodajo v polje (ločena z novo vrstico).
3. Če je polje prazno in ima tekst oznako **zadana vrednost**, se privzeto besedilo prednastavi ob odprtju obrazca.

Tekste po meri urejamo v **Seznami → Teksti po meri**, kjer za posamezni tekst določimo vsebino, tabelo, polje, tip meritve in ali je privzet.

!!! tip \"Shranjevanje\"
    Z gumbom **Shrani in ostani** shranimo in ostanemo na obrazcu (npr. za takojšnje dodajanje merilnih mest). Z gumbom **Shrani in zaključi** shranimo in se vrnemo na seznam meritev.

---

## Merilna mesta

Zavihek **Merilna mesta** je na voljo pri že shranjeni meritvi. Razdeljen je na dva dela:

- **Shranjena merilna mesta** (levo): seznam merilnih mest z zaporedno številko, nazivom, skupino in izračunanimi vrednostmi. Vrstice lahko razvrstimo z vlečenjem, posamezno merilno mesto pa uredimo ali izbrišemo.
- **Skupine merilnih mest** (desno): seznam skupin, v katere razporejamo merilna mesta (npr. pisarne, proizvodnja, skladišče).

### Dodajanje skupine merilnih mest

1. V desnem delu zavihka kliknemo gumb **+** pri **Skupine merilnih mest**.
2. Vpišemo **Naziv** skupine (obvezno), **Zap. št.** (vrstni red prikaza) in po želji **Opis**.
3. Kliknemo **Shrani**. Skupina se takoj prikaže v seznamu in je na voljo pri izbiri skupine merilnega mesta.

Skupino lahko pozneje uredimo ali izbrišemo. Ob brisanju skupine se merilna mesta, ki so bila v njej, ohranijo, izgubijo le povezavo s skupino.

### Dodajanje merilnega mesta

1. V levem delu zavihka kliknemo gumb **+** pri **Shranjena merilna mesta**.
2. Odpre se stranski obrazec **Merilno mesto**.
3. Vpišemo **Naziv** merilnega mesta in po želji izberemo **Skupino merilnih mest**.
4. Izpolnimo podatke **MK** (mikroklima / toplotno udobje) in **SV** (svetloba / osvetljenost).
5. Kliknemo **Shrani**. Merilno mesto se doda na seznam.

#### MK – mikroklima in toplotno udobje

| Polje | Pomen |
|---|---|
| **Ta** | Temperatura zraka na višini 1,1 m od tal |
| **Tr** | Srednja sevalna temperatura na višini 10 cm od tal |
| **Va** | Hitrost gibanja zraka na višini 1,1 m od tal (m/s) |
| **RH** | Relativna vlažnost zraka (%) |
| **MET** | Proizvodnja energije z metabolizmom (npr. 1,2 za sedeče delo) |
| **CLO** | Toplotna upornost obleke (npr. 0,5 za lahka oblačila) |
| **Položaj** | Položaj telesa: **sedeče** ali **stoječe** |
| **PMV / PPD** | Izračunana kazalnika toplotnega udobja (glej spodaj) |
| **SO / Opomba** | Ocena oziroma opomba k merilnemu mestu |

#### SV – osvetljenost

| Polje | Pomen |
|---|---|
| **Edn** | Dnevna osvetljenost |
| **Ekomb** | Kombinirana osvetljenost |
| **Edod** | Dodatna osvetljenost |
| **Emin** | Minimalna izmerjena osvetljenost |
| **Tip svetilke** | LED, fluorescentna ali žarnica z žarno nitko |
| **SIST** | Referenca standarda SIST za osvetljenost |
| **Uo** | Razmerje Emin / (Ekomb − Edn), izračunano samodejno |
| **Uo Min** | Minimalna dovoljena vrednost Uo |

### Toplotno udobje: PMV in PPD

<div class="op-video">
  <div class="op-video__label">Video vodnik</div>
  <div class="op-video__body">
    <strong>Optima Prevent — Meritve delovnega okolja: PMV in PPD</strong>
    <span>Kratek pregled izračuna PMV in PPD · 0:49</span>
  </div>
  <a class="md-button md-button--primary" href="https://www.youtube.com/watch?v=sfM-LjMn68U" target="_blank" rel="noopener">Predvajaj video</a>
</div>

Pri meritvah delovnega okolja sistem iz vnesenih vrednosti samodejno izračuna kazalnika toplotnega udobja:

| Kazalnik | Pomen |
|---|---|
| **PMV** | *Predicted Mean Vote* – povprečna ocena občutka toplote na lestvici od −3 (hladno) do +3 (vroče); vrednost okoli 0 pomeni nevtralno ugodje. |
| **PPD** | *Predicted Percentage of Dissatisfied* – odstotek oseb, ki bi bile s takšnimi pogoji nezadovoljne. |

Vhodni podatki za izračun so temperatura zraka (**Ta**), srednja sevalna temperatura (**Tr**), hitrost gibanja zraka (**Va**), relativna vlažnost (**RH**), metabolizem (**MET**) in toplotna upornost obleke (**CLO**). Izračun se sproži ob vnosu oziroma kliku na polje PMV/PPD. Pri vrednostih npr. Ta = 25 °C, Tr = 25 °C, Va = 0,1 m/s, RH = 50 %, MET = 1,2 in CLO = 0,5 dobimo PMV blizu 0 in nizek PPD.

- Ikona **ključavnice** ob PMV/PPD omogoča ročni vnos oziroma popravek izračunanih vrednosti (npr. kadar so na voljo meritve iz drugega vira).
- Sistem ob izračunu predlaga tudi oceno **SO** glede na PMV in PPD; po potrebi jo lahko ročno spremenimo.
- Izračunane vrednosti PMV, PPD in Uo se prikažejo v seznamu merilnih mest in v poročilu o meritvi.

---

## Generiranje dokumentov

Dokumente za meritev izdelamo neposredno iz seznama meritev:

- **DOCX predloga:** v stolpcu **DOCX** kliknemo ikono in izberemo predlogo za tip meritve. Za meritev delovnega okolja je v demo okolju na voljo predloga **env**. Sistem iz podatkov meritve, merilnih mest in skupin izdela DOCX dokument.
- **PDF za stranko:** v stolpcu **PDF** kliknemo **Dok. za stranko** in izberemo PDF predlogo; dokument se izdela, digitalno podpiše (če je nastavljeno digitalno podpisovanje) in shrani k meritvi. Na voljo je tudi nalaganje PDF po meri.
- Predloga, ki je bila zadnjič uporabljena za posamezno meritev, je v spustnem seznamu označena s kljukico ✓.

!!! tip \"Kopiranje meritev\"
    Funkcija **Kopiraj** ustvari novo meritev s prekopiranimi splošnimi podatki, merilnimi mesti in skupinami – prihrani čas pri rednih ponovnih meritvah na istih lokacijah. Po kopiranju prilagodite le datum in izmerjene vrednosti.
