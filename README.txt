RS Quiz Manager – Deduzioni Logiche complete + correzione sincronizzazione

Contenuto:
- index.html: 550 quesiti di Deduzioni Logiche (1051–1600), tutti con spiegazione.
- sw.js: service worker con cache aggiornata alla versione v2-6-2.
- Spiegazioni_Deduzioni_Logiche_1051-1600.md: archivio leggibile delle 550 spiegazioni.

Correzione inclusa:
Dopo il login, il caricamento dei progressi cloud salvava per errore in localStorage l'intero oggetto state, comprese tutte le banche dati incorporate. Ora salva soltanto lo snapshot dei progressi, escludendo banks, come già avviene nella funzione save(). Questo evita di superare la quota del browser a causa delle banche dati.

Pubblicazione su GitHub:
Sostituire index.html e sw.js nella repository. Il file Markdown può essere aggiunto in docs/ oppure nella root. Non eliminare gli altri file della repository. Dopo il commit, ricaricare il sito con Ctrl+F5.
