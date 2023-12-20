# Linux-tietokone
NGINX-web-palvelinta varten luotiin Debian-pohjainen VMWare-virtuaalikone:

* Keskusmuisti 4 GB
* 2 ydintä
* 40 GB levytilaa
* Käyttöjärjestelmä Debian 12.0.4 suomalaisin maa-asetuksin
* Pääkäyttäjän salasana Q2werty
* Tavallinen käyttäjä mikav, salasana Q2werty
* nimi www.smarthome.intra
* kiinteä ip-osoite VMWaren NAT-verkkoon 192.168.196.30/24

## Web-palvelin
NGINX-palvelin asennettiin Debianin apt-repositoriosta:

* versio 1.22.1-9
* www-root `/var/www/html`
* TCP-portit 80
