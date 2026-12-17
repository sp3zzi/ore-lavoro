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
- Banca ore progressiva dal giorno di partenza (3 novembre 2026, primo giorno importato).

## Funzioni attuali (commit d5210d4)
- Timbratura entrata/uscita, oppure orari o solo il totale ore inseriti a mano.
- Monte ore mensile: Fatte / Previste / Saldo, con segnalazione dei giorni lavorativi non segnati.
- Banca ore nella schermata Oggi (tocco → vista Anno).
- Calendario del mese: blu = 4h complete, sabbia = meno ore, verde = ferie/malattia, bordo rosso = da segnare.
- Vista Anno mese per mese; tipi di giornata Lavoro, Ferie, Permesso (a ore), Malattia.
- Report del mese stampabile/PDF, export CSV/Excel, backup e importazione JSON.

## Come pubblicare una modifica
1. Ad ogni rilascio cambia `VERSION` in `sw.js` (es. `ore-v2` → `ore-v3`), altrimenti il telefono può restare sulla versione in cache.
2. La modifica va online solo quando arriva su `main`.
3. Sul telefono: chiudere l'app dalla schermata Home e riaprirla (a volte due volte).
4. Prima di pubblicare, prova in Playwright con viewport iPhone: inserimento, ricarica, backup/ripristino.

## Questioni aperte
- La banca ore segnava −8h: mancano lunedì 9 novembre e lunedì 7 dicembre 2026. Da chiarire se erano permessi/ferie.
- Santo patrono ancora da impostare.
- Le notifiche/promemoria non sono fattibili senza un server: scartate.
