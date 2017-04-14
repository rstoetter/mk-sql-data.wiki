## Beschreibung

Der Befehl CONNECTION PARAMETERS ARE konfiguriert den Zugang zur Datenbank und errichtet eine Verbindung zum Datenbankserver. Lediglich [[FETCH .. USING - (de)]] und [[INCREMENT .. DEPENDING ON .. IN TABLE - (de)]] benötigen eine Verbindung zur Datenbank.

Falls nicht alle Eintragungen benannt wurden, dann fragt mk-sql-data über einen Kommandozeilenprompt nach den fehlenden Daten.

Verwenden Sie das Kommando, bevor Sie andere Befehle im Skript benutzen.

## Syntax:
```
  connection parameters are <localhost>,<schema_name>,<user_name>,<user_password>
```

## Beispiel:

```
  CONNECTION PARAMETERS ARE "localhost,db2phpsite,db2phpsite,db2phpsite";
  CONNECTION PARAMETERS ARE "localhost,db2phpsite,,";

  # verbinden mit IBM DB2 über das native Interface

  database provider is IBM;
  CONNECTION PARAMETERS ARE "192.168.1.67,phpsite,db2phpsite,db2phpsite";

  # verbinden mit ORACLE über das native Interface

  database  provider is "ORACLE";
  CONNECTION PARAMETERS ARE "192.168.1.65/XE,db2phpsite,db2phpsite,db2phpsite";

  # verbinden mit IBM DB2 Datenbank via PDO

  PDO interface is active;
  CONNECTION PARAMETERS ARE "ibm:database=phpsite;protocol=tcpip;hostname=192.168.1.67;servicename=50000,phpsite,db2phpsite,db2phpsite";

  # verbinden mit INFORMIX DB2 Datenbank via PDO

  PDO interface is active;
  CONNECTION PARAMETERS ARE "informix:host=192.168.1.62;service=9088;database=db2phpsite;server=ol_informix1210;protocol=onsoctcp,db2phpsite,db2phpsite,db2phpsite";

  # verbinden mit MySQL Datenbank via PDO

  PDO interface is active;
  CONNECTION PARAMETERS ARE "mysql:host=localhost;dbname=db2phpsite,db2phpsite,db2phpsite,db2phpsite";

  # verbinden mit ORACLE database via PDO

  PDO interface is active;
  CONNECTION PARAMETERS ARE "oci:dbname=192.168.1.65/XE,db2phpsite,db2phpsite,db2phpsite";

  # verbinden mit POSTGRESQL Datenbank via PDO

  PDO interface is active;
  CONNECTION PARAMETERS ARE "pgsql:host=192.168.1.66 dbname=db2phpsite,db2phpsite,db2phpsite,db2phpsite";

  # verbinden mit MySQL Datenbank über das native Interface
  # die Konfiguration ist optional

  database provider is MYSQL;
  CONNECTION PARAMETERS ARE "localhost,phpsite,db2phpsite,db2phpsite";


  # verbinden mit POSTGRESQL Datenbank über das native Interface

  database provider is "PGSQL";
  CONNECTION PARAMETERS ARE "host=192.168.1.66 dbname=db2phpsite,db2phpsite,db2phpsite,db2phpsite";


  # verbinden mit MS SQL Server Datenbank über das PDO-Interface

  schema is "db2phpsite";
  pdo interface is active;
  connection parameters are "dblib:host=MSSQLSERVER;dbname=db2phpsite;charset=UTF-8,db2phpsite,db2phpsite,sql@2017";

  # verbinden mit MS SQL Server Datenbank über das native Interface

  schema is "db2phpsite";
  database provider is "MICROSOFT";
```