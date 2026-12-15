# Uporabniki

<div class="op-video">
  <div class="op-video__label">Video vodnik</div>
  <div class="op-video__body">
    <strong>Optima Prevent – uporabniki</strong>
    <span>Uporabniki, skupine in pravice · 2:16</span>
  </div>
  <a class="md-button md-button--primary" href="https://www.youtube.com/watch?v=xcGrFpBlvc4" target="_blank" rel="noopener">Predvajaj video</a>
</div>

Sistem loči med **sistemskimi uporabniki** (zaposleni matične družbe) in **uporabniki strank** (zunanje stranke z dostopom do B2B portala). Oba tipa sta popolnoma neodvisna in imata ločene prijavne strani ter nabore pravic.

Za ustvarjanje uporabnikov strank, portalne pravice in prijavo v B2B portal glejte poglavje [Portal za stranke](portal-za-stranke.md).

---

## Sistemski uporabniki

**Dostop:** Sistem → Nastavitve → Uporabniki

Sistemski uporabniki se delijo v vnaprej določene skupine, poleg tega pa lahko ustvarite lastne skupino z natančno določenimi pravicami. Vsaka skupina (vloga) določa, do katerih modulov in funkcij ima uporabnik dostop.

### Pregled skupin in njihovih pravic

| Skupina | Pravice |
|---------|---------|
| **Uporabnik** | Dostop do lastnih in skupinskih podatkov. Nima pravic nad sistemskimi nastavitvami. |
| **Operater** | Vpogled v vse podatke; možnost dela v imenu drugih uporabnikov. Nima pravic nad sistemskimi nastavitvami. |
| **Administrator** | Polne pravice pregleda in urejanja vseh podatkov ter sistemskih nastavitev. |
| **Superadmin** | Vse pravice administratorja, poleg tega možnost nadgradnje sistema in povratka na starejše različice. |

!!! info "Privzete skupine"
    Privzetih skupin (uporabnik, operater, administrator, superadmin) **ni mogoče izbrisati**, lahko pa jim kadar koli spremenite dodeljena dovoljenja.

---

### Urejanje skupin (vlog)

1. V glavnem seznamu uporabnikov kliknite gumb **Uredi skupine** (ikona ključavnice).
2. Za vsako skupino določite:
   - **Ime** skupine,
   - **Dovoljenja** – izberite s seznama razpoložljivih dovoljenj.
3. Shranite spremembe.

!!! tip "Ustvarjanje lastnih skupin"
    Za specifične potrebe (npr. skupina »Varnostni inženir« z dostopom samo do ocen tveganj) ustvarite novo skupino in ji dodelite natančno ta dovoljenja, ki jih potrebujete.

---

### Dodajanje in urejanje uporabnika

Nov uporabnik se doda s klikom na gumb **Dodaj** (+) v seznamu sistemskih uporabnikov. Obrazec za urejanje vsebuje naslednja polja:

| Polje | Obvezno | Opis |
|-------|---------|------|
| **E-pošta** | ✅ | Uporabniško ime za prijavo. Mora biti edinstveno. **Po prvi shranitvi ga ni mogoče spremeniti.** |
| **Geslo** | ✅ (novi) | Za novega uporabnika obvezno. Pri obstoječem pustite prazno, da geslo ostane nespremenjeno. |
| **Potrditev gesla** | ✅ (novi) | Ponovni vpis gesla za preverjanje. |
| **Skupina (vloga)** | ✅ | Določa pravice uporabnika v sistemu. |
| **Ime in priimek** | — | Polno ime, ki se prikazuje v sistemu in poročilih. |
| **Strokovni naziv** | — | Neobvezno (npr. mag., inž., dr.). Prikazuje se v podpisu poročil. |
| **Aktivno** | — | Če potrditveno polje ni označeno, se uporabnik **ne more prijaviti**. |
| **Microsoft Entra ID (object id)** | — | Poveže uporabnika z računom Microsoft za prijavo prek SSO. Prazno pomeni prijavo z geslom. Glej [Prijava z Microsoft 365 (SSO)](sistemske-nastavitve.md#prijava-z-microsoft-365-sso). |
| **Povezava z zaposlenim (HRM)** | — | Poveže račun s HR profilom zaposlenega. Glej razdelek [HRM integracija](#povezava-uporabnikov-z-zaposlenimi-hrm-integracija). |
| **Podpis** | — | Naložite sliko podpisa (prikazuje se v izpisanih poročilih). |
| **Zadana stranka** | — | Stranka, ki se ob prijavi samodejno nastavi kot aktivna. |
| **Poslovna enota** | — | Poslovna enota matične družbe, ki ji uporabnik pripada. |
| **Dodeljene stranke** | 🔒 samo za ogled | Seznam strank, dodeljenih temu uporabniku kot skrbniku (ne urejate tukaj). |

!!! info "Osebni koledar"
    Ob ustvaritvi uporabnika sistem samodejno ustvari njegov **osebni koledar** (ime uporabnika) in ga nastavi kot lastnika. Koledar je viden v **CRM → Koledarji**, kjer ga lahko uporabnik deli z drugimi uporabniki ali skupinami.

!!! warning "E-pošta kot uporabniško ime"
    E-poštni naslov je hkrati uporabniško ime za prijavo. Po prvi shranitvi ga **ni mogoče spremeniti** – v primeru napake morate ustvariti novega uporabnika.

---

### Arhiviranje in brisanje uporabnika

**Arhiviraj** (priporočeno):

- uporabniku se onemogoči prijava, prekinejo se aktivne seje in žetoni,
- naloge, koledarji in zgodovina ostanejo nespremenjeni,
- uporabnika lahko kadar koli **obnovite**; obnovitev ga ponovno aktivira.

**Izbriši trajno**:

- sistem pred brisanjem preveri, ali je uporabnik povezan z zapisi;
- če je, je treba izbrati **novega izvajalca** – nanj se prenesejo naloge in drugi zapisi;
- osebni koledarji izbrisanega uporabnika se **izbrišejo** skupaj z dovoljenji; naloge, ki so bile v njih, ostanejo pri novem izvajalcu brez koledarja;
- izbrišejo se še seje, žetoni, vloge in shranjena slika podpisa.

!!! danger "Arhivirajte namesto brisanja"
    Arhiviranje ohrani revizijsko sled in omogoča obnovitev. Trajno brisanje je namenjeno testnim ali napačno ustvarjenim računom.

---

## Povezava uporabnikov z zaposlenimi (HRM integracija)

Sistem omogoča samodejno povezavo uporabniškega računa s profilom zaposlenega v modulu HR. Povezava prinaša naslednje prednosti:

- Enotno upravljanje podatkov (ime, priimek, e-pošta, aktivnost).
- Sinhronizacija sprememb iz uporabniškega računa v HR profil.
- Dostop do HR funkcij (evidentiranje prisotnosti, dopusti) za ta račun.

Obstajata dva načina vzpostavitve povezave:

### Način 1 – Povezava z obstoječim zaposlenim

Pri urejanju uporabnika izberite zaposlenega iz spustnega seznama v razdelku **Povezava z zaposlenim v HR**.

!!! note "Kateri zaposleni se prikažejo?"
    Prikazujejo se samo zaposleni **lastniške stranke** (matične družbe), ki še **niso** bili povezani z nobenim uporabniškim računom.

Po shranitvi se zgodi naslednje:

- Zaposlenemu se nastavi vrednost `user_id`.
- Vsa nadaljnja posodabljanja uporabnika (ime, e-pošta, aktivnost) se samodejno prenesejo na HR profil.

### Način 2 – Samodejno ustvarjanje HR profila

Če pri shranjevanju novega uporabnika **ne izberete** obstoječega zaposlenega, sistem samodejno ustvari osnovni HR profil:

| Polje HR profila | Vrednost |
|-----------------|---------|
| Ime | Razčlenjeno iz polnega imena uporabnika |
| Priimek | Razčlenjeno iz polnega imena uporabnika |
| E-pošta | Prenesena iz uporabniškega računa |
| Lokacija | Dodeljena glavni lokaciji (sedežu) lastniške stranke |

!!! tip "Preverjanje povezave"
    Ko je uporabnik že povezan z zaposlenim, je polje za izbiro zaklenjeno. Vse nadaljnje spremembe (ime, e-pošta, aktivnost) se samodejno prenesejo v HR profil.

---

## Uporabniki strank

Uporabniki strank so namenjeni izključno dostopu do **B2B portala**. Niso del seznama sistemskih uporabnikov, nimajo internih vlog in nimajo dostopa do administrativnega dela aplikacije.

Na tej strani zadošča naslednje pravilo:

- **sistemski uporabniki** = interni računi, skupine, dovoljenja, HRM povezave,
- **uporabniki strank** = zunanji portalni računi za posamezno stranko.

Za ustvarjanje portalnih računov, dodeljevanje modulnih pravic, prijavni naslov `/mod-cust` in prikaz po prijavi uporabite poglavje [Portal za stranke](portal-za-stranke.md).

---

## Dovoljenja (Permissions)

Sistem uporablja podroben sistem dovoljenj, ki se dodeljujejo prek skupin (vlog). Dovoljenja določajo, kateri moduli in funkcije so dostopni posameznemu uporabniku.

### Predefinirana dovoljenja modulov

| Dovoljenje | Opis |
|-----------|------|
| `view_educourse` | Ogled usposabljanj in tečajev |
| `view_measure` | Ogled meritev |
| `view_custemployee` | Ogled zaposlenih strank |
| `view_mdeviceobj` | Ogled delovne opreme |
| `view_vpp` | Ogled požarne varnosti |
| `view_rass` | Ogled ocen tveganj |
| `view_rassl` | Ogled ocen tveganj TDM |
| `view_sdev` | Ogled tehnične varnosti (naprave) |
| `view_erp_finance` | Ogled modula Finance – dokumenti, projekti in naloge |
| `manage_erp_finance` | Upravljanje statusa financ (Odprto / Narejeno / Preklicano) |

!!! note "Pravice za Finance"
    Dovoljenji `view_erp_finance` in `manage_erp_finance` nista del privzetih pravic uporabnika in operaterja; privzeto ju imata **admin** in **superadmin**. Dodelite ju posebni finančni vlogi ali uporabnikom, ki vodijo finančno obdelavo.

!!! info "Kombiniranje dovoljenj"
    Administrator lahko v nastavitvah skupin poljubno kombinira dovoljenja ali doda nova, če jih sistem podpira. S tem je mogoče natančno prilagoditi dostop za vsako vlogo v organizaciji.

---

## Brisanje uporabnika

Postopek arhiviranja in trajnega brisanja je opisan v razdelku **Arhiviranje in brisanje uporabnika** zgoraj.
