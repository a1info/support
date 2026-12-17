# Mobilna aplikacija Optima Prevent (PWA)

!!! info "Kaj je PWA?"
    Mobilna aplikacija Optima Prevent je **Progressive Web App (PWA)**. Nameščena je neposredno iz brskalnika na telefon ali tablico. Ko jo brskalnik namesti kot PWA, se odpre kot samostojna aplikacija brez naslovne vrstice brskalnika.

    Aplikacija uporablja isto bazo in isto poslovno logiko kot spletni sistem Optima Prevent. Za uporabo ne potrebujete trgovine Google Play, App Store ali datoteke APK.

---

## 1. Kaj omogoča mobilna aplikacija

Mobilni vmesnik je namenjen predvsem terenskemu delu:

- pregled objektov požarne varnosti, gasilnikov, hidrantov in APZ,
- pregled delovne opreme s QR kodo,
- vnos pregleda opreme s kontrolnimi postavkami in GPS lokacijo,
- pregled gasilnega aparata in vnos pregleda z nalepko,
- pregled poteklih in skoraj poteklih veljavnosti (gasilniki, oprema, hidranti),
- iskanje predmeta po fotografiji tipske ploščice z AI (gasilniki in oprema),
- tiskanje nalepk na terenu prek Android naprave in tiskalnika Zebra,
- pregled kartice zaposlenega in usposabljanj,
- reševanje e-testov,
- beleženje prihodov in odhodov zaposlenih prek QR kode ali NFC značke.

Aplikacija se **samodejno posodablja** skupaj s posodobitvami spletnega sistema. Ko je nameščena, je na voljo kot ikona na začetnem zaslonu ali v predalu aplikacij.

!!! warning "Ločen mobilni API ni potreben"
    Mobilna aplikacija ne uporablja več nekdanjih endpointov `/api/mobile/v1`. Ti so bili umaknjeni. Za delo uporabite mobilni vmesnik na naslovu `/mobile`, za integracije med namestitvami pa glejte poglavje [Sinhronizacija](manual-sl/sinhronizacija.md).

---

## 2. Namestitev

### 2.1. Priprava

Pred namestitvijo preverite:

- da imate **točen naslov svoje namestitve**; priporočena oblika je `https://vase-podjetje.aena.si/mobile`,
- da je naslov dosegljiv prek **HTTPS** in da brskalnik ne prikaže opozorila o certifikatu,
- da imate na telefonu nameščen **Chrome** (Android) oziroma **Safari** (iPhone/iPad),
- da imate internetno povezavo.

!!! note "Naslov prejmete od skrbnika"
    Vsaka organizacija uporablja svoj naslov. Uporabite povezavo, ki vam jo je posredoval skrbnik sistema, in je ne zamenjujte z naslovom druge organizacije.

### 2.2. Namestitev na Android

1. Odprite povezavo v brskalniku **Chrome**.
2. Počakajte, da se naloži mobilna stran.
3. Dotaknite se menija s **tremi pikami** v zgornjem desnem kotu.
4. Izberite **Namesti aplikacijo**.
   - Če te možnosti ni, izberite **Dodaj na začetni zaslon**.
5. Potrdite namestitev.
6. Odprite novo ikono **Optima Prevent** na začetnem zaslonu ali v predalu aplikacij.

Če je v aplikaciji prikazan gumb **Namesti aplikacijo**, lahko namestitev začnete tudi z njim.

### 2.3. Namestitev na iPhone ali iPad

1. Odprite povezavo v brskalniku **Safari**.
2. Dotaknite se gumba **Deli**.
3. Izberite **Dodaj na začetni zaslon**.
4. Potrdite z **Dodaj**.
5. Odprite novo ikono **Optima Prevent** na začetnem zaslonu.

!!! tip "Pomoč pri namestitvi"
    V mobilni aplikaciji je na voljo stran **Namestitev aplikacije** na naslovu `/mobile/install`. Na njej so prikazani koraki za Android in iOS ter gumb za namestitev, kadar ga brskalnik ponudi.

### 2.4. Kaj pričakovati po namestitvi

- Ko je nameščena kot PWA, se aplikacija odpre brez naslovne vrstice brskalnika. Pri izbiri **Dodaj na začetni zaslon** je lahko prikaz bližnjice drugačen.
- Prijava ostane v okviru nameščene aplikacije.
- Aplikacija uporablja obstoječe podatke in pravice uporabnika.
- Na notranjih straneh je v zgornji vrstici gumb **Nazaj**, ki vrne na prejšnjo stran oziroma na nadzorno ploščo.
- Novosti se naložijo ob naslednjem odprtju ali osvežitvi, ko je naprava povezana z internetom.

!!! warning "Namestitev ni na voljo v vsakem oknu"
    Namestitev običajno ni na voljo v predogledu znotraj druge aplikacije (npr. Facebook, LinkedIn, Outlook) ali v zasebnem načinu brskalnika. Povezavo odprite neposredno v Chromu oziroma Safariju.

---

## 3. Prvi zagon in izbira vloge

Po odprtju aplikacije izberite eno od treh področij:

| Področje | Barva | Namen |
|---|---|---|
| **Inšpektor / administrator** | modra | prijava, pregled požarne varnosti in delovne opreme ter vnos pregledov na terenu |
| **Zaposleni e-test** | zelena | prijava z e-test podatki in reševanje kviza |
| **HRM prisotnost** | jantarna | beleženje prihodov in odhodov zaposlenih |

Na kartici **Inšpektor / administrator** so našteta vsa področja, ki jih pokriva:

- **Požarna varnost:** objekti, hidranti in APZ,
- **Gasilniki:** pregledi in tiskanje nalepk,
- **Delovna oprema** in njeni pregledi,
- **Rok veljavnosti** in opozorila.

Izbira področja ne spremeni vaših pravic. Dostop do posameznih funkcij je odvisen od uporabniškega računa in dodeljenih dovoljenj. Kartica **HRM prisotnost** je prikazana na vstopni strani skupaj z ostalima. Če še niste prijavljeni, vas klik nanjo popelje na prijavo in nato na evidentiranje prisotnosti; dostop je odvisen od dovoljenja za HRM.

---

## 4. Inšpektor / administrator

### 4.1. Prijava

1. Izberite **Inšpektor / administrator**.
2. Vnesite **e-poštni naslov** in **geslo** svojega uporabniškega računa Optima Prevent.
3. Potrdite prijavo.

Po prijavi se odpre mobilna nadzorna plošča. Na vrhu sta ime uporabnika in, če je izbrana, aktivna stranka; v zgornjem desnem kotu je gumb za **odjavo**. Na plošči so prikazana področja, do katerih ima vaš račun dostop in dovoljenje:

- **Odpri skener** – skeniranje opreme, gasilnih aparatov in zaposlenih; če je AI omogočen, je ob naslovu oznaka **AI**,
- **Veljavnost pregledov** – potekli in skoraj potekli pregledi s številom zapadlih in tistih, ki potečejo v 30 dneh,
- **Požarna varnost** – objekti požarne varnosti; pod njo je povezava na seznam **Gasilni aparati**,
- **Delovna oprema** – seznam opreme, iskanje in zavihek **Zadnji pregledi**,
- **HRM prisotnost** – beleženje prihodov in odhodov s QR kodo ali NFC značko, če imate dovoljenje.

Nadzorna plošča je namenjena izbiri področja. Seznami zapisov, statusi in podrobnosti so prikazani na posameznem področju. Števila na karticah nadzorne plošče upoštevajo aktivno stranko; na posameznem seznamu lahko izberete drugo stranko. Na dnu nadzorne plošče je povezava **Pomoč pri namestitvi aplikacije**.

!!! tip "Izbira stranke na seznamih"
    Seznami **Požarna varnost → VPP objekti**, **Delovna oprema** in **Gasilni aparati** imajo na vrhu izbirnik stranke. Privzeto je izbrana aktivna stranka iz prijave. Z izbiro **Vse stranke** prikažete zapise vseh strank; sprememba filtrira samo ta seznam in ne spremeni aktivne stranke v spletnem sistemu. Izbira stranke se za ta seznam zapomni v seji, zato ob vrnitvi z kartice zapisa ni treba znova izbirati. Gumb **Nova oprema** na seznamu **Delovna oprema** in gumb **Nov gasilnik** na seznamu **Gasilni aparati** samodejno upoštevata izbrano stranko. Prikažeta se samo uporabnikom z ustreznim dovoljenjem za urejanje.

Seznami so dosegljivi na `/mobile/vpp`, `/mobile/device` in `/mobile/extin`.

!!! note "Oznaka seznama"
    Vsak seznam ima na vrhu oznako s sličico, ki pove, kaj prikazuje: **Seznam objektov** (modra), **Seznam gasilnikov** (rdeča) in **Seznam pregledov** (turkizna). Ista barva je tudi kot leva črta na vsaki kartici, zato je že med drsenjem jasno, ali gledate objekte, gasilnike oziroma opremo ali preglede.

### 4.2. Skeniranje QR kode

1. Odprite **Odpri skener**.
2. Ob prvem skeniranju dovolite dostop do kamere.
3. Usmerite kamero v QR kodo na opremi, gasilnem aparatu ali kartici zaposlenega.
4. Počakajte na potrditev zaznave.

Aplikacija prepozna:

- **delovno opremo** – odpre kartico opreme, zadnji pregled in šablone pregleda,
- **gasilni aparat** – odpre kartico aparata, zadnji pregled in zgodovino pregledov,
- **zaposlenega** – odpre kartico zaposlenega z osnovnimi podatki in usposabljanji.

Skener prebere vsako kodo enkrat. Ko je koda zaznana, jo odmaknite iz vidnega polja, preden skenirate naslednjo.

Če kamera ni na voljo, jo zavrne ali koda ni zaznana:

1. Kliknite **Skeniraj s fotografijo** in fotografirajte QR kodo. Aplikacija kodo prebere s fotografije, zato ta način deluje tudi takrat, ko neposreden dostop do kamere ni dovoljen.
2. Če tudi to ne uspe, uporabite polje **Ročni vnos kode**. Vanj prilepite celotno vsebino QR kode ali povezavo, ki jo vsebuje QR koda.

!!! note "Sporočila o kameri"
    - *Dostop do kamere je zavrnjen* – v Chromu odprite ključavnico ob naslovu → **Dovoljenja** → **Kamera** → **Dovoli** in znova naložite aplikacijo.
    - *Kamera je v uporabi v drugi aplikaciji* – zaprite aplikacijo, ki uporablja kamero, in poskusite znova.
    - *Kamera prek HTTP ni dovoljena* – odprite aplikacijo prek povezave **HTTPS**.
    - *Kamera ni najdena* – uporabite **Skeniraj s fotografijo** ali ročni vnos.

!!! info "Gasilni aparati v mobilnem vmesniku"
    QR koda gasilnega aparata odpre kartico aparata, zadnji pregled in zgodovino pregledov. Za ogled kartice in zgodovine potrebujete dovoljenje **view_vpp**; za vnos novega pregleda potrebujete **manage_vpp**.

!!! tip "Predmet brez QR kode?"
    Če predmet nima QR kode ali je ne morete prebrati, lahko na isti strani fotografirate **tipsko ploščico** in AI preveri, ali je predmet že v evidenci (glejte poglavje [AI skeniranje nalepk](#8-ai-skeniranje-nalepk-in-tipskih-ploscic)).

### 4.3. Pregled opreme in nov pregled

Na kartici opreme so prikazani podatki o opremi, lokacija, serijska številka, veljavnost in zadnji pregled.

Na seznamu **Delovna oprema** je zavihek **Zadnji pregledi**. Prikazuje zadnje preglede opreme za izbrano stranko, z datumom, izvajalcem in rezultatom. Klik na pregled odpre kartico opreme.

Za nov pregled:

1. Kliknite **Dodaj pregled**.
2. Preverite datum pregleda in izberite veljavnost s seznama (**12**, **24** ali **36 mesecev**).
3. Izberite rezultat **Ustrezno** ali **Neustrezno**.
4. Po potrebi dopolnite lokacijo, uporabnika, naslov in opombe.
5. Izpolnite dinamične kontrolne postavke, če so za opremo nastavljene.
6. Za sledljivost priporočamo, da kliknete **Zajem trenutne GPS lokacije** in dovolite dostop do lokacije.
7. Kliknite **Shrani**.

Po uspešnem shranjevanju se prikaže potrditev, pregled se zabeleži v centralno bazo. Če shranjevanje ne uspe, preverite internetno povezavo in poskusite znova. Za ogled kartice in vnos pregleda opreme potrebujete dovoljenje **view_mdeviceobj** ali **manage_mdeviceobj**; za urejanje in dodajanje nove opreme je potrebno **manage_mdeviceobj**.

!!! tip "Kontrolne postavke"
    Razdelek **Podroben pregled** je privzeto sklopljen; odprete ga s puščico ob naslovu. Kontrolne postavke se preberejo iz šablone, nastavljene v spletnem sistemu. Vsako točko označite posebej. Če šablona ni prikazana, osvežite stran in preverite, ali je oprema pravilno povezana s šablono.

### 4.4. Požarna varnost – objekti in oprema

Požarna varnost in z njo povezani pregledi so v mobilni aplikaciji označeni z **rdečo barvo**. Modra barva ostaja za splošno delovno opremo in ostale mobilne tokove.

Na nadzorni plošči odprite **Požarna varnost**. Odpre se seznam objektov požarne varnosti za izbrano stranko. Na vrhu izberite stranko ali **Vse stranke** in po potrebi uporabite iskanje po nazivu objekta, stranki ali lokaciji.

Vsaka kartica objekta prikazuje naziv objekta, stranko in lokacijo, skupno število aktivne opreme ter opozorila. Če je vse veljavno, je prikazana oznaka **Vse veljavno**; sicer so prikazani statusi z številom opreme.

#### Statusi opreme

| Status | Pomen |
|---|---|
| **V redu** | Pregled je opravljen in veljavnost je daljša od 30 dni. |
| **V 30 dneh** | Veljavnost pregleda poteče v naslednjih 30 dneh. |
| **Zapadlo** | Datum veljavnosti je že potekel. |
| **Brez pregleda** | Za opremo ni pregleda, ni datuma veljavnosti ali rezultat ni določen. |
| **Ni opravil** | Zadnji pregled ni bil uspešen. |

#### Podrobnosti objekta

Klik na objekt odpre pregled stanja. Na vrhu so prikazani skupno število opreme ter števila po statusih. Sledijo trije razdelki:

- **Gasilniki**,
- **Hidranti**,
- **SAPZ**.

Vsak razdelek prikazuje število opreme, statusno vrstico in števila po posameznih statusih. Klik na **Prikaži postavke** odpre seznam posameznih naprav z datumom veljavnosti in zadnjim pregledom. Pri gasilnikih je na voljo tudi povezava na kartico aparata.

Gumb **Gasilni aparati** v glavi objekta odpre seznam gasilnikov, filtriran na ta objekt. Na seznamu gasilnikov lahko z gumbom **Vsi objekti** odprete celoten seznam objektov.

!!! info "Hidranti in APZ v mobilni aplikaciji"
    Za hidrante in APZ mobilna aplikacija prikazuje samo števila, statuse in seznam postavk. Vnos pregledov zanje za zdaj poteka v spletnem vmesniku. Za ogled objektov potrebujete dovoljenje **view_vpp**, za vnos pregledov gasilnikov pa **manage_vpp**.

Nov gasilnik dodate na seznamu **Gasilni aparati** z gumbom **Nov gasilnik**; izbrana stranka se prenese v obrazec. Gumb je viden uporabnikom z dovoljenjem **manage_vpp**.

V obrazcu novega gasilnika je polje **Model** iskalnik po šifrantu. Vpišite del proizvajalca, modela ali iskalnega ključa in izberite zadetek; seznam se po izbiri zapre. Če modela ni v šifrantu, kliknite **Nov model** in vnesite osnovne podatke (proizvajalec, model, iskalni ključ, gasilo, polnitev, požarni razred). Nov model se takoj doda in izbere. Če modela ne poznate, ga pustite prazen; podatki ostanejo prazni in sistem ne ustvari lažnega modela.

Pri prvem pregledu novega gasilnika je v obrazcu privzeto izbrana vrsta **Prvi pregled**. Pred shranjevanjem preverite, ali ustreza dejansko opravljenemu pregledu, in jo po potrebi spremenite.

1. Odprite **Odpri skener** in skenirajte QR kodo gasilnega aparata. Kodo lahko vnesete tudi ročno v polje **Ročni vnos kode**.
2. Preverite podatke o aparatu, lokacijo, zadnji pregled in zgodovino pregledov.
3. Kliknite **Dodaj pregled**.
4. Izberite vrsto pregleda. Vrstni red določa polje **Zap.št.** v šifrantu **Tipi pregledov** (Seznami → Tipi pregledov); privzeto so najprej **periodični** (pregled), **prvi** (prodaja) in **kontrolni**, nato **tlačni preizkus** (dovoljen le za aparate CO₂) in **polnitev gasilnika**.
5. Vnesite datum, izberite rezultat **Ustreza / Ne ustreza** in veljavnost s seznama (**12**, **24** ali **36 mesecev**); privzeto je izbranih **12 mesecev**, nato izberite izvajalca.
6. Po potrebi odprite **Podroben pregled**. Kontrolne postavke so privzeto označene kot **Ustreza**; spremenite samo tiste, ki ne ustrezajo.
7. Kliknite **Shrani**.

Po shranjevanju se odprejo podrobnosti aparata. Za zadnji ali izbrani pregled lahko uporabite:

- **Natisni nalepko** – pošlje nalepko v nastavljeni tiskalnik,
- **PDF nalepka** – odpre PDF različico za ročno tiskanje,
- **Uredi** – odpre obstoječi pregled za popravke (samo uporabniki z dovoljenjem **manage_vpp**).

Če je pregled neustrezen, sistem ne izračuna datuma veljavnosti. Neustrezen pregled obravnavajte skladno s svojim postopkom za izločitev ali popravilo aparata.

!!! note "Urejanje obstoječega pregleda"
    Gumb **Uredi** odpre izbrani pregled z vsemi vrednostmi in kontrolnimi postavkami. Po spremembi se datum veljavnosti znova izračuna, nalepka pa pri ponovnem tiskanju prikaže nove podatke. Urejanje je na voljo samo uporabnikom z dovoljenjem **manage_vpp**.

!!! tip "Nalepka je vezana na pregled"
    Nalepko natisnite iz konkretnega pregleda, ne zgolj iz zadnjega zapisa. Tako se na nalepki prikažejo datum, veljavnost in vrsta pregleda, ki pripadajo izbranem pregledu.

### 4.5. Tiskanje nalepk na terenu

Terensko tiskanje je predvideno za **Android + Chrome** in tiskalnike **Zebra** prek aplikacije **Zebra Browser Print**. Aplikacija je ločena od mobilne PWA in mora biti nameščena na istem telefonu ali tablici. Podprt je Android 7 ali novejši s Chrome.

!!! note "Nalepke za ZD621 12D"
    Za tiskalnik **Zebra ZD621 12D** uporabite kartice **55 × 75 mm** in ločljivost **300 dpi**. Vsebina je natisnjena z **3 mm varnostnega odmika** od roba, zato majhna odstopanja dimenzij ne odrežejo podatkov.

#### Priprava tiskalnika

1. Namestite aplikacijo [Zebra Browser Print](https://www.zebra.com/us/en/support-downloads/software/printer-software/browser-print.html) na Android napravo.
2. Odprite aplikacijo, sprejmite pogoje in pustite, da deluje v ozadju.
3. Vklopite **Bluetooth Discovery** ali **Network Discovery**, glede na način povezave tiskalnika.
4. V aplikaciji Browser Print odprite **Discover Printers**, izberite tiskalnik in ga nastavite kot privzetega.
5. Ko mobilna aplikacija prvič zahteva dostop do tiskalnika, izberite **Allow**. Spletno mesto se doda med **Accepted Hosts**.

#### Nastavitev v mobilni aplikaciji

1. Prijavite se v Optima Prevent Mobile, odprite **Požarna varnost** in v glavi seznama objektov kliknite ikono **Tiskalnik**.
2. Izberite gonilnik **Zebra Browser Print**.
3. Kliknite **Poišči tiskalnike** in izberite svoj tiskalnik.
4. Izberite ločljivost tiskalnika: za **ZD621 12D 300 dpi**, za 203-dpi model pa **203 dpi**.
5. Kliknite **Shrani tiskalnik**.
6. Kliknite **Testno tiskanje** in preverite testno nalepko.

Če nalepka ni pravilna, so v nastavitvah tiskalnika še trije gumbi za preverjanje:

- **Kalibriraj** – tiskalnik kalibrira na kartico 55 × 75 mm.
- **Test GFA** – natisne črn kvadratek. Če se ne natisne, tiskalnik ne prejema slik (logotip, QR koda, podpis).
- **Test logotipa** – natisne logotip in kontrolni kvadratek. Tako ločite težavo s sliko od težave s postavitvijo na nalepki.

Nato odprite gasilni aparat, izberite pregled in kliknite **Natisni nalepko**. Če tiskalnik ni dosegljiv, uporabite **PDF nalepka** – PDF se odpre v pregledovalniku na telefonu, od koder ga natisnete ali shranite.

!!! warning "Tiskanje ni mišljeno za iPhone/iPad"
    Browser Print in neposredno tiskanje v mobilni PWA sta podprta na Androidu s Chromom. Na iPhonu/iPadu uporabite PDF nalepko ali spletni vmesnik.

!!! note "Nastavitve so lokalne"
    Izbrani tiskalnik, gonilnik in ločljivost se shranijo v brskalnik na tej napravi. Če uporabljate več telefonov, tiskalnik nastavite na vsakem posebej.

### 4.6. Kartica zaposlenega

Skeniranje QR kode zaposlenega prikaže:

- ime, podjetje in lokacijo,
- delovno mesto in status,
- usposabljanja.

Kartica je namenjena pregledu. Za urejanje podatkov uporabite spletni vmesnik.

### 4.7. Veljavnost pregledov

Kartica **Veljavnost pregledov** na nadzorni plošči odpre pregled poteklih in skoraj poteklih pregledov. Stran je namenjena hitremu pregledu opreme, ki jo je treba naročiti.

1. Na vrhu izberite stranko; privzeto je izbrana aktivna stranka iz prijave.
2. Z gumbi nad zavihki izberite obseg: **Vse** (zapadlo in v 30 dneh), **Poteklo** ali **V 30 dneh**. V gumbih so prikazana števila.
3. Izberite zavihek **Naprave**, **Gasilniki** ali **Hidranti** (prikazani so samo zavihki, za katere imate dovoljenje).
4. Na seznamu kliknite puščico ob zapisu, da odprete kartico opreme oziroma gasilnika; pri hidrantih odprete objekt.

Vsak zapis prikazuje naziv oziroma serijsko številko, stranko in lokacijo, datum veljavnosti, zadnji pregled ter oznako **Poteklo**, **Poteče danes** ali **Poteče čez … dni**. Pregled po potrebi omejite na eno stranko ali pa prikažete vse stranke. Za ogled so potrebna dovoljenja **view_mdeviceobj**, **view_vpp** oziroma ustrezna dovoljenja za urejanje.

!!! tip "Potek veljavnosti"
    Za zapis brez datuma veljavnosti ali brez pregleda se v tem pregledu ne prikaže; takšno opremo poiščite na seznamu opreme oziroma gasilnikov (status **Brez pregleda**).

---

## 5. Zaposleni e-test

### 5.1. Prijava

1. Izberite **Zaposleni e-test**.
2. Vnesite **uporabniško ime** in **geslo**, ki sta bila ustvarjena za e-test.
3. Potrdite prijavo.

Če so na e-test kartici natisnjene prijavne QR kode, lahko podatke preberete tudi s skeniranjem. QR koda mora vsebovati obliko `url|uporabniško_ime|geslo`.

!!! warning "QR koda vsebuje geslo"
    Prijavne QR kode ne delite in ne puščajte na javno dostopnem mestu. Če je koda izgubljena, naj skrbnik ustvari novo ali spremeni geslo.

### 5.2. Potek e-testa

1. Pred začetkom kviza si oglejte gradivo in potrdite seznanitev z njim.
2. Kliknite **Nadaljuj na kviz**.
3. Odgovorite na vprašanja z izbiro enega od ponujenih odgovorov.
4. Če je nastavljena časovna omejitev, spremljajte odštevalnik.
5. Na zadnjem vprašanju kliknite **Oddaj kviz**.

Po oddaji se prikaže rezultat. Če test ni uspešen ali če so na voljo dodatni poskusi, uporabite **Nazaj na prijavo** in začnite nov poskus. Ko so poskusi porabljeni, sistem prikaže ustrezno obvestilo.

!!! note "Podatki e-testa"
    Rezultat in morebitno potrdilo se shranita v centralno bazo Optima Prevent. Za prikaz ali prenos dokumentov uporabite spletni sistem ali portal, ki ga določi vaš skrbnik.

---

## 6. HRM prisotnost

HRM prisotnost je namenjena beleženju prihodov in odhodov zaposlenih.

### 6.1. Pogoji

- Prijavljeni morate biti kot inšpektor/administrator z dovoljenjem za HRM.
- Za skeniranje QR kode potrebujete dostop do kamere.
- Za NFC beleženje potrebujete Android napravo z vključenim NFC, brskalnik Chrome in HTTPS povezavo.
- Za shranjevanje dogodka potrebujete internetno povezavo.

### 6.2. Beleženje s QR kodo

1. Odprite **HRM prisotnost**.
2. Usmerite kamero v QR kodo zaposlenega.
3. Počakajte na zaznavo.

Sistem samodejno ugotovi, ali gre za **prihod** ali **odhod**, in prikaže ime zaposlenega ter čas.

### 6.3. Beleženje z NFC značko

1. Na Android napravi se dotaknite **Preberi NFC značko**.
2. Zaposleni prisloni NFC kartico ali obesek na hrbtno stran naprave.
3. Počakajte na potrditev.

!!! warning "NFC ni na voljo na vseh napravah"
    Web NFC trenutno ni podprt v Safariju na iPhonu/iPadu. Na teh napravah uporabite QR kodo ali ročni vnos.

### 6.4. Ročni vnos

Če QR ali NFC ni na voljo, vnesite oziroma prilepite kodo zaposlenega v polje **Ročni vnos kode** in kliknite **Odpri kodo**.

### 6.5. Prikaz rezultata

Po uspešnem beleženju se prikaže:

- ime zaposlenega,
- **Prihod zabeležen** ali **Odhod zabeležen**,
- datum in čas.

Skener prebere vsako značko enkrat, dokler je ne odmaknete iz vidnega polja. Če sistem prikaže opozorilo o podvojenem skeniranju, počakajte nekaj sekund in poskusite znova.

---

## 7. Posodobitve in odpravljanje težav

| Težava | Kaj storiti |
|---|---|
| Ni možnosti **Namesti aplikacijo** | Odprite povezavo v Chromu, ne v predogledu druge aplikacije. Posodobite Chrome in poskusite znova. Uporabite lahko **Dodaj na začetni zaslon**. |
| Aplikacija se odpre z naslovno vrstico | Aplikacija je odprta kot zavihek in ne kot nameščena PWA. Ponovno jo namestite ali odprite z ikone na začetnem zaslonu. |
| Kamera ne dela | V Chromu ob naslovu odprite ključavnico → **Dovoljenja** → **Kamera** → **Dovoli**. Zaprite aplikacijo, ki uporablja kamero. Če ne pomaga, uporabite **Skeniraj s fotografijo** ali **Ročni vnos kode**. |
| NFC ne dela | Uporabite Android + Chrome, vklopite NFC in preverite, ali naprava podpira NFC. Na iPhonu uporabite QR ali ročni vnos. |
| Prijava ne uspe | Preverite točen naslov namestitve, uporabniško ime in geslo ter pravice računa. |
| V Požarni varnosti ni objektov | Preverite, da je izbrana prava stranka, in da imate dovoljenje **view_vpp**. |
| Prikazana je stara različica | Zaprite aplikacijo in jo znova odprite. Počakajte, da se posodobitev naloži. Po večji posodobitvi pomaga tudi osvežitev strani. |
| Po posodobitvi je nalepka še vedno napačne velikosti ali obrnjena | V **Požarna varnost → Tiskalnik** znova izberite **300 dpi** in shranite tiskalnik; stara shranjena nastavitev se ne spremeni samodejno. Zaprite in znova odprite PWA, da se naloži nova različica. |
| Podatki se ne shranijo | Preverite internetno povezavo in poskusite znova. Če se napaka ponovi, posredujte čas dogodka in opis podpori. |
| Stran se ne odpre | Preverite, ali je naslovu dodan `/mobile` in ali je spletno mesto dostopno prek HTTPS. |
| V nastavitvah ni najdenega tiskalnika | Preverite, da aplikacija **Browser Print** teče v ozadju, da je vklopljeno iskanje Bluetooth ali omrežja in da je tiskalnik v aplikaciji nastavljen kot privzeti. Preverite tudi, da je spletno mesto med **Accepted Hosts**. |
| Chrome blokira povezavo do tiskalnika | Dovolite dostop do lokalnega omrežja oziroma do tiskalnika, ko Chrome prikaže opozorilo. Zaprite in znova odprite mobilno aplikacijo ter poskusite znova. |
| Testno tiskanje ne uspe | Preverite, da je tiskalnik vklopljen, poln in povezan. Pri Bluetooth povezavi preverite, da tiskalnik ni povezan z drugo napravo. Poskusite znova odpreti Browser Print in nato osvežiti stran. |
| Nalepka je prazna ali odrezana | Preverite, da je v tiskalniku nameščena kartica **55 × 75 mm**, da je izbrana prava ločljivost (za ZD621 12D **300 dpi**) in da je tiskalnik kalibriran. Vsebina ima 3 mm varnostnega odmika od roba. |
| Šumniki se ne natisnejo | Preverite nastavitve znakovnega nabora na tiskalniku. Če tiskalnik ne podpira znakov č, š in ž, uporabite **PDF nalepko** ali se obrnite na podporo za nastavitev slikovnega izpisa. |
| Gumb **Natisni nalepko** se ne odzove | Preverite, da ste prijavljeni, da imate dovoljenje **view_vpp** in da je v nastavitvah tiskalnika shranjen tiskalnik. Odprite **Požarna varnost → Tiskalnik** in zaženite **Testno tiskanje**. |
| **PDF nalepka** prikaže kodo ali prazno stran | Zaprite in znova odprite PWA, da se naloži nova različica. Če se prikaže koda, je odprta stara različica aplikacije. |
| Na nalepki manjka logotip | V **Požarna varnost → Tiskalnik** kliknite **Test logotipa**. Če se logotip natisne, je težava v postavitvi; če se ne, kliknite **Test GFA** in preverite povezavo s tiskalnikom. |
| Gumba **Uredi** ni videti | Urejanje pregleda je na voljo samo uporabnikom z dovoljenjem **manage_vpp**. Preverite pravice svojega računa. |
| Kartice **Skeniraj tipsko ploščico** ni na strani Skeniraj | AI v sistemu ni omogočen ali pa nimate dovoljenja za gasilnike oziroma opremo. Uporabite QR skener ali ročni vnos. |
| AI po fotografiji tipke ne najde predmeta | Fotografirajte izostreno in enakomerno osvetljeno tipsko ploščico, brez bleščanja. Preverite, ali je serijska številka na fotografiji čitljiva. Lokalna inventarna številka se za iskanje ne uporablja. Če predmeta ni v evidenci, ga lahko ustvarite kot nov zapis. |

!!! tip "Namestitev na skupno napravo"
    Na skupni ali javni napravi se po končanem delu vedno odjavite. Ne puščajte odprte seje in ne shranjujte prijavnih QR kod na javno dostopnem mestu.

---

## 8. AI skeniranje nalepk in tipskih ploščic

Ko je AI omogočen, se v obrazcih **Nov gasilnik**, **Pregled gasilnika** in **Nova oprema** prikaže kartica **Skeniraj nalepko**.

1. Kliknite **Fotografiraj** in fotografirajte nalepko, tipsko ploščico ali pregledni list. Če je fotografija že v galeriji, kliknite **Izberi fotografijo**.
2. Kliknite **Preberi podatke** oziroma **Preberi pregled**.
3. Preverite predlagane vrednosti in jih po potrebi popravite.

!!! tip "Kamera v brskalniku ni dovoljena?"
    Gumb **Fotografiraj** odpre kamero telefona neposredno in deluje tudi takrat, ko spletna stran nima dovoljenja za neposreden dostop do kamere.

Pri novem gasilniku in opremi se dopolnijo samo prazna polja. Pri pregledu gasilnika se datum in rezultat prepišeta s preglednega lista. Če prepoznani model ni v šifrantu, se proizvajalec in model shranita kot besedilo; novega modela v šifrant sistem ne doda samodejno. Fotografija se ne shrani; pošlje se ponudniku AI samo za branje. Skeniranje je omejeno na 40 poskusov na posamezno vrsto skeniranja na uporabnika na uro.

### 8.1. Iskanje predmeta po tipski ploščici

Na strani **Skeniraj** je poleg QR skenerja tudi kartica **Skeniraj tipsko ploščico**. Deluje podobno kot QR koda – fotografija nadomesti kodo:

1. Kliknite **Fotografiraj** ali **Izberi fotografijo** in poslikajte tipsko ploščico.
2. Kliknite **Preberi gasilnik** (za gasilne aparate) ali **Preberi opremo** (za delovno opremo).
3. Če je predmet že v evidenci, se odpre njegova kartica. Če je možnih zadetkov več, se prikaže seznam – izberite pravega.
4. Če predmeta ni v evidenci, kliknite **Ustvari nov gasilnik** oziroma **Ustvari novo opremo**. Obrazec se odpre z izpolnjenimi podatki, ki jih preverite in po potrebi dopolnite.

Kaj se uporabi za iskanje: najprej **serijska številka** (edini zadetek odpre kartico takoj). Če se serijska številka ne ujema ali je ni mogoče prebrati, se poiščejo kandidati po **modelu in proizvajalcu** in prikaže seznam za izbiro. Lokalna inventarna številka se za iskanje ne uporablja.

Fotografija ostane na voljo tudi po branju, zato lahko isti posnetek preizkusite še z drugim gumbom (**Preberi gasilnik** / **Preberi opremo**), ne da bi znova fotografirali.

!!! note "Razlika med QR in AI skeniranjem"
    QR koda je natančna in takojšnja. AI branje tipke traja nekaj sekund in je odvisno od kakovosti fotografije, zato vedno preverite prebrane podatke, preden shranite nov zapis.

Podrobnosti: [AI funkcije](manual-sl/ai-funkcije.md).

---

## 9. Varnost in zasebnost

- Uporabljajte samo naslov, ki vam ga je posredoval pooblaščeni skrbnik.
- Preverite, da je povezava **HTTPS** in da brskalnik ne prikazuje opozorila o certifikatu.
- Ne namestite aplikacije s povezave, ki je prejela po e-pošti ali sporočilu, če je ne pričakujete.
- QR koda zaposlenega in prijavna QR koda e-testa sta osebna podatka; ne delite ju.
- QR nalepka gasilnega aparata vodi v mobilno evidence in ni javna stran. Za ogled kartice in pregledov morate biti prijavljeni ter imeti dovoljenje **view_vpp**. Stari javni ROA prikaz gasilnikov ni več na voljo; obstoječe nalepke z staro povezavo je treba nadomestiti z novimi.
- Dostop do kamere in lokacije uporabljajte samo med skeniranjem oziroma vnosom pregleda.
- Za delo brez povezave aplikacija ni namenjena; podatki se shranijo šele, ko je povezava vzpostavljena.
- Fotografije za AI branje se ne shranjujejo v aplikaciji; pošljejo se ponudniku AI za branje in se po obdelavi ne hranijo.

---

## 10. Povezana navodila

- [Prijava v spletni sistem](manual-sl/prijava.md)
- [Požarna varnost in gasilni aparati](manual-sl/pozarna-varnost.md)
- [Delovna oprema in QR kode](manual-sl/delovna-oprema.md)
- [Usposabljanje in e-testi](manual-sl/usposabljanje.md)
- [HRM – upravljanje kadrov](manual-sl/hrm.md)
- [Sinhronizacija med namestitvami](manual-sl/sinhronizacija.md)

Za pomoč se obrnite na svojega skrbnika sistema ali na podporo Optima Prevent.
