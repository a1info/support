# Fizične osebe in stanovanjske stavbe

V sistemu OP5 se za fizične osebe in stanovanjske stavbe, ki niso stranke-podjetja, uporabljata dve skupni evidenci:

| Evidenca | Uporabite za |
|---|---|
| **Fizična oseba** | Posameznike, ki potrebujejo usposabljanje, pregled gasilnika ali drugo storitev in nimajo svoje stranke-podjetja. |
| **Stanovanjske stavbe** | Stanovanjske stavbe, ki niso stranka, ampak le lokacija oziroma objekt pregleda. |

To sta **tehnični skupni evidenci**. Omogočata, da se evidence, pregledi, usposabljanja in dokumenti pravilno prikažejo v analitiki in poročilih. Nista namenjeni izdajanju ponudb, pogodb ali računov.

Skupni evidenci se ne ponujata v izbirnikih za portalne uporabnike, CRM, HRM, DocFlow in obvestila; tam izberite pravo stranko.

!!! info "Kdaj uporabiti kaj"

    | Primer | Kam vpisati |
    |---|---|
    | Zaposleni v podjetju | Obstoječa stranka → **Zaposleni** |
    | Fizična oseba brez svoje stranke | **Fizična oseba** → **Nova fizična oseba** |
    | Stanovanjska stavba brez upravnika oziroma plačnika | **Stanovanjske stavbe** → **Nova stanovanjska stavba** |
    | Stavba z upravnikom ali lastnikom, ki je stranka | Obstoječa stranka → **Požarna varnost** → nov objekt |
    | Podjetje z več lokacijami | Obstoječa stranka → poslovne enote |

---

## Dodajanje fizične osebe

**Dostop:** Zaposleni → Seznam zaposlenih → na **desni strani** gumb **Nova fizična oseba**

Gumb je namenoma na desni strani, da se ne zamenja z obstoječim postopkom dodajanja zaposlenega:

- **+** doda zaposlenega k trenutno izbrani stranki.
- **Nova fizična oseba** odpre obrazec s stranko **Fizična oseba** in pripravljeno **novo lokacijo**.

Namig na gumbu: **Fizična oseba brez stranke – ustvari osebo in lokacijo**.

### Potek

1. Kliknite **Nova fizična oseba**.
2. Izpolnite podatke o osebi:
   - ime in priimek (obvezno),
   - datum rojstva, EMŠO, e-pošta, telefon (neobvezno),
   - naslov, PŠ in mesto stalnega bivališča (neobvezno).
3. V razdelku **Lokacija** izberite:
   - **Obstoječa lokacija** — če oseba že ima lokacijo oziroma gospodinjstvo, ali
   - **Nova lokacija** — če je še ni.
4. Pri novi lokaciji se **naziv samodejno predlaga iz naslova**. Vnesite še naslov, PŠ in mesto.
5. Shranite. Odpre se kartoteka fizične osebe.

!!! tip "Naslov in naziv lokacije"
    Lokacija naj bo poimenovana po naslovu ali gospodinjstvu (npr. **Prešernova 5** ali **Gospodinjstvo Novak**), ne po eni osebi. Tako lahko isto lokacijo uporablja več oseb.

### Obvezna polja pri novi lokaciji

| Polje | Obvezno | Opomba |
|---|---|---|
| Naziv | Da | Predlagan iz naslova; lahko ga spremenite |
| Naslov | Da | Ulica in hišna številka |
| PŠ | Ne | Priporočeno zaradi poročil |
| Mesto | Da | Mesto bivališča oziroma lokacije |

---

## Dodajanje stanovanjske stavbe

**Dostop:** Požarna varnost → Seznam objektov → na **desni strani** gumb **Nova stanovanjska stavba**

Tudi ta gumb je ločen od običajnega **+**, ki doda objekt k trenutno izbrani stranki.

Namig na gumbu: **Objekt PV brez stranke – ustvari stavbo in lokacijo**.

### Potek

1. Kliknite **Nova stanovanjska stavba**.
2. Izpolnite podatke o objektu:
   - naziv objekta,
   - stopnja požarne ogroženosti,
   - število oseb, površina, višina, število etaž,
   - namen uporabe in opis,
   - katastrski podatki.
3. V razdelku **Lokacija** izberite **Nova lokacija** ali **Obstoječa lokacija**.
4. Pri novi lokaciji vnesite naziv, naslov, PŠ in mesto. Naziv se predlaga iz naslova.
5. Shranite. Odpre se objekt, kjer dodate gasilnike, hidrante in preglede.

!!! info "Lastnik in najemnik"
    Pri stanovanjskih stavbah se polji **Lastnik objekta** in **Uporabnik / najemnik** ne prikazujeta in se ne shranjujeta. Stavba je lokacija oziroma objekt, ne stranka.
    Če ima stavba upravnika ali lastnika, ki je v sistemu že stranka, uporabite običajni postopek **Dodaj objekt** in izberite to stranko.

---

## Lokacije in skupna uporaba

Lokacija je **skupna točka**, ne oseba. Zato jo lahko uporablja več zapisov:

- več fizičnih oseb na istem naslovu (npr. družina),
- več objektov na istem naslovu,
- več pregledov in usposabljanj na isti lokaciji.

Pravila:

- Ista stranka + isti naslov + PŠ + mesto → sistem **ponovno uporabi obstoječo lokacijo**.
- Če se oseba preseli, izberite ali ustvarite **novo lokacijo**; stari zapisi ostanejo na stari lokaciji.
- Lokacije ni mogoče pustiti prazne. Izberite obstoječo ali ustvarite novo.
- Glavna lokacija skupne evidence (**Fizična oseba** oziroma **Stanovanjske stavbe**) je samo tehnična. Za nove osebe in stavbe praviloma izberite **Novo lokacijo**.

---

## Usposabljanja

Za usposabljanje fizične osebe:

1. Najprej dodajte osebo po postopku **Nova fizična oseba** (če še ne obstaja).
2. Odprite **Usposabljanje → Dodaj tečaj**.
3. Kot stranko izberite **Fizična oseba**.
4. Kot poslovno enoto oziroma lokacijo izberite **lokacijo te osebe**.
5. Dodajte udeleženca.

!!! tip "Hitrejši postopek"
    Na kartici osebe kliknite **Dodaj usposabljanje**. Stranka **Fizična oseba** in lokacija osebe se prednastavita.

!!! warning "Ne izberite glavne lokacije skupne evidence"
    Če je pri tečaju izbrana glavna lokacija **Fizična oseba**, seznam udeležencev prikaže vse fizične osebe. Za posameznika vedno izberite njegovo lokacijo.

Podrobnosti: [Usposabljanje](usposabljanje.md).

---

## Pregledi gasilnikov in hidrantov

Za fizično osebo:

1. Dodajte osebo in njeno lokacijo.
2. V **Požarni varnosti** ustvarite objekt pod stranko **Fizična oseba** in izberite lokacijo osebe.
3. Objektu dodajte gasilnike oziroma hidrante in preglede.

Za stanovanjsko stavbo:

1. Ustvarite stavbo z gumbom **Nova stanovanjska stavba**.
2. Objektu dodajte gasilnike, hidrante in preglede.
3. Pri pregledu izberite lokacijo stavbe in nato objekt.

!!! tip "Hitrejši postopek"
    Na kartici objekta kliknite **Nov pregled**. Lokacija in objekt se prednastavita.

Podrobnosti: [Požarna varnost](pozarna-varnost.md).

---

## Poročila in dokumenti

- V pregledih veljavnosti in realizacije je v stolpcu stranke lahko prikazana **Fizična oseba** ali **Stanovanjske stavbe**.
- Dejanski zapis prepoznate po **lokaciji**, **osebi** oziroma **objektu**. Za posameznega naročnika uporabite filter po lokaciji.
- Dokumenti **usposabljanj** in **zapisnikov VPP pregledov** za ti dve evidenci uporabljajo naziv in naslov lokacije. Ostali dokumenti (APZ, evakuacija, meritve, ocene tveganj) ostanejo nespremenjeni.
- Skupna računa nista namenjena ponudbam, pogodbam ali računom. Za finančne dokumente uporabite pravo stranko.

!!! warning "Portal za stranke"
    Skupni evidenci **Fizična oseba** in **Stanovanjske stavbe** sta izključeni iz izbirnika pri ustvarjanju portalnih uporabnikov. Za portalno prijavo posamezne fizične osebe se obrnite na podporo; skupna evidenca še ne ločuje portalnih podatkov po lokaciji.

---

## Pogosta vprašanja

**Zakaj osebe ne vidim na seznamu zaposlenih?**
Preverite izbirnik aktivne stranke v zgornjem meniju. Fizične osebe so pod stranko **Fizična oseba**, ne pod podjetjem.

**Ali lahko več oseb uporablja isti naslov?**
Da. Pri drugi osebi izberite obstoječo lokacijo ali vnesite isti naslov; sistem jo bo ponovno uporabil.

**Ali je stanovanjska stavba stranka?**
Ne. Stavba je lokacija oziroma objekt pod evidenco **Stanovanjske stavbe**. Stranka je lahko le upravnik, lastnik ali druga pravna oseba.

**Kam vpišem lastnika stavbe?**
Lastnik se pri stanovanjskih stavbah ne vodi. Če je lastnik ali upravnik stranka v sistemu, uporabite običajni postopek z izbiro te stranke.

**Kaj če oseba nima naslova?**
Za novo lokacijo sta naslov in mesto obvezna. Če naslova ne želite vnašati, izberite obstoječo lokacijo. Brez lokacije zapisa ni mogoče shraniti.
