# 0001 — Provider e modello AI

- **Data:** 06/10/2026 · ultimo aggiornamento 05/11/2026
- **Stato:** accettata
- **Issue:** #7 Generare ricette con l'AI SDK

## Decisione
Google Gemini tramite `@ai-sdk/google`, livello gratuito.
Modello in uso: **`gemini-3.1-flash-lite`** (costante `MODEL_ID` in `app/lib/actions.ts`).

## Perché Gemini
- Gratuito e senza carta di credito: servono molte prove e una demo pubblica, senza budget.
- Supporta l'output strutturato, quindi l'SDK può chiedere e validare la risposta con `RecipeSchema`.
- Facile da cambiare: il modello è una costante, il provider poche righe.

Scartati OpenAI e Claude: nessun livello gratuito. Il costo sarebbe irrisorio, ma serve una carta.

## Storia del modello
Sul livello gratuito i modelli più recenti rispondono 503 sotto carico. Di qui i due cambi, entrambi verso una versione più vecchia e più disponibile.

| Data | Modello | Perché |
|---|---|---|
| 06/10/2026 | `gemini-3.8-flash` | Il più recente tra gli stabili |
| 03/11/2026 | `gemini-3.5-flash-lite` | 3.8 dava 503 e superava il timeout di 45 s: in produzione quasi nessuna ricetta |
| 05/11/2026 | `gemini-3.1-flash-lite` | Anche 3.5-lite dava 503 sotto carico |

Con Flash-Lite le ricette erano povere (solo gli ingredienti indicati, niente uova né lievito nei dolci). Il prompt è stato reso più esplicito su ingredienti da dispensa, ricette realistiche, unità di misura e tempi, e la qualità è tornata accettabile.

## Cosa comporta
- **Dati:** sul livello gratuito Google può usare richieste e risposte per migliorare i propri prodotti. Va bene per liste di ingredienti, non per dati personali.
- **Limiti:** oltre la quota l'API risponde 429, gestito con un messaggio dedicato (issue #8).
- **Chiave:** in `.env.local` (ignorato da Git) e nelle variabili d'ambiente di Vercel. Mai nel codice.
- **Età del modello:** 3.1 è più vecchio di quelli scartati all'inizio, quindi più esposto al ritiro. È il prezzo per avere un modello che risponde davvero.

## Quando riconsiderarla
- Se `gemini-3.1-flash-lite` viene ritirato o deprecato.
- Se i limiti gratuiti bloccano sviluppo o demo.
- Se l'app dovrà gestire dati personali.
- Se le ricette non sono abbastanza buone.

## Fallback tra modelli: non si fa
Il 03/11 era previsto un fallback (provare 3.8, ripiegare su 3.5). Non è più valido: danno 503 entrambi.
Deciso di non farlo: con `gemini-3.1-flash-lite` il problema non si è ripresentato, e un errore chiaro è preferibile a una catena di tentativi.