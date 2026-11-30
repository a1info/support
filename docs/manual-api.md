# API in integracije

Optima Prevent se z drugimi sistemi povezuje prek namenskih vmesnikov. Splošnega
javnega API-ja (OpenAPI) za poljubne tretje sisteme ni; vsak tok je namenski in
se vklopi z dogovorjeno konfiguracijo.

## Pregled tokov

| Tok | Namen | Dokumentacija |
|---|---|---|
| **Partner Sync** | izmenjava matičnih podatkov in opravljenega dela med dvema namestitvama Optima Prevent | [Partner Sync](manual-sl/sinhronizacija.md) |
| **ERP Sync** | prenos ponudb in pogodb v Business Central ter vračanje statusa in reference računa | [ERP Sync](manual-sl/erp-sinhronizacija.md) |
| **Medic Exchange** | izmenjava napotnic in izvidov z izvajalcem medicine dela | [Medic Exchange](manual-sl/medic-exchange.md) |

Skupni pregled obeh vrst sinhronizacije: [Sinhronizacija – kako deluje](manual-sl/sinhronizacija-pregled.md).

## Tehnični pregled za IT

Avtentikacija, tehnične zahteve, pogostost in ponovitve, polja, ki se prenašajo,
povezava s kadrovskim sistemom, SSO in znane omejitve so zbrani na enem mestu:

**[Integracije – tehnični pregled](manual-sl/integracije-tehnicni-pregled.md)**

## Mobilna aplikacija

!!! warning "Mobilni REST API je umaknjen"
    Nekdanji javni mobilni API na poti `/api/mobile/v1` je bil odstranjen. Mobilna aplikacija Optima Prevent je zdaj PWA in uporablja isto sejo in poslovno logiko kot spletni vmesnik, zato ločen mobilni REST API ni potreben.

    Vsi mobilni endpointi iz prejšnjih različic – prijava, QR dostop, kontrole opreme, gasilni aparati, HRM in e-testi – **niso več na voljo**.

Namestite jo iz brskalnika in uporabite vmesnik `/mobile`. Glejte
[navodila za mobilno aplikacijo](manual-mobile-sl.md).

!!! note "Zakaj je API umaknjen?"
    PWA uporablja neposredno spletno aplikacijo in obstoječe seje, zato vzdrževanje ločenega mobilnega API-ja ni potrebno. S tem se zmanjša število vmesnikov, ki jih je treba vzdrževati in varovati.

## Druge integracije

Za povezavo s sistemom, ki ni naveden zgoraj (na primer kadrovski sistem), se
obrnite na podporo Optima Prevent. Povezava se izvede kot prilagoditev; obseg in
način sta opisana v [tehničnem pregledu](manual-sl/integracije-tehnicni-pregled.md#kadrovski-sistem-hris).
