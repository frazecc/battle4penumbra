# Battle for Penumbra

Gioco a turni nel browser su mappa esagonale (Partita Base PvE: 1 umano + 3 IA, con fase di Draft e combattimento).

## Com'è fatto

- Sito statico: HTML, CSS e JavaScript semplice, nessuna build.
- `index.html` carica `css/style.css` e i file in `js/`:
  - `config.js`: indirizzo e chiave pubblica di Supabase
  - `auth.js`: login, registrazione, salvataggio partita
  - `data.js`: mappa, carte, eventi
  - `game.js`: motore di gioco
  - `map.js`: disegno della mappa
  - `app.js`: interfaccia e versione (`APP_VERSION`)
- Backend: Supabase (login + una tabella `games` con lo stato della partita).
- Pubblicazione: Cloudflare Pages collegato a questa repo, senza comando di build e con cartella di output nella radice.

## Documentazione

Vedi la cartella `info/`. In particolare `info/infrastruttura.md` descrive account, database e configurazione attuali.
