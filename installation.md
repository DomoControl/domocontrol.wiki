# Installazione
## Linux
### Installare RASPBIAN e primo avvio
* Prelevare l'immagine RASPBIAN da http://downloads.raspberrypi.org/raspbian_latest
* Scomprimere l'immagine scaricata
* Copiare l'immagine nella SD CARD: `dd bs=4M if=/...percorso.../2014-09-25-wheezy-raspbian.img of=/dev/sde` dove /dev/sde è il persorso della SD che può variare a seconda di come viene vista da linux
* Con GPARTED estendere lo spazio della seconda partizione
* Collegarsi in SSH al terminale di Raspberry PI: `ssh pi@192.168.1.248`, inserire username: pi e  password: raspberry
* Per cambiare la password di default dell'utente `pi`: `passwd pi`
* Abilitare la password di root: `sudo root` e `passwd root`
* Modificare .bashrc dell'utente root e pi e abilitare la visione a colori e gli alias quando viene usato il terminale
### Indirizzo IP statico
* Editare il file `nano /etc/network/interfaces` e modificarlo come sottoriportato:
`auto lo`

`iface lo inet loopback`
`iface eth0 inet static`
`address 192.168.1.248 #indirizzo IP`
`gateway 192.168.1.1 `
`netmask 255.255.255.0 `

`allow-hotplug wlan0`
`iface wlan0 inet manual`
`wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf`
`iface default inet dhcp`

### Installazione di Webiopi
* Collegarsi in SSH con utente root: `ssh root@numero_ip`
* prelevare webiopi dal sito http://sourceforge.net/projects/webiopi/files/ : `wget http://sourceforge.net/projects/webiopi/files/nome_file`
* Scomprimere il file con `tar xvzf nome_file.tar.gz`
* `cd WebIOPi-0.7.0/` e `./setup.sh`
* Per maggiori [informazioni:]( https://code.google.com/p/webiopi/wiki/INSTALL)
* Editare il file /etc/webiopi/config => `nano /etc/webiopi/config` e cambiare nella sezione
`[SCRIPTS]`
`myscript = /home/pi/domocontrol/script/script.py`

`[HTTP]`
`enabled = true `
`port = 8080 `
`doc-root = /home/pi/domocontrol/html/`
* Salvare il file con ctrl+X + S

### Installazione di DomoControl
* DomoControl richiede python e sqlite
* Spostarsi nella home pi: `cd - pi`
* Clonare il repository domocontrol: `git clone https://github.com/DomoControl/domocontrol` se git non è installato, `apt-get install git`. Verrà creata la directory domocontrol con tutti i file e cartelle del progetto
* Avviare webiopi: /etc/init.d/webiopi restart
* Tramite browser collegarsi a indirizzo_raspberry:8080

### Generare la chiave su Github
* Generare la chiave ssh per evitare di digitare sempre username - password per fare gli update: vedi 
[qui:](https://help.github.com/articles/generating-ssh-keys)
* Per segnalare errori, modifiche, soluzioni, consigli vedi il [link](https://github.com/lucasub/domocontrol/issues/new)

## Windows