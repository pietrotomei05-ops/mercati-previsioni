# mercati-previsioni

Registro pubblico di previsioni su eventi sì/no fatte da modelli linguistici (Claude Haiku 5.5 e Sonnet 5.5), con i riferimenti senza modello e, alla risoluzione, gli esiti. È la parte pubblica di un progetto personale di ricerca. La domanda è: **quanto aggiunge un modello alla previsione della folla o del mercato?** Si misura con il punteggio di Brier, confrontato per gruppi di domande indipendenti.

## Regole del registro

- **Si scrive solo in aggiunta.** Nessuna riga si cancella o si modifica. Una correzione è una riga nuova.
- **Ogni previsione si pubblica prima della risoluzione.** L'ora del push su GitHub fa da marca temporale.
- **Rodaggio.** Fino al primo giorno valido, fissato in anticipo, le previsioni hanno `"rodaggio": true` e non entrano nei test. Ogni giro di rodaggio scrive una riga in `tentativi.jsonl`.
- Un cambio di modello, prompt o impostazioni è una variante nuova, con un'altra impronta del prompt.
- Il risultato si pubblica qualunque sia, anche se negativo.

## File

| File | Contenuto |
|---|---|
| `domande.jsonl` | id, fonte, id nella fonte, link, gruppo, classe, data prevista di risoluzione, orizzonti, istante di ingresso. Per le domande sui dati macro USA anche formulazione e regola. |
| `previsioni.jsonl` | id, domanda, evento, gruppo, istante UTC, orizzonte (giorni), variante, modello esatto, impostazioni, campioni, probabilità, impronte del prompt e degli input (sha256), versione del codice, controllo sulla data di fine addestramento, rodaggio. |
| `riferimenti.jsonl` | riferimenti senza modello: 50%, base storica, ultima variazione ripetuta. |
| `risoluzioni.jsonl` | esito (1, 0, o `null` se la domanda è annullata), istante, fonte. |
| `tentativi.jsonl` | registro dei tentativi di rodaggio e di prova. |
| `fusioni.jsonl` | gruppi di domande uniti perché non indipendenti. |
| `esclusioni.jsonl` | domande già entrate e poi escluse perché riguardano una singola società quotata: id, data, motivo, riferimento alla regola, versione dell'elenco e `nome`, la voce dell'elenco che ha fatto scattare l'esclusione. Le prime righe, del 19/12/2026, non hanno `nome` e sono ripetute subito dopo con il campo: per ogni domanda vale la riga più recente. Su queste domande non ci sono previsioni né riferimenti, e non entrano nei test. |

## Che cosa non c'è

Per rispettare i termini d'uso delle fonti, per le domande esterne (Polymarket, Metaculus, Manifold, ForecastBench) il registro riporta solo id, link, date, gruppo, classe e orizzonti: niente titoli, testi o probabilità della folla. Le domande si leggono dal link. Le domande su singole società quotate non entrano. Quelle entrate prima del controllo restano in `domande.jsonl`, perché il registro non si riscrive, e sono elencate in `esclusioni.jsonl`. Niente di quanto è qui è un consiglio di investimento o un invito a scommettere.

## Licenze

- Dati: [CC0 1.0](LICENSE).
- Codice eventualmente pubblicato qui: [Apache-2.0](LICENSE-codice).
