# AI funkcije

Optima Prevent podpira plačljivega ponudnika umetne inteligence (OpenAI, Anthropic, Mistral ali drug združljiv API). AI pomaga pri pripravi besedil in branju fotografij, vendar so vsi rezultati **osnutki**, ki jih mora uporabnik pregledati pred shranjevanjem ali pošiljanjem.

!!! info "AI je neobvezen"
    AI funkcije so vidne samo, ko jih superadmin omogoči v **Sistem → Nastavitve → AI**. Če AI ni omogočen, se v aplikaciji ne prikažejo niti gumbi niti kartice z oznako AI.

---

## Kje se uporablja AI

| Področje | Kaj AI pripravi | Kje v aplikaciji |
|---|---|---|
| Nadzorna plošča | Kratek dnevni povzetek in do tri prednostne naloge | Vrh nadzorne plošče, kartica **AI dnevni povzetek** |
| Mobilna aplikacija | Prebere nalepko, tipsko ploščico ali pregledni list in predlaga podatke | Nov gasilnik, pregled gasilnika, nova oprema |
| ERP – ponudbe | Kratko opombo ponudbe iz izbranega kupca in storitev | Obrazec ponudbe, gumb **Predlog opombe (AI)** |
| CRM | Predlog odgovora na zadnjo interakcijo | Obrazec interakcije, gumb **Predlog odgovora (AI)** |
| Požarna varnost | Povzetek pregleda za poročilo | Obrazec skupine pregledov, gumb **Povzetek (AI)** |

---

## Vklop in nastavitev

Nastavitve so dostopne **superadminu in administratorju**. Administrator lahko nastavitve ureja in preizkusi, celotnega ključa pa ne more razkriti; to lahko stori samo superadmin.

1. Odprite **Sistem → Nastavitve → AI**.
2. Izberite **ponudnika**. Ob izbiri se predlaga privzeti naslov API-ja.
3. Vnesite **model**. Za skeniranje nalepk izberite model, ki podpira slike (na primer `gpt-4.1-mini` ali `gemini-flash-lite-latest`).
4. Vnesite **API ključ**.
5. Kliknite **Preveri povezavo**. Test pošlje kratko sporočilo in preveri, ali model vrne besedilo. Če je povezava uspešna, kliknite **Shrani**.
6. Vklopite stikalo **Omogoči AI funkcije** in shranite.

| Polje | Pomen |
|---|---|
| **Ponudnik** | OpenAI, Anthropic, Mistral ali po meri (OpenAI združljiv API). |
| **Naslov API-ja** | Osnovni naslov, na primer `https://api.openai.com/v1`. |
| **Model** | Model, ki ga ponudnik uporablja za besedilo in slike. Za Gemini uporabite stabilen model, na primer `gemini-flash-lite-latest`. |
| **API ključ** | Skrivni ključ ponudnika. Shrani se šifrirano. |
| **Mesečna omejitev** | Neobvezna referenca za spremljanje stroškov. Samodejno omejevanje porabe še ni vključeno. |

!!! note "Shranjevanje ključa"
    Ključ je shranjen šifrirano v bazi. Celoten ključ lahko vidi in razkrije samo superadmin; vsak prikaz se zabeleži v dnevnik. Če je ključ nastavljen samo v `.env`, ga v obrazcu ni mogoče razkriti.

---

## Nadzorna plošča – AI dnevni povzetek

Ko je AI omogočen, se na vrhu nadzorne plošče prikaže kartica **AI dnevni povzetek**. Povzetek se pripravi iz vaših zapadlih nalog, opravil, odobritev in neprebranih obvestil.

- Povzetek se naloži po odprtju strani, da ne upočasni prikaza nadzorne plošče.
- Prikaže kratek povzetek in do tri predlagane naloge.
- Gumb **Osveži** pripravi nov povzetek.
- Rezultat se za posameznega uporabnika shrani za tekoči dan; ob spremembi jezika se pripravi nov povzetek.

!!! warning "Preverite podatke"
    AI ne izračunava številk; te pripravi aplikacija. Kljub temu pred ukrepanjem preverite povezave in zapise v modulu.

---

## Mobilna aplikacija – skeniranje nalepk

Kartica **Skeniraj nalepko** se prikaže v obrazcih:

- **Nov gasilnik** – prebere tipsko ploščico ali nalepko gasilnika,
- **Pregled gasilnika** – prebere ročno izpolnjen ali natisnjen pregledni list,
- **Nova oprema** – prebere tipsko ploščico opreme.

Postopek:

1. Odprite obrazec in v kartici AI izberite **Fotografija nalepke**.
2. Fotografirajte nalepko ali tipsko ploščico.
3. Kliknite **Preberi podatke** oziroma **Preberi pregled**.
4. Preverite predlagane vrednosti in jih po potrebi popravite.
5. Nadaljujte z običajnim shranjevanjem.

Pravila:

- Pri novem gasilniku in opremi se dopolnijo **samo prazna polja**; obstoječih vrednosti AI ne prepiše.
- Pri pregledu gasilnika se **datum in rezultat pregleda prepišeta** iz preglednega lista. Veljavnost v mesecih se izpolni, kadar je izbrana vrsta pregleda in je mogoče izračunati naslednji datum.
- Fotografija se pošlje ponudniku AI samo za branje podatkov in se v aplikaciji ne shrani.
- Skeniranje je omejeno na 20 poskusov na posamezno vrsto skeniranja na uporabnika na uro (nalepka gasilnika, pregledni list, tipska ploščica opreme).
- Priporočena je ostra fotografija pri dobri svetlobi. Formati JPEG, PNG in WebP so podprti; HEIC je odvisen od podpore strežnika.

---

## ERP – predlog opombe ponudbe

V obrazcu ponudbe je ob polju **Opomba** gumb **Predlog opombe (AI)**.

1. Izberite kupca in dodajte vsaj eno storitev.
2. Kliknite gumb. AI pripravi kratko opombo iz kupca in izbranih storitev.
3. Če je opomba že izpolnjena, aplikacija pred zamenjavo zahteva potrditev.
4. Opombo preglejte in po potrebi uredite; šele nato shranite ponudbo.

AI ne navaja cen, popustov, datumov ali obljub, ki jih ne bi bilo v podatkih.

---

## CRM – predlog odgovora

V obrazcu interakcije je nad poljem **Opomba** gumb **Predlog odgovora (AI)**.

1. Izberite kontakt in vnesite zadevo.
2. Kliknite gumb. AI pripravi odgovor iz kontakta, zadeve in zadnjega sporočila.
3. Če je besedilo že izpolnjeno, aplikacija pred zamenjavo zahteva potrditev.
4. Odgovor preglejte, dopolnite in šele nato shranite ali pošljite.

!!! warning "Osebni podatki"
    Predlog odgovora lahko vsebuje ime in priimek ter vsebino komunikacije. Pred uporabo AI v CRM se prepričajte, da imate ustrezno pravno podlago in da ponudnik AI obdeluje podatke v skladu s pogodbo (DPA) oziroma v EU.

---

## Požarna varnost – povzetek pregleda

V obrazcu skupine pregledov je ob polju **Opis** gumb **Povzetek (AI)**.

1. Izberite objekt in preglede, ki jih želite zajeti v poročilo.
2. Kliknite gumb. AI pripravi 2–3 odstavke iz števila pregledov, rezultatov in morebitnih opomb.
3. Če je opis že izpolnjen, aplikacija pred zamenjavo zahteva potrditev.
4. Povzetek preglejte in shranite skupino pregledov. Besedilo se uporabi v poročilu.

AI ne izmišlja napak, številk ali datumov; uporablja samo izbrane preglede.

---

## Podatki in zasebnost

- AI funkcije pošljejo ponudniku **izbrano besedilo ali fotografijo**. Fotografije se ne shranjujejo v aplikaciji.
- V CRM in pri strankah so lahko v besedilu osebni podatki. Uporabite ponudnika z ustrezno pogodbo o obdelavi podatkov in, kadar je mogoče, EU gostovanje.
- API ključ je šifriran. Dostop do celotnega ključa ima samo superadmin.
- V dnevnik se zapišejo uporabnik, model in število žetonov; vsebina sporočil se ne zapiše v dnevnik AI klicev.

---

## Omejitve

- Rezultati AI so lahko napačni ali nepopolni. **Vedno jih preglejte.**
- Mesečna omejitev v nastavitvah je za zdaj samo referenca; sistem porabe ne ustavi samodejno.
- Besedilne AI funkcije so omejene na 60 klicev na uporabnika na uro; skeniranje na 20 na posamezno vrsto skeniranja.
- AI odgovarja v jeziku uporabniškega vmesnika.
- Nekateri eksperimentalni ali predogledni modeli lahko vrnejo prazen odgovor. Uporabite stabilen model; pri Gemini se je kot zanesljiv izkazal `gemini-flash-lite-latest`.
- Gumb **Preveri povezavo** pošlje kratko testno sporočilo in preveri tudi, ali model vrne besedilo.
- Skeniranje je odvisno od kakovosti fotografije in podpore strežnika za posamezne formate slik.

---

## Izklop

1. Odprite **Sistem → Nastavitve → AI**.
2. Izklopite **Omogoči AI funkcije** in shranite.

Vsi gumbi in kartice AI se ob naslednjem odprtju ali osvežitvi strani skrijejo. Shranjeni ključ ostane; če ga želite zamenjati, vnesite novega in shranite. Ključa v obrazcu ni mogoče izbrisati; prepišite ga z novim.

---

## Odpravljanje težav

| Težava | Možni vzrok | Ukrep |
|---|---|---|
| Gumba ali kartice AI ni | AI ni omogočen ali uporabnik nima dovoljenja | Preverite **Sistem → Nastavitve → AI** in pravice uporabnika. |
| **Preveri povezavo** vrne 401/403 | Napačen ali preklican ključ | Vnesite nov ključ in znova preverite povezavo. |
| **Preveri povezavo** vrne 404 | Napačen naslov API-ja ali model | Preverite osnovni URL in ime modela. |
| **Preveri povezavo** je uspešna, a model ne vrne besedila | Model je eksperimentalen, predogledni ali napačno poimenovan | Uporabite stabilen model, na primer `gemini-flash-lite-latest` ali `gpt-4.1-mini`. |
| AI povzetek ni na voljo | Ponudnik ni dosegljiv, ključ je potekel ali je dosežena omejitev | Poskusite znova, preverite povezavo in dnevnik aplikacije. |
| Skeniranje ne prebere nalepke | Zamegljena ali odsevna fotografija, nepodprt format | Ponovite fotografijo pri dobri svetlobi ali vnesite podatke ročno. |
| AI odgovori v napačnem jeziku | Uporabniški vmesnik je v drugem jeziku | Preklopite jezik aplikacije; povzetek se pripravi v izbranem jeziku. |

---

## Za skrbnike

- Privzete vrednosti so v `config/ai.php`; posamezna vrednost iz `.env` (`AI_*`) se uporabi, dokler v bazi ni shranjena.
- Po spremembi konfiguracije v produkciji zaženite `php artisan config:cache`.
- Nastavitve so shranjene v tabeli `system` (`ai_*` stolpci). Ključ je šifriran z `APP_KEY`; ob menjavi ključa aplikacije shranjenega ključa ne bo mogoče dešifrirati.
- Dogodka **AI SETTINGS** in **AI KEY REVEALED** sta zapisana v dnevnik aktivnosti.
- Za skeniranje je priporočen model, ki podpira slike in besedilo (na primer `gpt-4.1-mini`).
