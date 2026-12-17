# Pogosta vprašanja (FAQ)

Na tej strani najdete odgovore na pogosto zastavljena vprašanja o programski opremi Optima Prevent. Za lažje iskanje so vprašanja razdeljena po kategorijah.

## Splošna vprašanja

### Kaj je Optima Prevent?
Optima Prevent je celovita programska oprema za upravljanje varnosti in zdravja pri delu (VZD), požarne varnosti (PV) in varstva okolja. Namenjena je podjetjem, ki želijo digitalizirati in optimizirati procese na teh področjih.

### Kdo uporablja Optima Prevent?
Optima Prevent uporabljajo podjetja vseh velikosti, od malih podjetij do velikih korporacij. Predvsem je uporabna za:
- Strokovne delavce za VZD in PV
- Kadrovske službe
- Varnostne inženirje
- Ekološke inženirje
- Vodje proizvodnje in vzdrževanja

### Ali je Optima Prevent skladen z zakonodajo?
Da, Optima Prevent je v celoti prilagojen slovenski zakonodaji s področja varnosti in zdravja pri delu, požarne varnosti in varstva okolja. Redno ga posodabljamo skladno s spremembami zakonodaje.

### Kako poteka implementacija?
Implementacija poteka v več korakih:
1. Začetni sestanek in analiza potreb
2. Namestitev programske opreme
3. Migracija obstoječih podatkov
4. Prilagoditev sistema specifičnim potrebam
5. Usposabljanje uporabnikov
6. Podpora po implementaciji

## Tehnična vprašanja

### Ali Optima Prevent deluje v oblaku ali lokalno?
Optima Prevent je na voljo v obeh različicah:
- Oblačna različica (SaaS): dostopna preko spleta, brez namestitve
- Lokalna različica: nameščena na vaših strežnikih, za organizacije z višjimi varnostnimi zahtevami

### Kako je poskrbljeno za varnost podatkov?
Varnost podatkov zagotavljamo na več nivojih:
- Šifriranje podatkov v mirovanju in prenosu (SSL/TLS)
- Redne varnostne kopije
- Večstopenjsko preverjanje pristnosti
- Nadzor dostopa na podlagi vlog
- Skladnost z GDPR

### Kako se izvajajo posodobitve?
Posodobitve izvajamo redno:
- Oblačna različica: posodobitve se izvajajo avtomatsko, običajno izven delovnega časa
- Lokalna različica: posodobitve se izvajajo po dogovoru z IT oddelkom stranke

## Uporabniška vprašanja

### Pozabil/a sem geslo. Kaj naj storim?
Na prijavni strani kliknite "Pozabljeno geslo" in sledite navodilom za ponastavitev. Če težava ni odpravljena, kontaktirajte administratorja sistema v vašem podjetju ali našo podporo.

### Kako spremenim jezik vmesnika?
Na prijavni strani izberite **SL** ali **EN**. Slovenščina je privzeta. Izbira se zapomni in uporabi ob naslednji prijavi. Če želite jezik spremeniti med delom, se odjavite, na prijavni strani izberite drug jezik in se znova prijavite. Enako velja za portal za stranke.

### Kako dodam novega uporabnika?
Administrator sistema lahko doda nove uporabnike v modulu "Upravljanje uporabnikov":
1. Odprite meni "Sistemske nastavitve"
2. Izberite "Uporabniki"
3. Kliknite "Dodaj uporabnika"
4. Izpolnite potrebne podatke in določite vlogo
5. Za prijavo z Microsoft računom vnesite še **Microsoft Entra ID (object id)**

### Ali se lahko prijavim z Microsoft računom?
Da, če je v **Sistem → Nastavitve → Prijava** omogočena prijava z Microsoft 365 in je vaš uporabnik povezan z Entra ID. Na prijavni strani uporabite gumb **Prijava z Microsoft 365**; prijava z geslom ostane na voljo.

### Zakaj mi prijava z Microsoft računom ne uspe?
Najpogostejši vzroki so: uporabnik v aplikaciji ni povezan (polje **Microsoft Entra ID** v Sistem → Uporabniki), uporabnik je onemogočen, ali je potekel *client secret*. Skrbnik stanje preveri v **Sistem → Nastavitve → Prijava** (gumb **Preveri povezavo** in seznam zadnjih poskusov prijave).

### Ali lahko omejim dostop do določenih modulov?
Da, sistem omogoča podrobno upravljanje dovoljenj. Administratorji lahko določijo, do katerih modulov in funkcij ima posamezni uporabnik dostop.

### Kako izvozim podatke in poročila?
Podatke lahko izvozite v različnih formatih (PDF, Excel, CSV):
1. Odprite želeni modul ali poročilo
2. Poiščite gumb "Izvozi" ali ikono za prenos
3. Izberite želeni format
4. Potrdite izvoz

## Shranjevanje in osnutki

### Ali se moje delo samodejno shrani?
V glavnih obrazcih za RASSL, RASSC, ocene tveganj, VPP objekte ter zdravniške preglede, delovne nezgode in ostale evidence (Recot) da. Med vnosom se shranjuje osnutek; pri obrazcih s predlogo se vsako polje predloge shrani ob spremembi. Podrobnosti so na strani [Samodejno shranjevanje in osnutki](manual-sl/samodejno-shranjevanje.md). V drugih obrazcih je treba podatke shraniti z gumbom **Shrani**.

### Kaj naj naredim, če program javi, da je zapis spremenil drug uporabnik?
To pomeni, da je nekdo drug med vašim delom shranil isti zapis. Vaš osnutek je shranjen. Osvežite stran, kliknite **Nadaljuj z osnutkom**, preglejte razlike in nato znova shranite. Podrobnosti: [Samodejno shranjevanje in osnutki](manual-sl/samodejno-shranjevanje.md).

## Mobilna aplikacija (PWA)

### Kako namestim mobilno aplikacijo?
Mobilna aplikacija Optima Prevent je PWA in se namesti iz brskalnika. Na Androidu odprite naslov svoje namestitve v Chromu in izberite **Namesti aplikacijo** ali **Dodaj na začetni zaslon**. Na iPhonu/iPadu odprite naslov v Safariju in izberite **Deli → Dodaj na začetni zaslon**. Podrobna navodila so v [priročniku za mobilno aplikacijo](manual-mobile-sl.md).

### Ali obstaja APK ali aplikacija v Google Play?
Ne. Mobilna aplikacija je PWA in ne potrebuje APK-ja, trgovine Google Play ali App Store. Namesti se neposredno iz brskalnika in se posodablja skupaj s spletnim sistemom.

### Zakaj ne vidim možnosti »Namesti aplikacijo«?
Povezavo odprite neposredno v Chromu (Android) ali Safariju (iOS), ne v predogledu druge aplikacije ali zasebnem načinu brskalnika. Če možnosti še vedno ni, uporabite **Dodaj na začetni zaslon**.

### Ali mobilna aplikacija deluje brez internetne povezave?
Ne. Aplikacijo lahko odprete, vendar za prijavo, nalaganje podatkov in shranjevanje pregledov potrebujete povezavo s strežnikom. Podatki se ne shranjujejo v čakalno vrsto za kasnejšo sinhronizacijo.

### Ali NFC deluje na iPhonu?
Ne. Web NFC je podprt predvsem v Chromu na Androidu. Na iPhonu/iPadu uporabite QR kodo zaposlenega ali ročni vnos.

### Kako v mobilni aplikaciji izberem stranko?
Na seznamu **Požarna varnost → VPP objekti**, **Delovna oprema** ali **Gasilni aparati** uporabite izbirnik **Stranka** na vrhu seznama. Privzeto je izbrana aktivna stranka iz prijave; z izbiro **Vse stranke** prikažete zapise vseh strank. Izbira filtrira samo ta seznam, se zapomni v seji in ne spremeni aktivne stranke v spletnem sistemu.

### Kje vidim, koliko gasilnikov, hidrantov in APZ ima posamezni objekt?
V mobilni aplikaciji odprite **Požarna varnost → VPP objekti** in izberite objekt. Prikazani so skupno število opreme ter števila po statusih **V redu**, **V 30 dneh**, **Zapadlo**, **Brez pregleda** in **Ni opravil**. Sledijo razdelki **Gasilniki**, **Hidranti** in **SAPZ**; s klikom na **Prikaži postavke** odprete seznam posameznih naprav. Podrobnosti so v [priročniku za mobilno aplikacijo](manual-mobile-sl.md).

### Ali lahko na terenu natisnem nalepko gasilnega aparata?
Da, na Androidu s Chromom in tiskalnikom Zebra. Namestite aplikacijo **Zebra Browser Print**, v njej izberite privzeti tiskalnik, nato pa v mobilni aplikaciji odprite **Požarna varnost → Tiskalnik**, izberite gonilnik **Zebra Browser Print**, poiščite tiskalnik in ga shranite. Nalepko natisnete na kartici gasilnega aparata. Če tiskalnik ni dosegljiv, uporabite **PDF nalepko**. Podrobnosti so v [priročniku za mobilno aplikacijo](manual-mobile-sl.md).

### Kateri tiskalniki so podprti?
Predvidena je uporaba tiskalnikov **Zebra** prek aplikacije Browser Print. Podprta sta Bluetooth in omrežna povezava, odvisno od modela tiskalnika. Za druge modele je treba dodati ustrezen gonilnik; PDF izvoz ostane univerzalna rezerva.

### Kje v mobilni aplikaciji vidim, kaj poteče?
Na nadzorni plošči je kartica **Veljavnost pregledov** s številom zapadlih in tistih, ki potečejo v 30 dneh. Odpre pregled z zavihki **Naprave**, **Gasilniki** in **Hidranti** ter filtri **Vse**, **Poteklo** in **V 30 dneh**. Podrobnosti so v [priročniku za mobilno aplikacijo](manual-mobile-sl.md#47-veljavnost-pregledov).

### Ali se da obstoječi pregled popraviti?
Da. Na kartici gasilnega aparata je ob zadnjem pregledu in v zgodovini pregledov gumb s svinčnikom, ki odpre pregled za urejanje. Po spremembi se datum veljavnosti znova izračuna. Urejanje je na voljo uporabnikom z dovoljenjem **manage_vpp**. Podrobnosti so v [priročniku za mobilno aplikacijo](manual-mobile-sl.md#44-pozarna-varnost-objekti-in-oprema).

### Ali lahko predmet poiščem brez QR kode?
Da. Na strani **Skeniraj** je kartica **Skeniraj tipsko ploščico**, če je AI omogočen. Fotografirate tipsko ploščico, nato pa z gumbom **Preberi gasilnik** oziroma **Preberi opremo** AI preveri, ali je predmet že v evidenci. Če ga ni, ga lahko ustvarite kot nov zapis s prebranimi podatki. Podrobnosti so v [priročniku za mobilno aplikacijo](manual-mobile-sl.md#81-iskanje-predmeta-po-tipski-ploscici).

## Modul VZD

### Kako dodam novo oceno tveganja?
Za dodajanje nove ocene tveganja:
1. Odprite modul "Ocene tveganja"
2. Kliknite "Nova ocena tveganja"
3. Izberite delovno mesto ali aktivnost
4. Identificirajte nevarnosti in tveganja
5. Določite ukrepe
6. Shranite dokument

### Kako upravljam zdravniške preglede?
Upravljanje zdravniških pregledov:
1. Odprite modul "Zdravniški pregledi"
2. Za pregled vseh pregledov kliknite "Seznam pregledov"
3. Za dodajanje novega pregleda kliknite "Nov pregled"
4. Za pregled statistike in poročil uporabite zavihek "Poročila"

### Kako vodim evidenco delovne opreme?
Za vodenje evidence delovne opreme:
1. Odprite modul "Delovna oprema"
2. Za dodajanje nove opreme kliknite "Nova oprema"
3. Za pregled vseh zapisov kliknite "Seznam opreme"
4. Za urejanje kliknite na posamezni zapis

## Usposabljanje zaposlenih

### Kako organiziram usposabljanje zaposlenih?
Za organizacijo usposabljanja:
1. Odprite modul "Usposabljanje"
2. Kliknite "Dodaj tečaj"
3. Izberite tip usposabljanja (VZD, VPP, itd.)
4. Določite datum in lokacijo
5. Dodajte udeležence iz seznama zaposlenih
6. Po usposabljanju vnesite rezultate in izdajte potrdila

### Ali je možno izvesti usposabljanje na daljavo?
Da, Optima Prevent podpira oddaljeno usposabljanje:
1. Ustvarite tečaj in izberite e-test
2. Udeležencem pošljite povezavo za dostop
3. Zaposleni opravijo usposabljanje in test preko spletnega vmesnika
4. Sistem samodejno oceni rezultate in izda potrdila uspešnim kandidatom

### Kako se upravlja z vprašalniki za e-teste?
Za upravljanje vprašalnikov:
1. Odprite modul "Usposabljanje → Vprašalniki"
2. Ustvarite nov vprašalnik ali uredite obstoječega
3. Dodajte vprašanja in možne odgovore (besedilo ali slike)
4. Določite prag uspešnosti (običajno 80%)
5. Dodelite vprašalnik ustreznemu tipu usposabljanja

## Požarna varnost

### Kako vodim evidenco gasilnikov?
Za vodenje evidence gasilnikov:
1. Odprite modul "Požarna varnost → Seznam objektov"
2. Izberite objekt ali dodajte novega
3. Odprite zavihek "Ročni gasilniki"
4. Dodajte posamezne gasilnike ali uvozite CSV/Excel datoteko; za uvoz izberite stranko in lokacijo, gumb pa je viden uporabnikom z dovoljenjem **manage_vpp**
5. Vodite evidence pregledov in servisiranja

### Kaj pomeni rezultat »delno ustreza«?
Pri podrobnem pregledu gasilnika ali hidranta lahko posamezno kontrolno postavko označite kot **Ustreza**, **Delno ustreza** ali **Ne ustreza**. »Delno ustreza« pomeni, da postavka ni popolnoma ustrezna, vendar še ni popolna neustreznost. Opomba z opisom odstopanja je priporočena, ni pa obvezna. Skupni rezultat pregleda se vpiše ločeno.

### Kako pripravim zapisnik o pregledu gasilnikov in hidrantov?
1. Odprite **Požarna varnost → Zapisniki**.
2. Kliknite **Dodaj zapisnik**.
3. Izberite stranko, poslovno enoto, objekt in datum.
4. Označite preglede gasilnikov in/ali hidrantov.
5. Vnesite izvajalce ter shranite zapisnik.
6. V seznamu zapisnikov uporabite ikono **PDF** ali **DOCX** za izvoz.

Podrobnosti so v poglavju [Požarna varnost](manual-sl/pozarna-varnost.md#pregledi-gasilnikov-in-hidrantov).

### Kako dokumentiram vaje evakuacije?
Za dokumentiranje vaj evakuacije:
1. Odprite modul "Požarna varnost → Seznam objektov"
2. Izberite objekt
3. Odprite zavihek "Vaje evakuacije"
4. Kliknite "Dodaj vajo"
5. Vnesite datum, število udeležencev, čas evakuacije in opažanja
6. Dodajte morebitne priloge (fotografije, zapisniki)

## Analitika in poročila

### Kako spremljam roke veljavnosti?
Za spremljanje rokov veljavnosti:
1. Odprite modul "Analitika → Periodika" (ob naslovu je oznaka **Za opraviti**)
2. Preglejte tabelo s pregledi, katerim se izteka veljavnost
3. Filtre nastavite v obrazcu in v filtrirnih sklopih (Zaposleni, Usposabljanje, Delovna oprema, Zdravniški pregledi …), nato kliknite **Najdi**
4. Za celovit pregled uporabite koledarski pogled

### Kako pripravim letno poročilo?
Za pripravo letnega poročila:
1. Odprite modul "Analitika → Pregled realizacije" (ob naslovu je oznaka **Opravljeno**)
2. Nastavite časovno obdobje (npr. 1.1.2025 - 31.12.2025)
3. Izberite želene parametre v obrazcu in v filtrirnih sklopih, nato kliknite **Najdi**
4. Generirajte poročilo v obliki tabele ali grafa
5. Izvozite v PDF ali Excel za nadaljnjo uporabo

## Dokumentni tok in Finance

### Kje vidim potrjene zapisnike?
Potrjeni zapisniki so prikazani v **ERP → Finance**. Privzeto so prikazani samo potrjeni dokumenti; s filtrom **Prikaži vse dokumente** lahko prikažete tudi osnutke in dokumente v potrjevanju. Zavihek **Projekti in naloge** prikazuje še vse projekte in delovne naloge (DN).

### Zakaj zapisnika ne vidim v Finance?
- Zapisnik je še v osnutku ali v potrjevanju — vklopite filter **Prikaži vse dokumente**.
- Za stranko je nastavljen dokumentni tok, zapisnik pa še ni bil poslan v potrditev.
- Zapisnik je zavrnjen ali v popravku — najprej ga je treba popraviti in ponovno poslati.
- Če za stranko ni aktivnega toka, bi moral biti zapisnik samodejno potrjen; osvežite stran in preverite nastavitve.

### Ali se zapisnik samodejno potrdi?
Da, če za stranko in modul ni aktivnega dokumentnega toka. Če je tok nastavljen, je treba zapisnik poslati v potrditev in počakati na odločitev potrjevalcev.

### Ali komentarji blokirajo potrditev?
Ne. Potrjevalec lahko dokument potrdi tudi ob odprtih komentarjih. Komentarji so vidni v Finance, status pa je **Odprto / Narejeno / Preklicano**.

### Ali Finance izdaja račune?
V trenutni različici ne. Finance prikazuje potrjene dokumente ter ločen pregled projektov in delovnih nalogov; omogoča označevanje statusa **Odprto / Narejeno / Preklicano**. Izdelava računov je predvidena v naslednji fazi.

## Podpora in nadgradnje

### Kako prijavim težavo v programu?
Težave lahko prijavite na več načinov:
1. Preko GitHub Issues: [Prijava napake](https://github.com/a1info/support/issues/new?template=bug_report.yml)
2. Po e-pošti: [svetovanje@optima-prevent.eu](mailto:svetovanje@optima-prevent.eu)
3. Telefonsko na številko podpore (v delovnem času)

### Kako lahko predlagam novo funkcionalnost?
Predloge za nove funkcionalnosti lahko podate:
1. Preko GitHub Issues: [Predlog funkcionalnosti](https://github.com/a1info/support/issues/new?template=feature_request.yml)
2. Po e-pošti: [svetovanje@optima-prevent.eu](mailto:svetovanje@optima-prevent.eu)
3. Neposredno vašemu skrbniku

### Kako poteka nadgradnja sistema?
Nadgradnja sistema poteka različno glede na tip namestitve:
1. **Oblačna različica**: nadgradnje izvajamo samodejno v času najmanjše obremenitve
2. **Lokalna različica**: 
   - Pošljemo obvestilo o razpoložljivi nadgradnji
   - Dogovorimo termin nadgradnje
   - Izvedemo nadgradnjo in testiranje
   - Pripravimo zapisnik o nadgradnji

### Ali so na voljo izobraževanja za uporabnike?
Da, nudimo različne oblike izobraževanj:
1. Osnovno izobraževanje ob implementaciji
2. Napredna izobraževanja za administratorje
3. Tematska izobraževanja ob večjih nadgradnjah
4. Spletni seminarji za nove funkcionalnosti
5. Video navodila za posamezne module
