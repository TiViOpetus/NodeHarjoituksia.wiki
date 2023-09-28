# Tietokantapalvelimen asennus

Tietokantapalvelimen perusasetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
Asennushakemisto | C:\Program Files\PostgreSQL\15
Datahakemisto | C:\Program Files\PostgreSQL\15\data
Pääkäyttäjätunnus | postgres
Pääkäyttäjän salasana | Q2werty
TCP-portti | 5432
Kansallistus | Finnish - Finland
Operating System Account | NT AUTHORITY\NetworkService
Database Service | postgresql-x64-15
Command Line Tools Installation Directory| C:\Program Files\PostgreSQL\15
pgAdmin4 Installation Directory | C:\Program Files\PostgreSQL\15\pgAdmin 4
Stack Builder Installation Directory | C:\Program Files\PostgreSQL\15
.net-tietokanta-ajurin hakemisto | C:\Program Files (x86)\PostgreSQL\Npgsql
JDBC-tietokanta-ajurin hakemisto | C:\Program Files (x86)\PostgreSQL\pgJDBC
64 bit ODBC -tietokanta-ajurin hakemisto | C:\Program Files\PostgreSQL\psqlODBC
pgAgent-palvelun Windows-käyttäjätunnus | postgres
pgAgent-palvelun salasana | Q2werty
PgBouncer-hakemisto | C:\Program Files\PgBouncer
PgBouncer-portti | 6432

## Suojausmuutokset
Windows-palomuuriin luotiin sääntö, joka sallii TCP-liikenteen porttiin 5432. Se tallennettiin nimellä PostgreSQL sisään tulevan liikenteen sääntöihin (Inbound rules).

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/60278c6b-fa14-4313-bfd7-7689a0fd8b96)

Valitse sisään tulevan liikenteen säännöt (1) ja luo uusi sääntö.

Sääntö kannattaa tehdä portille, jolloin mikä tahansa sovellus voi käyttää tietokantapalvelimen TCP-porttia.

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/7675acf1-81ff-458f-9c73-f61b143321d7)

Oletusasennuksena tehty palvelin kuuntelee TCP-porttia 5432

Salli yhteydet

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/bca06a88-14d0-4c7f-ade9-458dad8e2106)

Määrittele, missä verkoissa yhteys sallitaan: 1., kun kone on liitetty toimialueeseen, 2. yksityisissä verkoissa, kuten työryhmissä kotona tai työpaikalla, tai julkisissa verkoissa. Huomaa, että VMWarea käytettäessä saattaa käydä niin, että toimialueverkko (domain) voi muuttua yksityiseksi verkoksi (private) koneen sammuttamisen jälkeen. Tästä syystä kannattaa aina rastittaa vaihtoehdot 1 ja 2.

Anna säännölle kuvaava nimi ja tarvittaessa kirjoita kuvaus siitä, mitä varten sääntö on luotu.

Paikallisen lähiverkon (192.168.196.x) koneiden liikennöinti sallittiin lisäämällä `pg_hba.conf`-tiedostoon seuraava asetus:

```shell
# Allow connections from local network
host	all		all		192.168.196.0/24	scram-sha-256
```
Vanhemmissa versioissa saattaa olla tarpeen myös määritellä palvelin käyttämään kaikkia verkkokortteja. Tämä tehdään `postgresql.conf`-tiedostoon:

```shell
#------------------------------------------------------------------------------
# CONNECTIONS AND AUTHENTICATION
#------------------------------------------------------------------------------

# - Connection Settings -

listen_addresses = '*'		# what IP address(es) to listen on;
					# comma-separated list of addresses;
					# defaults to 'localhost'; use '*' for all
					# (change requires restart)
port = 5432				# (change requires restart)
max_connections = 100			# (change requires restart)
#superuser_reserved_connections = 3	# (change requires restart)
```