# Dostopi do sistema

Optima Prevent ima več vstopnih točk za različne uporabnike. Vsak tip uporabnika potrebuje drugačno predstavitev in drugačen nabor podatkov, hkrati pa vsi dostopajo do istih podatkov. V backendu je vidno popolno stanje in celotna slika, posameznemu uporabniku pa se prikaz in pravice do ogleda oziroma urejanja določijo v backendu (Sistem → Uporabniki).

| Vstopna točka | Naslov | Namen |
|---|---|---|
| **Backend / glavna aplikacija** | `/login` | Skrbniki in operaterji; celotna slika, moduli, evidence in administracija. |
| **Portal za stranke** | `/mod-cust` | Vpogled strank v podatke, evidence in potrjene dokumente. |
| **Portal za oddaljeno usposabljanje** | `/mod-etest` | Udeleženci rešujejo e-teste. |
| **Mobilna aplikacija (PWA)** | `/mobile` | Delo na terenu; prijava z enakimi podatki kot v backendu. |
| **Portal za medicino dela** | `/mod-medic` | Zdravniki pregledujejo napotnice, vnašajo izvide in urejajo termine pregledov. |

## Backend oziroma glavna aplikacija

Glavni vhod je backend oziroma glavna aplikacija na naslovu `/login`, kjer delajo skrbniki in operaterji. V backendu je vidno popolno stanje sistema in celotna slika podatkov.

## Portal za stranke

Portal za stranke je na naslovu `/mod-cust`. Stranka v njem vidi podatke, evidence in potrjene dokumente, ki so ji dostopni glede na pravice, dodeljene v backendu.

## Portal za oddaljeno usposabljanje

Portal za oddaljeno usposabljanje je na naslovu `/mod-etest`, kjer udeleženci rešujejo e-teste.

## Mobilna aplikacija (PWA)

Mobilna aplikacija je na naslovu `/mobile`. Narejena je kot PWA in namenjena predvsem delu na terenu; uporabnik se prijavi z enakimi podatki kot v backendu. Vstopna stran ponuja prijavo za inšpektorje oziroma administratorje, dostop do e-testa za zaposlene in kartico **HRM prisotnost** za prijavo prisotnosti z QR kodo ali NFC značko.

## Portal za medicino dela

Portal za medicino dela je na naslovu `/mod-medic` in je namenjen zdravnikom. Zdravnik vidi ali izpolnjuje rezultate napotnic ter si lahko ogleda in ureja termine pregledov, medtem ko so v backendu vidni vsi podatki in celotna slika.

## Povezava z uporabniki in pravicami

Za vsak tip uporabnika se v backendu v nastavitvah **Uporabniki** določi, kaj vidi in kaj lahko ureja. Podrobnosti so opisane v poglavju [Uporabniki in pravice](uporabniki.md).
