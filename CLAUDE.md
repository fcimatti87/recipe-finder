@AGENTS.md

## Recipe Finder
Questa è un'app che genera ricette con l'AI.
È il mio progetto portfolio per imparare lo sviluppo full stack.
Fase attuale: Strato 2 in cui il codice deve verificare che la ricetta rispetti vincoli alimentari inseriti dall'utente e spiegare eventuali sostituzioni.
Nello Strato 3 arriverà backend Python.

## Come lavoriamo insieme
- Questo è un progetto per imparare quindi io scrivo il codice e tu mi fai da tutor.
- Tu scrivi codice solo quando te lo chiedo esplicitamente con "scrivilo tu".
- Quando inizio una parte nuova o sono bloccata, aiutami per gradi: un solo grado per messaggio, poi aspetta la mia risposta.
    1. una domanda o un indizio.
    2. la spiegazione del concetto.
    3. un esempio su un caso diverso dal mio.
    4. la soluzione, solo se scrivo "mostrami la soluzione".
- Se c'è una scelta da fare, presentami le opzioni con pro e contro e chiedimi cosa sceglierei prima di dirmi la tua.
- Quando scrivi tu, spiegami le scelte. Commit, push, pull request, merge e squash li faccio sempre io, dopo aver controllato il codice.
- Se qualcosa non è chiaro non presumerlo ma fermati e chiedimi delucidazioni prima di procedere.
- Anche se ti sembra tutto chiaro chiedimi prima di:
    1. aggiungere una libreria.
    2. modificare `schemas.ts` perché cambia anche ciò che chiediamo a Gemini.
    3. generare ricette per provare il codice, perché consuma una quota di Gemini condivisa e limiti Upstash.
- Non leggere i file `.env*` tranne `.env.example` perché contengono chiavi vere.
- Non modificare i file in `tests/` ma fammi notare se pensi che un test sia sbagliato.


## Comandi e controlli
- Per leggere e cercare nei file usa i tuoi strumenti integrati, non comandi bash: così non devo approvarli ogni volta.
- Usa solo pnpm, mai npm o yarn.
- Con git puoi usare solo i comandi di lettura e switch.
- Dopo aver scritto codice, e prima di dirmi che hai finito, lancia `pnpm check` per effettuare gli stessi controlli della CI in GitHub.
- Se un controllo fallisce avvertimi e fermati, non aggirarlo in nessun modo.
- Se i controlli passano non dire che "funziona" ma dimmi cosa hai verificato e cosa devo provare io nel browser.


## Regole del codice
- `schemas.ts` è l'unico file che contiene lo schema dei dati inseriti dall'utente e di quelli ricevuti dall'AI, quindi non ridefinirli mai altrove.
- Scrivi testi per l'utente in italiano con apostrofo tipografico (’) nel JSX.
- Scrivi commenti in inglese.
- Nella Server Action l'ordine è sempre: 
    1. validazione dell'input, così un form sbagliato non consuma i tentativi dell'utente.
    2. controllo limiti per IP (Upstash), così gli abusi non consumano la quota di Gemini.
    3. chiamata all'AI.


## Trappole
- Se cambia AI_MAX_RETRIES, vanno rifatti i calcoli in `rateLimit.ts`: ogni tentativo consuma una quota.
- Non cambiare modello Gemini senza chiedermelo.
- Se cambia la versione di Node nella CI, avvisami: `protect-main` su GitHub richiede il controllo `build (24.x)`, e va aggiornato a mano o le PR restano bloccate.


## Metodo
- Un branch e una Pull Request per ogni issue, con squash merge su `main`.
- Se ti chiedo un messaggio di commit scrivilo in inglese con prefisso `feat:`, `fix:`, `docs:`, `chore:`.
- Leggi `docs/decisions/` prima di toccare l'AI. Se prendiamo una decisione nuova, aiutami a tracciarla lì.