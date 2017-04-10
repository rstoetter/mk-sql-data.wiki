## Beschreibung

Der Befehl DBPARAMS konfiguriert den Zugang zur Datenbank und errichtet eine Verbindung zum Datenbankserver. Lediglich [[FETCH .. USING - (de)]] und [[INCREMENT .. DEPENDING ON .. IN TABLE - (de)]] benötigen eine Verbindung zur Datenbank.

Falls nicht alle Eintragungen benannt wurden, dann fragt mk-sql-data über einen Kommandozeilenprompt nach den fehlenden Daten.

Verwenden Sie das Kommando DBPARAMS, bevor Sie andere Befehle im Skript benutzen.

## Syntax:
```
  dbparams <localhost>,<schema_name>,<user_name>,<user_password>
```

## Beispiel:

```
  dbparams = "localhost,db2phpsite,db2phpsite,db2phpsite";
  dbparams = "localhost,db2phpsite,,";

  # verbinden mit IBM DB2 über das native Interface

  database provider is IBM;
  dbparams = "192.168.1.67,phpsite,db2phpsite,db2phpsite";

  # verbinden mit ORACLE über das native Interface

  database  provider is "ORACLE";
  dbparams = "192.168.1.65/XE,db2phpsite,db2phpsite,db2phpsite";

  # verbinden mit IBM DB2 Datenbank via PDO

  PDO interface is active;
  dbparams = "ibm:database=phpsite;protocol=tcpip;hostname=192.168.1.67;servicename=50000,phpsite,db2phpsite,db2phpsite";

  # verbinden mit INFORMIX DB2 Datenbank via PDO

  PDO interface is active;
  dbparams = "informix:host=192.168.1.62;service=9088;database=db2phpsite;server=ol_informix1210;protocol=onsoctcp,db2phpsite,db2phpsite,db2phpsite";

  # verbinden mit MySQL Datenbank via PDO

  PDO interface is active;
  dbparams = "mysql:host=localhost;dbname=db2phpsite,db2phpsite,db2phpsite,db2phpsite";

  # verbinden mit ORACLE database via PDO

  PDO interface is active;
  dbparams = "oci:dbname=192.168.1.65/XE,db2phpsite,db2phpsite,db2phpsite";

  # verbinden mit POSTGRESQL Datenbank via PDO

  PDO interface is active;
  dbparams = "pgsql:host=192.168.1.66 dbname=db2phpsite,db2phpsite,db2phpsite,db2phpsite";

  # verbinden mit MySQL Datenbank via the über das native Interface
  # die Konfiguration ist optional

  database provider is MYSQL;
  dbparams = "localhost,phpsite,db2phpsite,db2phpsite";


  # verbinden mit POSTGRESQL Datenbank via the über das native Interface

  database provider is "PGSQL";
  dbparams = "host=192.168.1.66 dbname=db2phpsite,db2phpsite,db2phpsite,db2phpsite";

```