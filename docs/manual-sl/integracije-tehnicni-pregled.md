# Integracije – tehnični pregled

**Namen:** podlaga za tehnični pregled integracij pri IT službi naročnika oziroma
pri dobavitelju. Stran opisuje, kaj je standardno podprto, kako je povezava
zavarovana, katere podatke je mogoče izmenjevati in česa v tej različici ni.

---

## Pregled povezav

| Povezava | Med kom | Namen |
|---|---|---|
| **Partner Sync** | dve namestitvi Optima Prevent | matični podatki v eno smer, opravljeno delo v drugo |
| **ERP Sync** | Optima Prevent ↔ Business Central | ponudbe in pogodbe v prodajna naročila, status in referenca računa nazaj |
| **Medic Exchange** | Optima Prevent ↔ izvajalec medicine dela | napotnice in izvidi |

Podrobnosti: [Partner Sync](sinhronizacija.md), [ERP Sync](erp-sinhronizacija.md),
[Medic Exchange](medic-exchange.md).

---

## Kaj je standardno in kaj zahteva razvoj

| Področje | Standardno | Zahteva razvoj |
|---|---|---|
| Povezava dveh namestitev Optima Prevent | da | — |
| Povezava z Business Central | da — konektor je izdelan | ostane integracija in test |
| Drug ERP (SAP, …) | — | razvoj, testiranje in integracija po ponudbi |
| Prejem zaposlenih iz zunanjega kadrovskega sistema | končna točka `/custemployee/upsert` je na voljo | odjemalec na strani kadrovskega sistema (HMAC) |
| Samodejna deaktivacija iz kadrovskega sistema | — | prenos zastavice aktivnosti; privzeti pošiljatelj je ne pošilja |
| Vračanje usposabljanj v kadrovski sistem | podatki, poročila, PDF in Excel izvozi | konektor pisanja v ciljni sistem |
| Enotna prijava (SSO, Microsoft Entra ID) | — | ni standardno podprta; izvedljiva kot prilagoditev |
| Ocene tveganj in požarna varnost | — | nista v obsegu Partner Sync |

---

## Avtentikacija

### Partner Sync

- Vsaka zahteva je podpisana z **HMAC-SHA256**; podpis pokriva metodo, pot,
  časovni žig in točno telo zahteve.
- Glava: `Authorization: hmac key="<api_key>",sig="<base64>",ts=<unix>`.
- Časovni žig velja **5 minut** v obe smeri; strežnika morata imeti sinhroniziran
  čas (NTP).
- Poverilnice so vezane na posamezno partnersko povezavo; API skrivnost je v bazi
  shranjena šifrirano.

Celotna oblika podpisa in seznam končnih točk: [Partner Sync](sinhronizacija.md).

### ERP Sync

- **OAuth2 client credentials** prek Azure aplikacije (Client ID in Client Secret,
  Tenant ID, Company ID).
- Ločeni poverilnici za sandbox in produkcijo.
- Produkcijsko pisanje je privzeto izklopljeno; vklopi se s stikalom
  **Omogoči produkcijsko pošiljanje**.

---

## Tehnične zahteve

| Okolje | Zahteve |
|---|---|
| **Optima Prevent v oblaku** | na strani naročnika ni infrastrukture; potrebujeta se brskalnik in dostop HTTPS |
| **Lokalna namestitev** | Linux, PHP 8.3 ali novejši, PostgreSQL, javno dosegljiv HTTPS z veljavnim potrdilom, `cron` vsako minuto (`schedule:run`), delavec čakalne vrste (`queue:work`), NTP, izhodni HTTPS (443) do partnerja oziroma Business Central |
| **Business Central** | registrirana Azure aplikacija, pravice za branje strank/artiklov in pisanje prodajnih naročil, potrjeni davčni podatki in številčenje |

---

## Pogostost, ponovitve in idempotenca

| Korak | Kako |
|---|---|
| Zaznava spremembe | takoj ob shranitvi zapisa (observer → odhodna pošta) |
| Dostava | vsako minuto prek urnika, brez prekrivanja izvajanj |
| Ponovitev po napaki | z zamikom `min(60, 2^poskus)` minut |
| Ponovitev pri HTTP 429 | z zamikom `min(120, 5 · 2^poskus)` minut |
| HTTP 4xx (razen 409) | sporočilo se ne ponavlja; najprej je treba odpraviti vzrok |
| Zgodovinski prenos | ročno, v serijah 10–500 zapisov, po vrstnem redu odvisnosti |

Prejem je **idempotenten** glede na kombinacijo `(connection_id, message_uuid)`.
Če je sporočilo že uspešno obdelano, prejemnik vrne **200** in ga ne obdela
ponovno. Pri izklopljenem produkcijskem pošiljanju ERP sporočilo ostane v stanju
**pending** in se ponovno preveri vsakih 5 minut.

---

## Podatki, ki se prenašajo

### Zaposleni

Končna točka `POST /api/partner/v1/custemployee/upsert` sprejme:

| Polje | Vsebina | Opomba |
|---|---|---|
| `uuid` | UUID zaposlenega | identiteta na obeh straneh |
| `customerTaxId` | davčna številka stranke | ujemanje stranke; stranke se ne sinhronizirajo |
| `custlocationUuid` | poslovna enota | obvezno; ob neujemanju se uporabijo `locName`, `locAddress`, `locZip`, `locCity` |
| `wpempUuid` | delovno mesto (zasedba) | neobvezno |
| `name`, `surname` | ime in priimek | obvezno |
| `date_birth` | datum rojstva | neobvezno |
| `emso` | EMŠO | neobvezno; uporablja se za ujemanje identitete |
| `email`, `tel`, `address`, `city`, `zip` | kontaktni podatki | neobvezno |
| `edu_level`, `date_emp`, `date_wp`, `citizenship` | izobrazba, datumi, državljanstvo | neobvezno |
| `ind_active` | zastavica aktivnosti | neobvezno; privzeto 1 |
| `gender`, `nr_disability`, `descr`, `note`, `ind_validity` | ostali atributi | neobvezno |
| `updated_at` | čas spremembe | obvezno |

!!! note "Razlika med pošiljateljem in prejemnikom"
    Privzeti pošiljatelj (druga namestitev Optima Prevent) pošlje le ime,
    priimek, datum rojstva, EMŠO, delovno mesto in poslovno enoto. Ostala polja
    končna točka sprejme, zato jih lahko pošlje zunanji sistem, ki izvaja
    integracijo.

### Delovno mesto (zasedba)

| Polje | Vsebina |
|---|---|
| `uuid` | UUID zasedbe delovnega mesta |
| `customerTaxId` | davčna številka stranke |
| `wpUuid` | tipično delovno mesto (TDM) |
| `custdepartUuid` | organizacijska enota (oddelek) |
| `name`, `code` | naziv in koda delovnega mesta |
| `descr`, `desc_req` | opis in opis zahtev |

Organizacijske enote so v sistemu hierarhične (nadrejena enota, koda, odgovorna
oseba). **Nadrejeni ni polje zaposlenega** – odgovorna oseba je določena na
ravni organizacijske enote.

### Opravljeno delo

V smeri od izvajalca k lastniku podatkov se prenašajo tečaji in udeleženci
(datum, veljavnost v mesecih, datum poteka, uspešnost, številka potrdila),
pregledi delovne opreme in EKO meritve. Podrobnosti in seznam ostalih entitet:
[Partner Sync](sinhronizacija.md).

---

## Kadrovski sistem (HRIS)

### Kaj je mogoče danes

1. **Uvoz iz Excel predloge** (`tplImportCustemployee.xlsx`) – ročni, ponovljivi uvoz.
2. **Partner Sync** – če je vir podatkov druga namestitev Optima Prevent.
3. **Neposredni klic končne točke** `/custemployee/upsert` – možno za vsak sistem,
   ki zna podpisati zahtevo s HMAC-SHA256.
4. **Portal za stranke** – stranka sama vzdržuje seznam zaposlenih in delovne statuse.

### Polja, ki so na voljo za mapiranje

| Polje v Optimi | Namen pri integraciji |
|---|---|
| Zunanji ID (`external_id`) | ključ zapisa v kadrovskem sistemu |
| Šifra DM (`position_code`) | šifra delovnega mesta iz kadrovskega sistema |
| Stroškovno mesto (`cost_center_code`, `cost_center_name`) | organizacijsko poročanje |
| Oddelek (`custdepart`) | organizacijska enota, hierarhija |
| Obrat (`custplant`) | lokacija proizvodnje |
| Delovno mesto (`wpemp`, TDM) | osnova za zahtevana usposabljanja in preglede |
| Delovni status | aktiven, bolniški, porodniški, starševski, izobraževalni, neplačani dopust |

Podatkovni model je bil razširjen tako, da sprejme SAP organizacijsko strukturo:
zunanji ID zaposlenega, šifro delovnega mesta, stroškovno mesto (šifra in naziv),
oddelek z nadrejeno enoto in obrat. Mapiranje je zato mogoče brez spremembe sheme.

!!! note "Kaj je treba še urediti"
    Ta polja so v podatkovnem modelu in na obrazcih. Obstoječa končna točka
    `custemployee/upsert` jih še ne sprejema, zato je njihov prenos del
    integracije (razširitev pogodbe sporočila).

### Česa ni

- Standardnega konektorja na zunanji kadrovski sistem (ni vgrajenega odjemalca).
- Samodejnega prenosa delovnega statusa in deaktivacije iz zunanjega sistema.
- Polja »nadrejeni« na zaposlenem.
- Enotne prijave (SSO) brez razvoja.

---

## Vračanje podatkov v kadrovski sistem

Na voljo so podatki o opravljenih usposabljanjih: tip tečaja, datum izvedbe,
veljavnost v mesecih, izračunan datum poteka, uspešnost in številka potrdila.
Uporabnik jih vidi v evidenci, poročilih in na PDF potrdilih; sezname je mogoče
izvoziti v Excel.

Samodejno pisanje v zunanji kadrovski sistem ni standardna funkcija. Izvedljivo
je kot prilagoditev, v smeri druge namestitve Optima Prevent pa deluje že danes
(tečaji in udeleženci).

---

## Enotna prijava (SSO)

SSO ni standardno podprt; vgrajene podpore za SAML, OIDC ali Microsoft Entra ID
ni. Uporabniki se prijavijo z e-poštnim naslovom in geslom, seja se ob
neaktivnosti samodejno zaključi, pravice se dodeljujejo po vlogah.

Enotno prijavo prek Microsoft Entra ID (SAML ali OIDC) izvedemo kot prilagoditev;
obseg in cena se določita s ponudbo.

---

## Nadzor in diagnostika

- **Partner Sync:** v vmesniku so partnerji, dodelitve in zgodovinske
  sinhronizacije; nabiralnik in odhodna pošta nimata ločenega zaslona. Diagnostika
  poteka prek tabel `integration_outbox`, `integration_inbox`, `integration_runs`,
  `integration_errors` in dnevnika `storage/logs/sync.log`.
- **ERP Sync:** **ERP nadzor** prikazuje čakalno vrsto, napake, izvajanja in
  omogoča ročni ponovni poskus.
- Sistemsko opozarjanje na zastoj integracije ni vgrajeno; priporočamo zunanji
  nadzor na obeh straneh.

---

## Varovanje osebnih podatkov

- Prenašajo se samo polja, potrebna za storitev (načelo najmanjšega obsega).
- Zdravstveni podatki, izvidi in diagnoze se ne prenašajo.
- EMŠO se prenaša pri zaposlenem, če je vpisan; obseg in podlaga se uredita s
  pogodbo o obdelavi osebnih podatkov.
- Povezava se prekine z deaktivacijo partnerja; neposlana sporočila se ob brisanju
  partnerja odstranijo.

---

## Znane omejitve

- Stranke se ne sinhronizirajo; potrebna je enaka davčna številka na obeh straneh.
- Podprte so tri storitve: usposabljanje, pregledi delovne opreme in EKO meritve.
- Ocene tveganj in požarna varnost nista vključeni v Partner Sync.
- Nadrejeni ni polje zaposlenega; določen je na organizacijski enoti.
- SSO ni standardno podprt; izvedljiv je kot prilagoditev.
- Vmesnik za nabiralnik in odhodno pošto še ni na voljo.

---

## Povezana dokumentacija

- [Sinhronizacija – pregled](sinhronizacija-pregled.md)
- [Partner Sync – sinhronizacija med namestitvami](sinhronizacija.md)
- [ERP – Sinhronizacija z Business Central](erp-sinhronizacija.md)
- [Zaposleni](zaposleni.md)
- [Usposabljanje](usposabljanje.md)
- [Medic Exchange](medic-exchange.md)
