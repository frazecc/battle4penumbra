# Infrastruttura – Battle for Penumbra

Aggiornato: 2 dicembre 2026 (porting sul nuovo account)

## Account

GitHub, Supabase e Cloudflare usano tutti l'email battle4pen@gmail.com ("giocondo4" è solo il nome dell'account GitHub).

## Repository

- Nuova: github.com/giocondo4/B4P (nata come fork di frazecc/battle4penumbra, con tutta la storia dei commit).
- Vecchia: github.com/frazecc/battle4penumbra, lasciata intatta.

## Supabase (nuovo progetto)

- Riferimento progetto: hvkrelczhrntnvxksiee, regione eu-central-1.
- URL: https://hvkrelczhrntnvxksiee.supabase.co
- Login: Authentication → Email, "Confirm email" spento, password minima 6 caratteri.
- Tabella `public.games`: id (uuid, default gen_random_uuid()), owner (text), participants (text[], default vuoto), status (text, default 'active'), state (jsonb), updated_at (timestamptz, default now()).
- RLS attivo con 3 policy aperte a tutti (lettura, inserimento, aggiornamento), identiche al vecchio progetto. Nessuna policy di cancellazione: il gioco segna le partite come 'abandoned'.
- Permessi di tabella: nei progetti Supabase nuovi le tabelle create via SQL NON sono accessibili dal sito finché non si concedono. Eseguito: `grant select, insert, update on public.games to anon, authenticated;` e `grant all on public.games to service_role;`. Senza, ogni richiesta a `games` dava errore 403. Vale anche per eventuali tabelle future.
- Il gioco salva la partita su `games` solo dalla fase di combattimento in poi (non durante il draft).
- Vecchio progetto (wexjvcchvximjixzoonx): intatto, con 42 partite; gli utenti non sono stati migrati.

## Cloudflare (Workers con file statici)

- Progetto: `b4p`, collegato alla repo giocondo4/B4P (branch main). Ogni push su main pubblica in automatico.
- Indirizzo: https://b4p.battle4pen.workers.dev
- Build command vuoto, deploy command `npx wrangler deploy`.
- `wrangler.jsonc` pubblica la radice della repo (`"directory": "."`); `.assetsignore` esclude wrangler.jsonc, readme.md e la cartella info.
- Il vecchio sito è battle4penumbra.pages.dev (altro account), lasciato intatto.

## Modifiche fatte durante il porting (rispetto a v051)

- `config.js`: nuovo Supabase, password minima 6.
- `auth.js`: salvataggio alleggerito (riga partita ricordata, niente download di tutte le partite attive, salvataggi non paralleli), messaggi di errore di rete più chiari.
- `index.html`: libreria Supabase bloccata alla versione 2.119.2, password minima 6 nel modulo di registrazione.
- Rimossi i residui del modello Vite (`src/`, `package.json`, `package-lock.json`); aggiunti `wrangler.jsonc` e `.assetsignore`.
- Il numero di versione resta v051 perché `app.js` non è stato toccato.

## Da sapere / possibili miglioramenti futuri

- Le policy aperte permettono a chiunque abbia la chiave pubblica di leggere o modificare tutte le partite. Per blindarle serve una policy per utente autenticato e una modifica al codice.
- I documenti `situazione attuale.md` e `tessere_e_mazzi_eventi.md` sono fermi a v042 e v040.
