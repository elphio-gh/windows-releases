# Release per Windows

Repository pubblico per distribuire installatori e altri pacchetti e fornire aggiornamenti alle applicazioni Windows. I sorgenti sono gestiti nei repository dei singoli progetti.

## Scaricare e aggiornare

Apri la sezione **Releases**, cerca la release dell’applicazione che ti interessa e scarica il pacchetto adatto alla tua versione e architettura di Windows. Le note di rilascio descrivono le modifiche della versione. [Vai alle release](https://github.com/elphio-gh/windows-releases/releases)

Se l’applicazione supporta il controllo degli aggiornamenti, puoi cercare nuove versioni anche dal suo menu.

## Pubblicare una versione

Crea una release con un tag nel formato `nome-app-v1.2.3` e allega i pacchetti e le eventuali firme. Per le applicazioni che usano un manifest di aggiornamento, pubblicalo in `updates/nome-app/latest.json` dopo aver caricato i pacchetti.

## Conservazione delle release

Per ogni applicazione, mantieni disponibili solo le **due release pubblicate più recenti**. Dopo aver pubblicato una nuova versione, elimina le release più vecchie delle ultime due, insieme ai relativi allegati, per liberare spazio. Conserva i tag Git.
