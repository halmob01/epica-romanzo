# Inventario dei componenti riutilizzabili — Epica e romanzo

Analisi 2026-12-01 del ramo main (istantanea di origine del ramo della PR). Richiesta del docente: inventario di riuso trasversale. Solo documentazione, nessuna modifica a runtime, deploy o dati.

Motore narrativo nato dalla rifattorizzazione del template Feudo. È adatto a episodi, prospettive e scelte interpretative, non a gestionali ricorsivi. La documentazione storica può essere arretrata: inventario riferito al codice su main, non allo stato della vecchia PR base-feudo.

## Legenda

P = portabile dopo verifica; E = estrarre/adattare; D = riferimento progettuale o dati; X = non riutilizzare l'implementazione. A = prioritario, B = utile, C = solo se necessario. I riferimenti sono ai sorgenti presenti o, quando dichiarato, alla documentazione; non equivalgono a test eseguiti.

## Componenti

| ID | Sorgente | API/elementi | Funzione | Applicazione | Valutazione e vincoli |
|---|---|---|---|---|---|
| E01 | [engine.js](../engine.js) | validateStory, validateEffects | Verifica struttura delle storie, tipi, ID e delta | Authoring di narrazioni interattive | P/A: formato proprietario, indicatori 0–100; usare Laika se servono turni o rami complessi |
| E02 | [engine.js](../engine.js) | newSession, select, advance, changeValues | Transizioni pure, scene narrative/decisioni/riflessioni, feedback, delta effettivi | Racconto a scelte e caso controfattuale | P/A: non contiene ordini, budget ricorrente o tick; nessun DOM |
| E03 | [engine.js](../engine.js) | restore, recap | Ricostruzione sessione e riepilogo delle decisioni | Persistenza verificabile e restituzione finale | P/B: schema versione e ID; non sicurezza antifrode |
| E04 | [epica-app.js](../epica-app.js) | rolePanel, panelsFor, renderReflection | Pannelli prospettici e confronto dei punti di vista | Letteratura, storia, educazione civica | E/A: storie, engine e DOM; cambiare prospettiva non è cambiare stato simulato |
| E05 | [epica-app.js](../epica-app.js) | showLanding, begin, resume, renderPrologue, setProgress | Selezione percorso, card introduttive e progressione | Shell narrativa breve e tutorial | E/B: dipendenze DOM e chiavi locali; evitare prologo lungo |
| E06 | [epica-app.js](../epica-app.js) | renderDecision, renderOutcome, renderEnd, remember, back | Feedback immediato, cronologia e navigazione | Percorsi riflessivi, discussione di esiti | E/B: distinguere undo da seconda decisione; testare ripresa |
| E07 | [epica-map.js](../epica-map.js) | markup, wallArt, cityItaca, modernScene | SVG in base a storia, ruolo e valori; scene Troia/Itaca/contemporanee | Regia narrativa per letteratura | E/B: estrarre simboli, separare coordinate e significato, licenze |
| E08 | [epica-map.js](../epica-map.js) | figure, house, sack, shield, woman, modernPerson | Primitivi grafici e personaggi | Kit iconografico essenziale | E/B: confrontare bottega Laika, evitare duplicazione; non confondere stili/epoche |
| E09 | [storie.js](../storie.js) | STORIES | Episodi, prologhi, ruoli e indicatori tematici | Modelli di scheda per epica o racconto pluriprospettico | D/A: non riusare numeri come fatti; distinguere controfattuale e fonte |
| E10 | [docs/BASE-TECNICA.md](../docs/BASE-TECNICA.md) | Matrice delle responsabilità | Documenta trasformazione di sito-game-template1 e isolamento legacy | Scelta consapevole della famiglia di motori | D/A: legacy/feudo è solo riferimento, non runtime; non perdere gestione se il nuovo gioco la richiede |
| E11 | [README.md](../README.md) | Attività finale e verifiche | Descrive ordinamento, associazione, confronto e riflessione | Modello di verifica trasferibile | D/B: file verifica.js non trovato su main nell'ispezione; identificare implementazione prima di importare |

## Adozione

Per un racconto letterario il core semplice è una scelta legittima. Per un gestionale scegliere il ciclo di Feudo I e il kit Laika; non generalizzare questo motore a funzioni che non supporta.

## Limiti e manutenzione

Analisi statica di sorgenti e documentazione selezionati; non eseguiti test, browser, partite, verifiche di licenza, sicurezza o servizi remoti. Prima di importare fissare commit, licenze, dipendenze, schema, API e test; preferire moduli canonici condivisi a fork divergenti. Registrare adattamenti ed evidenze nel progetto ricevente. Aggiornare questo inventario quando cambiano le componenti.
