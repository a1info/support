# Navigacija in skupne akcije

## Meni in navigacija

Uporabniški vmesnik aplikacije Optima Prevent je razdeljen na več ključnih navigacijskih področij:

- **Glavni levi meni** – vsebuje funkcionalne sklope v obliki padajočih menijev (Analitika, CRM, HRM, ERP, Usposabljanje, Delovna oprema, Eko meritve, Požarna varnost, Tehnično varovanje, OVO, Ocene tveganj, Evidence, Stranke, Zaposleni, Seznami, Nastavitve). Meni je vedno dosegljiv na levi strani zaslona; s klikom na sklop odprete njegov podmeni.
- **Seznami** – vsebuje šifrante in pomožne sezname, med drugim **Polja po meri**, **Teksti po meri**, **Preizkusi po meri** in **Znamke e-pošte** za upravljanje glave kampanjskih sporočil.
- **Meni ERP** – podmeni je razporejen: **Ponudbe → Finance → Pogodbe → Storitve → Cenik po strankah**.
- **Zgornji uporabniški meni** – na levi je ikona za strnjevanje stranskega menija, v sredini izbirnik aktivne stranke, desno pa hitri dostopi: **AI pomočnik** (bližnjica Ctrl+K), **Obvestila** (zvonček), **Pomoč** in **meni profila**. Meni profila vsebuje **Obvestila**, **Profil** in **Odjava**.
- **Izbirnik aktivne stranke** – nahaja se v zgornjem delu zaslona in je **ključen za delovanje aplikacije**.

!!! info "Jezik menija"
    Meni in osnovne oznake vmesnika so na voljo v slovenščini in angleščini. Jezik izberete na prijavni strani z izbirnikom **SL / EN**; izbira se zapomni in uporabi ob naslednji prijavi.

### Aktivna stranka

Izbirnik aktivne stranke določa kontekst za vse vnose in prikaze podatkov v aplikaciji. Ko izberete aktivno stranko:

- so vnosni in urejevalni obrazci **samodejno nastavljeni** na izbrano stranko,
- vsi seznami in poročila prikazujejo podatke **samo za to stranko**,
- zagotovljeno je, da podatki ne mešajo med različnimi strankami.

Če aktivna stranka **ni izbrana**, sistem praviloma prikazuje zbirne sezname vseh strank (v preglednicah se prikaže tudi stolpec **Stranka**). Tak pogled je uporaben za globalne preglede in analitiko, ne pa za operativne vnose. Gumb **×** v izbirniku aktivno stranko počisti in vrne zbirni prikaz vseh strank.

!!! info "Fizične osebe in stanovanjske stavbe"
    V izbirniku aktivne stranke sta tudi skupni evidenci **Fizična oseba** in **Stanovanjske stavbe**. Izberite ju, ko delate s posameznikom oziroma stanovanjsko stavbo, ki nista stranki-podjetji. Podrobnosti: [Fizične osebe in stanovanjske stavbe](fizicne-osebe-in-stavbe.md).

!!! tip "Nastavite aktivno stranko pred delom"
    Pred pričetkom vnosa ali pregledovanja podatkov vedno preverite, ali je v izbirniku aktivna prava stranka. S tem se izognete napačnim vnosom ali pregledovanju napačnih podatkov.

**Administratorji** imajo na vnosnih obrazcih na voljo dodatno polje za izbiro uporabnika, kar jim omogoča **vnos podatkov v imenu drugega uporabnika**.

Parametri aktivnih filtrov so vedno prikazani nad posameznimi seznami, tako da je jasno razvidno, kateri nabor podatkov je trenutno prikazan.

---

## Iskanje in filtriranje

Večina preglednih seznamov v aplikaciji vsebuje **filter nad tabelo**, s katerim zoži prikaz na ustrezne zapise.

### Uporaba filtrov

1. Izpolnite enega ali več filternih polj nad seznamom (npr. ime, datum, status, kategorija).
2. Kliknite gumb **Najdi** ali **Poišči**, da osvežite prikaz glede na vpisane kriterije.
3. Za ponastavitev filtrov izbrišite vrednosti in znova kliknite gumb za iskanje.

### Hitro iskanje znotraj rezultatov

Poleg nastavljenih filtrov je na voljo tudi **polje za hitro iskanje** znotraj trenutno prikazanih rezultatov. Vnos besedila takoj filtrira prikazane vrstice brez dodatnega klika – iskanje deluje v realnem času med prikazanimi podatki.

---

## Tabele: filtriranje, razvrščanje in vidni stolpci

Preglednice v glavni aplikaciji delujejo po enotnem principu – enak nabor orodij najdete na seznamu zaposlenih, delovne opreme, pregledov in drugih modulih.

- **Filtri** – gumb **Filtri** odpre ploščo z filtri, prilagojenimi modulu (npr. poslovna enota, oddelek, obrat, ime in priimek, delovni status, delovno mesto). Sprememba filtra takoj zoži prikazane zapise; z izbiro prazne vrednosti ali ponastavitvijo filter odstranite. Poleg tega je nad tabelo na voljo hitro iskanje med prikazanimi rezultati.
- **Razvrščanje** – klik na naslov stolpca razvrsti vrstice po tem stolpcu; ponoven klik obrne smer razvrščanja (naraščajoče / padajoče).
- **Vidni stolpci** – gumb **Vidni stolpci** odpre seznam vseh stolpcev tabele, vključno s stolpci **polj po meri**. S kljukicami vklopite ali izklopite posamezne stolpce, možnost **Vsi stolpci** pa povrne privzeti prikaz vseh stolpcev. Sprememba je vidna takoj.
- **Skupne akcije** – po označitvi vrstic omogočajo hkratno obdelavo več zapisov (izvoz, brisanje, kaskadno brisanje ipd.).

---

## Skupne (bulk) akcije

Pregledni seznami podpirajo **skupne akcije**, s katerimi lahko hkrati obdelate več izbranih zapisov.

### Izbor vrstic

- Posamezno vrstico izberete z **označitvenim poljem (checkbox) v vrstici**.
- Za **izbor vseh vrstic** označite checkbox v **glavi tabele**.
- Po izboru vrstic iz spustnega menija **Skupne akcije** izberete želeno akcijo in jo potrdite.

### Razpoložljive skupne akcije po modulih

| Modul | Razpoložljive akcije |
|---|---|
| **Seznam delovne opreme** | Prikaži QR kode, skupni pregled, izvozi, briši zgodovino sprememb, brisanje, brisanje kaskadno |
| **Seznam zaposlenih** | Izvozi, briši zgodovino sprememb, dodeli delovno mesto, brisanje, brisanje kaskadno |
| **Seznam pregledov** | Brisanje |
| **Seznam usposabljanj** | Brisanje |

#### Opis posameznih akcij

- **Izvozi** – izbrane zapise izvozi v Excelovo datoteko.
- **Brisanje** – trajno odstrani izbrane zapise.
- **Kaskadno brisanje** – pri delovni opremi odstrani opremo skupaj z vsemi njenimi pregledi in evidencami; pri zaposlenih odstrani tudi povezane zapise.
- **Dodeli delovno mesto** – izbranim zaposlenim dodeli izbrano delovno mesto (TDM).
- **Prikaži QR kode** – za izbrano delovno opremo pripravi QR kode za tiskanje ali nadaljnjo uporabo.
- **Skupni pregled** – ustvari posamezne preglede za vso izbrano delovno opremo hkrati. Veljavnost se privzame iz vsakega kosa opreme in jo je mogoče urediti pri posameznem kosu ali za vse izbrane skupaj.
- **Brisanje zgodovine sprememb** – odstrani audit log za izbrane zapise (glejte razdelek spodaj).

!!! danger "Kaskadno brisanje je nepovraten postopek"
    Akcija **kaskadno brisanje** trajno in nepovraten odstrani izbrano delovno opremo **ter vse preglede, evidence in zapise**, ki so z njo povezani. Pred izvedbo preverite izbor vrstic. Podatkov po brisanju ni mogoče obnoviti.

---

## Sledenje spremembam (Audit log)

Sistem Optima Prevent samodejno beleži **zgodovino sprememb** za ključne module:

- **Zaposleni**
- **Delovna oprema**

Ob vsakem ustvarjanju ali posodabljanju zapisa sistem v ozadju zabeleži:

| Podatek | Opis |
|---|---|
| **Kdo** | Uporabnik, ki je izvedel spremembo |
| **Kdaj** | Datum in čas spremembe |
| **Kaj** | Katere vrednosti so bile spremenjene (stara in nova vrednost) |

Ta revizijska sled omogoča sledljivost in pregled nad vsemi pomembnimi posegi v podatke.

### Brisanje zgodovine sprememb

Zgodovino sprememb za posamezne zapise je mogoče izbrisati prek skupne akcije **»Izbriši zgodovino izbranih zapisov«** na seznamu zaposlenih ali delovne opreme.

Razlogi za brisanje zgodovine so lahko:

- **GDPR zahteve** – odstranitev osebnih podatkov iz revizijske sledi,
- **čiščenje podatkovne baze** – zmanjšanje obsega podatkov za stare ali zaključene zapise.

!!! warning "Brisanje revizijske sledi je trajno"
    Akcija **»Izbriši zgodovino izbranih zapisov«** nepovraten odstrani celotno preteklo zgodovino sprememb za izbrane zapise. Po izvedbi pregled preteklih sprememb za te zapise ni več mogoč.

---

## Obvestila in sporočila

V zgornjem meniju aplikacije sta dve ikoni za komunikacijo in obveščanje:

### Sistemska obvestila (zvonček 🔔)

Ikona **zvončka** prikazuje sistemska obvestila, na primer opozorila o rokih, veljavnostih in drugih dogodkih, ki zahtevajo pozornost uporabnika.

### Interna sporočila (ovojnica ✉️)

Ikona **ovojnice** omogoča pošiljanje in prejemanje **internih sporočil** med uporabniki aplikacije Optima Prevent.

### Rdeča oznaka z neprebrano vsebino

Na obeh ikonah se prikaže **rdeča oznaka (badge) s številom**, ki kaže količino **neprebranih obvestil ali sporočil**. Ko preberete vsebino, se oznaka samodejno odstrani.

Za pravila pošiljanja obvestil, e-poštne opomnike, e-test sporočila in diagnostiko pošte glejte poglavje [Sistem obveščanja](sistem-obvescanja.md).
