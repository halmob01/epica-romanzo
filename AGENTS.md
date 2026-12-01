# Istruzioni per gli agenti

## Riuso rapido: cosa c'è in questa repository

Motore narrativo a scene, prospettive e scelte interpretative.

**Da recuperare o valutare:** `engine.js` (E01–E03): validazione, transizioni, replay e riepilogo; `epica-app.js` (E04–E06): pannelli prospettici, prologo, esiti; `epica-map.js` (E07–E08): scene SVG e primitive; `storie.js` (E09): schema dei contenuti.

**Da non copiare / limiti:** Non usare come motore gestionale: mancano ordini ricorrenti e tick. Separare dati di storia/letteratura, renderer e core; non trasferire legacy come runtime.

**Inventario completo:** [docs/COMPONENTI-RIUTILIZZABILI.md](docs/COMPONENTI-RIUTILIZZABILI.md). Gli ID rimandano alle voci con percorsi, API, dipendenze, applicazioni e priorità. Leggere il sorgente e i test al commit scelto prima di importare; questo indice è autosufficiente e non richiede altri cataloghi.

## Controllo di riuso prima dell'implementazione

Prima di un nuovo gioco, di un cambio di motore o di una funzionalità riutilizzabile, leggere [l'inventario locale](docs/COMPONENTI-RIUTILIZZABILI.md). Consultare il sorgente e i test dei candidati, non solo il nome della repository o il README. Registrare in `docs/DECISIONE-RIUSO.md` o in un ADR equivalente: requisiti e ciclo utente, repo/percorso/commit dei candidati, comportamento da preservare, lacune, licenze, decisione motivata (riuso/adattamento/estensione/nuovo), prove e limiti. Non inserire riferimenti privati o dati riservati in documenti pubblici.

Per giochi gestionali, confrontare [Mappa del Feudo](https://github.com/halmob01/sito-feudo) come riferimento di game design e [il kit Laika](https://github.com/halmob01/laika/blob/main/docs/CREARE-UN-GIOCO.md) come candidato infrastrutturale. Un motore narrativo a scene non sostituisce un ciclo gestionale ricorrente. Per un seguito, verificare parità delle meccaniche e un prototipo verticale prima di estendere i contenuti. Test di correttezza, numero di percorsi o bot non sostituiscono il collaudo con utenti. Le regole locali e le decisioni approvate restano vincolanti; questo controllo non autorizza modifiche al gioco o al canone.
