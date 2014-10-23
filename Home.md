= Welcome to the domocontrol wiki! =

== Descrizione preliminare ==
Questo è un progetto rilasciato con licenza GPLv3 è dovrebbe pernettere di comandare tutta la casa tramite:
* interruttori ON/OFF - Timer - Ad orario
* gestione di dispositivi wireless come dispositivi PIR / SMOKE
* interruttori e comandi a distanza wireless
* gestione temperature

[[https://github.com/lucasub/domocontrol/blob/master/doc/screenshot/Stato_pulsanti.png|frame|caption]]

== Linguaggio e directory ==
Domocontrol fa uso di script in python (script.py) che si occupa della gestione di tutto il sistema (aggiornamento GPIO), di un file index.html che permette di visualizzare lo stato e la configurazione del sistema, db.sqlite (database) dove vengono memorizzate tutte le informazioni e lo stato del sistema.

Le direcory principali:
* script -> dove risiedono gli script in python
* html -> file per gestire l'interfaccia grafica tramite html, javascript e jQuery
* db -> dove è presente il database
* doc -> documentazione, schemi e altre informazioni

== Demo ==
Demo non disponibili al momento in quanto stiamo implementando il nuovo software per la gestione del nuovo PCB con 7 uscite e 8 ingressi.

<strike>
Quando in funzione, potete collegarvi all'indirizzo [http://my-tek.no-ip.org:8080]
* Username: user
* Password: user
</strike>

== Cosa dovrebbe fare ==

* Poter comandare tutta la casa da remoto tramite sensori, attivatori e interruttori, oltre che ad azionare dispositivi automaticamente a seconda dell'ora o su eventi esterni tramite sensori di temperatura.....

Il controllo dell'intero sistema tramite browser:
* Visione dello stato in tempo reale degli ingressi / uscite
* Configurazione e impostazione del sistema
* Accesso tramite autorizzazione con privilegi
* Comando dispositivi wireless su frequenze LPD (433 / 868 MHz) tramite RTX CC1101
* Possibilità di collegare più schede IN / OUT in parallelo
* Interfaccia multilingua
[[https://github.com/DomoControl/domocontrol/blob/master/doc/photo/functionality.png|frame|caption]]


== Schema Elettrico ==
[[https://github.com/lucasub/domocontrol/blob/master/doc/scheda/scheda.png|frame|caption]]

== Layout PCB ==
[[https://github.com/lucasub/domocontrol/blob/master/doc/scheda/scheda-F_SilkS.png|frame|caption]]

== Foto scheda ==
[[https://github.com/lucasub/domocontrol/blob/master/doc/photo/scheda.jpg|frame|caption]]

== Interfaccia grafica ==
=== Pagina di autenticazione ===
[[https://github.com/lucasub/domocontrol/blob/master/doc/screenshot/Login_Page.png]]

=== Pagina selezione funzioni ===
[[https://github.com/lucasub/domocontrol/blob/master/doc/screenshot/Pagina_Funzioni.png]]

=== Stato DomoControl ===
[[https://github.com/lucasub/domocontrol/blob/master/doc/screenshot/Stato_pulsanti.png]]

=== Configurazione pulsanti ===
[[https://github.com/lucasub/domocontrol/blob/master/doc/screenshot/Configurazione_uscite.png]]

=== Aggiunta uscite non utilizzate ===
[[https://github.com/lucasub/domocontrol/blob/master/doc/screenshot/Aggiunta_uscita.png]]

----
Se siete interessati a contribuire con codice e altro, scrivete a subluca@gmail.com 
Sono presente anche in irc #rpy-italia

Grazie


