# Optima Prevent — Portal dokumentacije in podpore

<div class="op-hero">
  <h2>EHS, HRM in poslovanje na enem mestu</h2>
  <p>Optima Prevent povezuje VZD, požarno varnost, varstvo okolja, kadrovske evidence in poslovne procese. Podpira spletno in mobilno delo, portale za stranke in zdravnike ter integracije z ERP in drugimi sistemi.</p>
  <div class="op-cta">
    <a class="md-button" href="#podpora">Potrebujem podporo</a>
    <a class="md-button md-button--primary" href="manual-sl/prijava/">Spletni priročnik</a>
    <a class="md-button" href="manual-sl/ai-funkcije.md">AI funkcije</a>
    <a class="md-button" href="manual-mobile-sl/">Mobilna aplikacija (PWA)</a>
    <a class="md-button" href="manual-api/">API in integracije</a>
  </div>
</div>

<div class="op-video">
  <div class="op-video__label">Video vodnik</div>
  <div class="op-video__body">
    <strong>Optima Prevent – koncept</strong>
    <span>Kratek pregled koncepta in glavnih področij sistema · 3:31</span>
  </div>
  <a class="md-button md-button--primary" href="https://www.youtube.com/watch?v=BakNLnqJTvk" target="_blank" rel="noopener">Predvajaj video</a>
</div>

## Kaj je Optima Prevent

Optima Prevent je celovit sistem za EHS in HRM, ki je posebej prilagojen slovenski zakonodaji in mednarodnim standardom. Namenjen je organizacijam in strokovnim službam, ki se ukvarjajo z varnostjo in zdravjem pri delu (VZD), požarno varnostjo (PV), upravljanjem kadrov (HR) in varstvom okolja.

Sistem je od začetka zasnovan prav za področje varnosti in zdravja pri delu – ni predelava obstoječe aplikacije, ampak rešitev, zgrajena od temeljev. Danes je celovit VZD ekosistem, ki logično povezuje zaposlene, delovno opremo, poslovne enote, meritve delovnega okolja, zdravniške preglede, ocene tveganja, požarno varnost, HRM, CRM in ERP, dokumentni tok ter analitiko. Na trgu je več kot deset let in se aktivno razvija; zadnji večji dodatek je integracija umetne inteligence v aplikacijo. Tehnološko je spletna večuporabniška aplikacija, zgrajena po vzorcu MVC, s podporo bazama PostgreSQL in Oracle.

Sistem omogoča celovito in enostavno vodenje procesov ter popoln nadzor nad kompleksnimi zahtevami zakonodaje na področju varnosti in zdravja pri delu. Z Optima Prevent lahko vaša organizacija:

- Digitalizira vodenje evidenc in dokumentacije.
- Optimizira procese usposabljanja in upravljanja kadrov.
- Avtomatizira opominjanje na potek veljavnosti dokumentov.
- Zagotovi skladnost z zakonodajo in standardi.
- Izboljša dostopnost informacij in analitike.
- Poenostavi komunikacijo med deležniki.
- Poveže spletno in mobilno delo, portale ter zunanje sisteme.
- Podpira dokumentni tok, obveščanje in poslovne procese.
- Vključuje neobveznega AI pomočnika za povzetke, branje nalepk, pogovor z dokumenti in odgovore o zakonodaji.

Dokumentacija pokriva spletni sistem, mobilno aplikacijo (PWA), portale za stranke in zdravnike, dokumentni tok, CRM/ERP ter API in integracije. Navodila za vsakodnevno delo, administracijo in povezane sisteme so zbrana na enem mestu.

## AI v Optimi

AI je vgrajen v vsakodnevno delo in ga lahko skrbnik vklopi ali izklopi v sistemskih nastavitvah. Uporablja vašega ponudnika in vaš API ključ, ločena modela pa sta predvidena za besedilo in slike.

<div class="op-grid">
  <div class="op-card">
    <h3><a href="manual-sl/ai-funkcije.md">AI pomočnik</a></h3>
    <p>Dnevni povzetek, predlogi besedil in odgovori o trenutnem zapisu ali aplikaciji.</p>
  </div>
  <div class="op-card">
    <h3><a href="manual-sl/ai-funkcije.md">Pogovor z dokumenti</a></h3>
    <p>Naložite PDF, DOCX ali TXT in vprašajte po vsebini; odgovori citirajo stran.</p>
  </div>
  <div class="op-card">
    <h3><a href="manual-sl/ai-funkcije.md">Zakonodaja</a></h3>
    <p>Kratek AI odgovor o slovenskem predpisu ali postopku z jasno oznako, da ni uradni vir.</p>
  </div>
  <div class="op-card">
    <h3><a href="manual-mobile-sl/">Branje nalepk</a></h3>
    <p>Fotografirajte nalepko, tipsko ploščico ali pregledni list. AI predlaga podatke za potrditev in po tipski ploščici poišče, ali je predmet že v evidenci.</p>
  </div>
</div>

[Preglejte celotne AI funkcije](manual-sl/ai-funkcije.md){ .md-button .md-button--primary }

## Arhitektura sistema

Optima Prevent temelji na moderni, večplastni arhitekturi, ki zagotavlja visoko raven prilagodljivosti za organizacije vseh velikosti in dejavnosti.

### Ključne tehnične značilnosti

- **Modularna zasnova**: Sistem je sestavljen iz medsebojno povezanih modulov, ki se lahko uporabljajo samostojno ali kot celota.
- **EAV model** (Entity-Attribute-Value): Omogoča dodajanje atributov po meri in zagotavlja fleksibilnost pri vnosu in prikazu podatkov.
- **Klient/strežniška arhitektura**: Transakcijska SQL komunikacija z vgrajenim nadzorom sočasnosti (Optimistic Locking) omogoča sočasen dostop vseh uporabnikov brez tveganja izgube ali prepisovanja podatkov pri sočasnem delu več uporabnikov.
- **Varnost**: Vsi sloji dostopa do podatkov so šifrirani (SQL baza, datotečni sistem, omrežni prenos preko SSL/VPN). Samodejno digitalno podpisovanje PDF z osebnim certifikatom v datoteki `.p12` (običajno SIGENCA).
- **GDPR skladnost**: Obravnava osebnih podatkov je v skladu z uredbo GDPR. Sledenje spremembam (Audit log) omogoča pregledno zgodovino urejanja zapisov.
- **Odziven vmesnik**: Prilagojen za uporabo na različnih napravah, od računalnikov do tablic.
- **Dvojezični vmesnik**: slovenski in angleški prijavni zaslon ter meni z izbiro jezika ob prijavi.

## Moduli sistema

Sistem Optima Prevent pokriva naslednja področja. Kliknite naslov kartice ali povezave za odpiranje navodil.

<div class="op-grid">
  <div class="op-card">
    <h3><a href="manual-sl/zaposleni/">Zaposleni in usposabljanja</a></h3>
    <p>Kadrovske evidence, usposabljanja, preverjanja znanja in potrdila.</p>
    <ul>
      <li><a href="manual-sl/usposabljanje/">Usposabljanje in e-testi</a></li>
    </ul>
  </div>
  <div class="op-card">
    <h3><a href="manual-sl/hrm/">HRM</a></h3>
    <p>Dopusti, delovni čas, kadrovski razpisi in baza kandidatov.</p>
  </div>
  <div class="op-card">
    <h3><a href="manual-sl/delovna-oprema/">Delovna oprema in evidence</a></h3>
    <p>Oprema, periodični pregledi, QR dostop in dodatne evidence.</p>
    <ul>
      <li><a href="manual-sl/delovna-oprema-statusi/">Statusi in poročila</a></li>
      <li><a href="manual-sl/evidence/">Evidence</a></li>
    </ul>
  </div>
  <div class="op-card">
    <h3><a href="manual-sl/ocene-tveganj/">Ocene tveganj</a></h3>
    <p>TDM, matrike tveganj, ukrepi ter ocene telesnih in kemičnih obremenitev.</p>
    <ul>
      <li><a href="manual-sl/rassl/">Ocene telesnih obremenitev (RASSL)</a></li>
      <li><a href="manual-sl/rassc/">Ocene kemičnih snovi (RASSC)</a></li>
    </ul>
  </div>
  <div class="op-card">
    <h3><a href="manual-sl/vzd-eko-meritve/">VZD/EKO meritve</a></h3>
    <p>Meritve delovnega okolja, hrupa, električne varnosti in strelovodov.</p>
  </div>
  <div class="op-card">
    <h3><a href="manual-sl/pozarna-varnost/">Požarna varnost</a></h3>
    <p>Evidence, gasilna oprema, hidranti in vaje evakuacije.</p>
  </div>
  <div class="op-card">
    <h3><a href="manual-sl/crm/">CRM in ERP</a></h3>
    <p>Naloge, kampanje, ponudbe, pogodbe in sinhronizacija z Business Central.</p>
    <ul>
      <li><a href="manual-sl/erp/">ERP in finance</a></li>
      <li><a href="manual-sl/erp-sinhronizacija/">ERP sinhronizacija</a></li>
    </ul>
  </div>
  <div class="op-card">
    <h3><a href="manual-sl/dokumentni-tok/">Dokumenti in obveščanje</a></h3>
    <p>Potrjevanje, izdani dokumenti in periodično obveščanje.</p>
    <ul>
      <li><a href="manual-sl/izdani-dokumenti/">Izdani dokumenti</a></li>
      <li><a href="manual-sl/sistem-obvescanja/">Sistem obveščanja</a></li>
    </ul>
  </div>
  <div class="op-card">
    <h3><a href="manual-sl/portal-za-stranke/">Portali in mobilna aplikacija</a></h3>
    <p>Portal za stranke in zdravnike, izmenjava napotnic ter mobilno delo.</p>
    <ul>
      <li><a href="manual-sl/portal-za-zdravnike/">Portal za zdravnike</a></li>
      <li><a href="manual-sl/medic-exchange/">Medic Exchange</a></li>
      <li><a href="manual-mobile-sl/">Mobilna aplikacija (PWA)</a></li>
    </ul>
  </div>
  <div class="op-card">
    <h3><a href="manual-sl/analitika/">Analitika in poročila</a></h3>
    <p>Koledar periodike, realizacija in poročila po dejavnosti.</p>
  </div>
  <div class="op-card">
    <h3><a href="manual-api/">Integracije</a></h3>
    <p>API, sinhronizacija med namestitvami in tehnični pregled integracij.</p>
    <ul>
      <li><a href="manual-sl/sinhronizacija/">Sinhronizacija med namestitvami</a></li>
      <li><a href="manual-sl/integracije-tehnicni-pregled/">Tehnični pregled</a></li>
    </ul>
  </div>
  <div class="op-card">
    <h3><a href="manual-sl/uporabniki/">Administracija</a></h3>
    <p>Uporabniki, pravice, sistemske nastavitve in predloge.</p>
    <ul>
      <li><a href="manual-sl/sistemske-nastavitve/">Sistemske nastavitve</a></li>
      <li><a href="manual-sl/urejanje-podlog/">Urejanje predlog</a></li>
      <li><a href="manual-sl/variables-sl/">Legenda spremenljivk</a></li>
    </ul>
  </div>
</div>

## Začetek uporabe

Za začetek uporabe sistema Optima Prevent potrebujete:

1. **Dostop do sistema**: Pridobite uporabniško ime in geslo od vašega administratorja.
2. **Prijava v sistem**: Obiščite URL naslov vaše instance sistema in se prijavite.
3. **Osnovne nastavitve**: Nastavite osnovne parametre za vašo organizacijo.
4. **Vnos podatkov**: Začnite z vnosom osnovnih podatkov (zaposleni, oprema, lokacije).

Po začetni nastavitvi bo sistem pripravljen za redno uporabo. Za optimalne rezultate priporočamo, da začnete z najpogosteje uporabljenimi moduli in postopoma dodajate ostale funkcionalnosti.

### Dostop za uporabnike strank

Optima Prevent omogoča tudi dostop za uporabnike strank, ki lahko pregledujejo in po potrebi urejajo podatke svoje organizacije. To zagotavlja večjo transparentnost in sodelovanje med ponudniki storitev VZD/PV in njihovimi strankami. Uporabniki strank dostopajo do sistema preko posebnega URL naslova in imajo prilagojen vmesnik, ki prikazuje samo podatke njihove organizacije.

Za zdravnike je na voljo tudi [portal za zdravnike](manual-sl/portal-za-zdravnike.md) z izmenjavo napotnic in izvidov. Podrobnosti so v poglavjih [Portal za stranke](manual-sl/portal-za-stranke.md) in [Medic Exchange](manual-sl/medic-exchange.md).

## Podpora

### Prijava napak in predlogov

<div class="op-grid" id="podpora">
  <div class="op-card">
    <h3>Prijava napake</h3>
    <p>Opazili ste težavo ali napako v delovanju?</p>
    <p><a class="md-button md-button--primary" href="https://github.com/a1info/support/issues/new?template=bug_report.yml">Odpri prijavo napake</a></p>
    <p class="op-muted">Za hitrejšo obravnavo priložite korake za ponovitev, posnetek zaslona in verzijo sistema.<br><em>Potrebujete GitHub račun. Če ga nimate, pišite na <a href="mailto:svetovanje@optima-prevent.eu">svetovanje@optima-prevent.eu</a>.</em></p>
  </div>
  <div class="op-card">
    <h3>Predlog funkcionalnosti</h3>
    <p>Manjka vam funkcija ali izboljšava?</p>
    <p><a class="md-button md-button--primary" href="https://github.com/a1info/support/issues/new?template=feature_request.yml">Predlagaj funkcijo</a></p>
    <p class="op-muted">Navedite poslovni primer, pričakovano vedenje in prednost.<br><em>Potrebujete GitHub račun.</em></p>
  </div>
  <div class="op-card">
    <h3>Uradni priročniki</h3>
    <p>Odgovori na najpogostejša vprašanja in uradna navodila za module.</p>
    <ul>
      <li><a href="manual-sl/prijava/">Spletni priročnik</a></li>
      <li><a href="manual-mobile-sl/">Mobilna aplikacija (PWA)</a></li>
      <li><a href="manual-api/">API in integracije</a></li>
      <li><a href="faq-sl/">FAQ in reševanje težav</a></li>
      <li>Kontakt za podporo: <a href="mailto:svetovanje@optima-prevent.eu">svetovanje@optima-prevent.eu</a></li>
    </ul>
  </div>
</div>

## Kontakt

<div class="op-grid">
  <div class="op-card">
    <h3>A1 Informatika d.o.o.</h3>
    <p class="op-muted">Slovenija</p>
    <p>E-pošta: <a href="mailto:svetovanje@optima-prevent.eu">svetovanje@optima-prevent.eu</a><br>
    Splet: <a href="https://optima-prevent.eu">optima-prevent.eu</a></p>
  </div>
  <div class="op-card">
    <h3>GitHub</h3>
    <p><a href="https://github.com/a1info/support">Repozitorij podpore</a></p>
    <p><strong>Podpora</strong>: <a href="https://github.com/a1info/support/issues/new?template=bug_report.yml">Prijava napake</a><br>
    <strong>Razvoj</strong>: <a href="https://github.com/a1info/support/issues/new?template=feature_request.yml">Predlog funkcije</a></p>
  </div>
</div>

<hr>
<p class="op-muted" style="text-align:center">
 © 2026 A1 Informatika d.o.o. · Optima Prevent v5.4 · Blagovna znamka registrirana v Avtorski agenciji RS (030/19)
</p>