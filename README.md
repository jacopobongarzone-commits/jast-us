# JAST US

**Il nostro piccolo mondo.** Uno spazio per custodire momenti, date e ricordi.

## Sito online

[Apri JAST US](https://jacopobongarzone-commits.github.io/jast-us/)

Il sito è pubblicato con GitHub Pages. Il codice sorgente di questo repository è pubblico e visibile a tutti.

## Funzioni

- Home con riepilogo dei momenti e dei ricordi.
- JAST MOMENT giornaliero e archivio dei momenti.
- Album fotografico con didascalie.
- Calendario per anniversari e date speciali.
- Diario personale e lista dei film da vedere.
- Appunti per il monitoraggio del ciclo.
- Fotografia astronomica NASA del giorno (APOD).
- Esportazione e cancellazione dei dati locali.
- Layout responsive per telefono e desktop.

## Dati e privacy

Questa prima versione è statica: salva ricordi e preferenze nell'archivio locale del browser del dispositivo. I dati non vengono sincronizzati con un secondo telefono o condivisi fra utenti. Le foto sono salvate nel browser e ciascuna deve essere inferiore a 1,2 MB. Gli appunti del ciclo restano solo sul dispositivo. La sezione NASA richiede una connessione a Internet e usa la chiave demo pubblica dell'API NASA, soggetta ai limiti di richiesta.

La versione statica non ha login. I dati inseriti non vengono inviati a un server, ma ciascun utente del dispositivo/browser vede ciò che salva localmente. Per account e sincronizzazione privata tra due dispositivi va configurato un backend con autenticazione e archivio immagini.

## Struttura

- index.html — app completa, senza dipendenze o build step.
