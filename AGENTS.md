# AGENTS.md — nonni-teach

Se sei un assistente IA che riprende il lavoro qui, **prima di tutto leggi** il file di consegna comune:
https://github.com/danilodauria/danilodauria.github.io/blob/main/HANDOFF.md

Regola fondamentale: **non riscrivere, rinominare o rifattorizzare ciò che funziona.** Prima un piano dettagliato, poi la conferma di Danilo, poi il codice.

## In questo repository

- **Cos'è**: sito del podcast «Nonni Teach» (GitHub Pages) con il feed per le app dei podcast.
- **Leggi nell'ordine**: README.md → ultimi commit (`git log --oneline -30`) → il resto della cartella.
- **Verifica prima e dopo ogni modifica**: nessun test automatico: controlla che `feed.xml` resti un XML valido (`python3 -c "import xml.dom.minidom as m; m.parse('feed.xml')"`) e che `index.html` si apra dal disco.
- **Robot attivi**: nessun workflow GitHub Actions.
- **Da sapere**: `feed.xml` è letto dalle app dei podcast: un errore lì interrompe gli abbonamenti. Aggiungi episodi, non cambiare i collegamenti esistenti.

Dopo il lavoro aggiungi una riga al registro: https://github.com/danilodauria/danilodauria.github.io/blob/main/HANDOFF-REGISTRO.md
