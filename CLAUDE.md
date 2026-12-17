# Note per Claude: progetto "Ore di lavoro"

App personale di Andrea per segnare le ore di un lavoro part time. Rispondi in italiano.

## Cos'è
- Web app (PWA) in HTML/CSS/JS puro, senza build né dipendenze: tutto in `index.html`.
- Pubblicata con GitHub Pages dal ramo `main`, cartella root: https://sp3zzi.github.io/ore-lavoro/
- Installata sull'iPhone di Andrea da Safari ("Aggiungi alla schermata Home"); funziona offline.
- I dati restano solo sul telefono, in `localStorage` (chiave `ore-lavoro`). Il repo è pubblico ma contiene solo codice.
- Il repo `sp3zzi.github.io` è il portfolio di Andrea: non toccarlo per questo progetto.

## Regole del contratto
- Lunedì–venerdì, 4 ore al giorno.
- Festivi italiani esclusi in automatico (Pasquetta calcolata); il santo patrono si imposta nelle Impostazioni.
- Banca ore progressiva dal giorno di partenza (impostato da Andrea al 30 novembre 2026).

## Funzioni attuali
- Home: riquadro della giornata con timer live, linea oraria (fascia abituale tratteggiata, ora attuale), "Esci alle … per fare 4h"; pulsante Entrata/Uscita; sotto settimana lun–ven e riquadri Mese e Banca ore.
- Timbratura entrata/uscita, oppure orari o solo il totale ore inseriti a mano.
- Monte ore mensile: Fatte / Previste / Saldo.
- Riquadro Banca ore nella Home (tocco → vista Anno), riquadro Mese (tocco → calendario).
- Calendario del mese: blu = 4h complete, sabbia = meno ore, verde = ferie/malattia, bordino grigio = libero, festa o non segnato.
- Vista Anno mese per mese; tipi di giornata Lavoro, Ferie, Permesso (a ore), Malattia, Libero (non conta nelle previste).
- Nessun avviso rosso per i giorni non segnati (scelta di Andrea): solo un bordino grigio nel calendario.
- Report del mese stampabile/PDF, export CSV/Excel, backup e importazione JSON.

## Come pubblicare una modifica
1. Ad ogni rilascio cambia `VERSION` in `sw.js` (es. `ore-v2` → `ore-v3`), altrimenti il telefono può restare sulla versione in cache.
2. La modifica va online solo quando arriva su `main`.
3. Sul telefono: chiudere l'app dalla schermata Home e riaprirla (a volte due volte).
4. Prima di pubblicare, prova in Playwright con viewport iPhone: inserimento, ricarica, backup/ripristino.

## Questioni aperte
- Il 7 dicembre 2026 era un giorno libero: Andrea lo segna come Libero dal telefono.
- Idea per dopo: Andrea teneva le ore settimana per settimana (lun–dom), quindi nella sua nota la prima settimana di dicembre includeva il 30 novembre. Nell'app i mesi sono di calendario. Non chiesta per ora.
- Santo patrono ancora da impostare.
- Le notifiche/promemoria non sono fattibili senza un server: scartate.
