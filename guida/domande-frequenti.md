---
title: "Domande frequenti"
permalink: /guida/domande-frequenti/
---

# Domande frequenti

## Ho superato il limite di entrate del piano Free: perdo i dati?

No. Lo storico resta leggibile ed esportabile. Il limite di 3 entrate al mese vale solo per i nuovi inserimenti.

## Perché non riesco a registrare un'altra spesa nel passato?

Hai raggiunto il limite del mese: 3 spese retrodatate con Free, 6 con Premium. Con Ultimate non c'è limite. Le spese con la data di oggi non contano.

## Il backup automatico mi salva se disinstallo l'app?

No. La copia automatica sta dentro l'app e viene cancellata insieme a lei. Prima di disinstallare o cambiare telefono crea un file `.enc` e salvalo altrove. Vedi [Export, import e backup](export-import-backup.md).

## Ho perso la passphrase del backup. Cosa faccio?

Se è ancora salvata sul telefono con cui hai creato il backup, lì il file si apre senza digitarla. Altrimenti non si può recuperare: nessuno, nemmeno chi sviluppa Gyna, può aprire il file.

## Come passo a un nuovo telefono?

1. Sul vecchio telefono crea un backup `.enc` con passphrase.
2. Salvalo fuori dal telefono, per esempio su Drive.
3. Sul nuovo telefono apri **Impostazioni** e tocca **Ripristina .enc**.

## Ho acquistato un piano ma non risulta attivo

Tocca **Ripristina acquisti** nella schermata dei piani, con lo stesso account Google Play usato per l'acquisto. Se non basta, scrivi al [supporto](../supporto.md).

## Come annullo l'abbonamento?

Da Google Play, nella sezione degli abbonamenti. Disinstallare l'app non lo annulla.

## Gyna invia i miei dati a qualcuno?

I tuoi movimenti, importi, note e saldi no. Alcuni servizi ricevono però dati tecnici:

- **RevenueCat e Google Play**, per sapere quale piano è attivo, anche se non hai acquistato nulla;
- **Google Analytics**, per le statistiche di utilizzo, solo se accetti;
- **Google AdMob**, per gli annunci con premio;
- **Google ML Kit**, una libreria inclusa nell'app, può inviare dati diagnostici.

Rifiutare statistiche e annunci non blocca nessuna funzione dell'app. I dettagli sono nella [privacy policy](../privacy.md).

## Come cancello tutto?

Usa **Pulisci tutto** nelle Impostazioni. L'app conserva una copia cifrata interna, così puoi tornare indietro. Per eliminare anche quella, disinstalla l'app.
