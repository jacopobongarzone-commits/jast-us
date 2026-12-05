# JAST US

**Il nostro piccolo mondo.** Uno spazio privato per custodire momenti, date e ricordi.

## Funzioni

- Home con riepilogo dei momenti e dei ricordi.
- JAST MOMENT giornaliero e archivio dei momenti.
- Album fotografico con didascalie.
- Calendario per anniversari e date speciali.
- Diario personale e lista dei film da vedere.
- Appunti privati per il monitoraggio del ciclo.
- Fotografia astronomica NASA del giorno (APOD).
- Esportazione e cancellazione dei dati locali.
- Layout responsive per telefono e desktop.

## Avvio

Apri il file index.html nel browser. Per una pubblicazione online privata serve un hosting che supporti siti privati. GitHub segnala che, con il piano attuale, GitHub Pages richiede di aggiornare il piano oppure rendere pubblico il repository: non cambiarne la visibilità senza aver deciso di esporre il codice.

## Dati e privacy

Questa prima versione è statica: salva ricordi e preferenze nell'archivio locale del browser del dispositivo. I dati non vengono sincronizzati con un secondo telefono o condivisi fra utenti. Le foto sono salvate nel browser e ciascuna deve essere inferiore a 1,2 MB. Gli appunti del ciclo restano solo sul dispositivo. La sezione NASA richiede una connessione a Internet e usa la chiave demo pubblica dell'API NASA, soggetta ai limiti di richiesta.

Per avere account e sincronizzazione privata tra due dispositivi va configurato un backend con autenticazione e archivio immagini. La versione statica non ha login: non inserire dati personali su un sito pubblicamente accessibile.

## Struttura

- index.html — app completa, senza dipendenze o build step.
