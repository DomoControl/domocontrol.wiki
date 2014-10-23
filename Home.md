# Welcome to the DomoControl project

[[https://github.com/DomoControl/domocontrol/blob/master/doc/screenshot/status.png|frame|caption]]

## Descrizione preliminare
Questo è un progetto rilasciato con licenza GPLv3 è dovrebbe permettere di gestire l'intera casa tramite:
* interruttori ON/OFF - Timer - Ad orario
* gestione di dispositivi wireless come dispositivi PIR / SMOKE
* interruttori e comandi a distanza wireless
* gestione temperature, luminosità
* allarmi PIR....

Raspberry PI dovrebbe controllare tutte le schede connesse su I2C e RS485.

## Linguaggio e directory
Domocontrol fa uso di script in python (script.py) che si occupa della gestione di tutto il sistema e di un file index.html scritto in Javascript e JQuery che permette di visualizzare lo stato e la configurazione del sistema, db.sqlite (database) dove vengono memorizzate tutte le informazioni.

Le direcory principali:
* script -> dove risiedono gli script in python
* html -> document root per gestire l'interfaccia grafica tramite html, javascript e jQuery
* db -> dove è presente il database in formato sqlite
* doc -> documentazione, schemi e altre informazioni

## Demo
[Demo](http://my-tek.no-ip.org:8080)
Username: luca
Password: 123

## [Pagine DomoControl](menu)

## [Schemi elettrici e layout schede](schematics)

## [Installazione](installation)

**Se siete interessati a contribuire con codice e altro, scrivete a subluca@gmail.com **
**Sono presente anche in irc #rpy-italia**

Grazie
Luca