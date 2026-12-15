# Vmesnik in prijava

<div class="op-video">
  <div class="op-video__label">Video vodnik</div>
  <div class="op-video__body">
    <strong>Optima Prevent – vmesnik</strong>
    <span>Prijava in osnovni uporabniški vmesnik aplikacije · 7:19</span>
  </div>
  <a class="md-button md-button--primary" href="https://www.youtube.com/watch?v=xWz5j94Ju-I" target="_blank" rel="noopener">Predvajaj video</a>
</div>

## Vmesnik sistema

Uporabniški vmesnik aplikacije Optima Prevent je **odziven (responsiven)** in se prilagaja različnim velikostim zaslonov, vključno z mobilnimi napravami in tablicami. Ker aplikacija prikazuje veliko količino podatkov hkrati – tabele, filtre, obrazce in grafe – je za **polno funkcionalnost priporočena minimalna ločljivost zaslona 1024 × 768 točk** ali več.

!!! tip "Odzivni vmesnik"
    Čeprav je aplikacija dostopna na mobilnih napravah, je za udobno vsakodnevno delo (vnos podatkov, pregledovanje seznamov, izpolnjevanje obrazcev) priporočena uporaba namiznega računalnika ali prenosnika z ločljivostjo vsaj **1024 × 768**.

!!! info "Mobilna aplikacija (PWA)"
    Za terensko delo uporabite namenski mobilni vmesnik na naslovu `/mobile`, ki ga lahko namestite kot PWA. Navodila za namestitev, QR/NFC delo in e-teste so v [priročniku za mobilno aplikacijo](../manual-mobile-sl.md).

---

## Prijava v sistem

### Dostop do aplikacije

Za dostop do aplikacije Optima Prevent v naslovno vrstico brskalnika vpišite **IP-naslov ali domensko ime strežnika**, na katerem je aplikacija nameščena. Ob prvem obisku vas sistem samodejno preusmeri na stran za prijavo.

Za mobilno aplikacijo uporabite naslov `https://<strežnik>/mobile` in ne korenske strani spletnega sistema. Podrobnosti so v [priročniku za mobilno aplikacijo](../manual-mobile-sl.md).

### Obrazec za prijavo

Na strani za prijavo izpolnite naslednji polji:

| Polje | Opis |
|---|---|
| **E-poštni naslov** | Vaše uporabniško ime v obliki e-poštnega naslova |
| **Geslo** | Vaše osebno geslo |

Po uspešni prijavi vas sistem preusmeri na **nadzorno ploščo (Dashboard)**, ki je prilagojena glede na vašo vlogo in tip uporabnika.

### Izbira jezika

Prijavna stran je privzeto v slovenščini. V zgornjem desnem kotu obrazca je izbirnik **SL / EN**:

- **SL** – slovenščina (privzeto),
- **EN** – angleščina.

Izbira se shrani v brskalniku in se uporabi ob naslednji prijavi. Če je uporabniku že shranjen jezik, se ob prijavi uporabi ta; če jezik izrecno spremeni na prijavnem obrazcu, se nova izbira shrani v njegov profil.

Enak izbirnik je na voljo tudi na prijavni strani portala za stranke.

!!! note "Angleški vmesnik"
    Angleški prevod pokriva prijavne strani, glavni meni in osnovne oznake vmesnika. Vsebina, ki jo vnesejo uporabniki (nazivi strank, opreme, besedila predlog), ostane v jeziku, v katerem je bila vnesena.

### Prijava z Microsoft 365 (SSO)

Če je v sistemskih nastavitvah omogočena prijava z Microsoft 365, je pod obrazcem gumb **Prijava z Microsoft 365**. Uporabnik se prijavi z obstoječim službenim računom Microsoft in v aplikacijo ne vnaša gesla.

Prijava z e-pošto in geslom ostane na voljo, zato je to rezervna pot, če Microsoft ni dosegljiv.

!!! note "Povezava računa"
    Uporabnik mora biti v aplikaciji povezan z računom Microsoft (polje **Microsoft Entra ID (object id)** v Sistem → Uporabniki). Nastavitve so opisane v [Sistemskih nastavitvah](sistemske-nastavitve.md#prijava-z-microsoft-365-sso).

### Vrnitev na nadzorno ploščo

Kadarkoli med delom v aplikaciji se na nadzorno ploščo vrnete s klikom na logotip **Optima Prevent** v zgornjem levem kotu zaslona.

### Ločeni prijavni naslovi

!!! note "Posebni prijavni URL-ji"
    Nekateri tipi uporabnikov imajo ločen prijavni naslov:

    - **Backend oziroma glavna aplikacija:** prijava poteka prek naslova `/login`
    - **Stranke (zunanji uporabniki):** prijava poteka prek naslova `/mod-cust`
    - **Uporabniki e-testa:** prijava poteka prek naslova `/mod-etest`
    - **Mobilna aplikacija (PWA):** vstopna stran je `/mobile`, e-test prijava pa `/mobile/etest/login`
    - **Portal za medicino dela:** prijava poteka prek naslova `/mod-medic`

    Standardni interni uporabniki se prijavljajo prek glavnega prijavnega naslova. Pregled vseh vstopnih točk in njihovega namena je v poglavju [Dostopi do sistema](dostopi-do-sistema.md).

---

## Nadzorna plošča (Dashboard)

Po prijavi se prikaže **nadzorna plošča**, ki je osrednja vstopna točka v aplikacijo. Vsebina nadzorne plošče je prilagojena glede na **tip in vlogo prijavljenega uporabnika** – različni uporabniki vidijo različne pripomočke, statistike in bližnjice do modulov, ki so relevantni za njihovo delo.

Nadzorna plošča lahko vsebuje:

- preglede prihajajočih rokov in opominov,
- statistične povzetke modulov (zaposleni, oprema, pregledi, usposabljanja),
- bližnjice do pogosto uporabljenih funkcij,
- sistemska obvestila in opozorila.

### AI dnevni povzetek

Ko je AI omogočen, se na vrhu nadzorne plošče prikaže kartica **AI dnevni povzetek** s kratkim povzetkom in do tremi prednostnimi nalogami. Povzetek se pripravi iz vaših zapadlih nalog, odobritev in neprebranih obvestil; gumb **Osveži** ga obnovi.

Podrobnosti: [AI funkcije](ai-funkcije.md).

---

## Odjava

Za odjavo iz sistema kliknite **meni profila** v zgornjem desnem kotu zaslona (prikazuje vaše ime ali ikono uporabnika) in izberite možnost **Odjava**.

!!! warning "Samodejni potek seje"
    Seja se samodejno zaključi po določenem obdobju neaktivnosti. Ob naslednjem dostopu do aplikacije boste morali vnesti svoje prijavne podatke znova. Priporočamo, da se po končanem delu vedno odjavite ročno, zlasti na skupnih ali javnih računalnikih.
