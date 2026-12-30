# P2000 Live website

Een statische Nederlandstalige P2000-meldingenwebsite.

## Gratis online zetten met GitHub Pages

1. Maak gratis een account op https://github.com/
2. Maak een nieuwe **Public** repository, bijvoorbeeld `p2000-live`.
3. Upload `index.html` naar de hoofdmap van de repository.
4. Open **Settings → Pages**.
5. Kies bij **Build and deployment** voor **Deploy from a branch**.
6. Kies branch `main` en map `/ (root)`, en klik **Save**.
7. Na enkele minuten staat de website op `https://JOUWGEBRUIKERSNAAM.github.io/p2000-live/`.

GitHub Pages is gratis voor publieke repositories. De broncode van de website is dan openbaar.

## Live gegevens

De website haalt meldingen op via de openbare P2000.network API:
https://p2000.network/api/p2000-messages?per_page=100

De pagina ververst automatisch elke 60 seconden. De API is extern; beschikbaarheid, inhoud en gebruikslimieten worden door de aanbieder bepaald. Als de API browserverzoeken (CORS) niet toestaat of tijdelijk offline is, worden de meldingen niet getoond.

Bron en documentatie: https://p2000.network/docs/api

## Belangrijk

P2000-gegevens kunnen onvolledig zijn of wijzigen en zijn geen officiële bevestiging van een incident. Dit is geen vervanging voor 112.
