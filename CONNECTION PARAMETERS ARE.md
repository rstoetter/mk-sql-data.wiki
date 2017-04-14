## Explanation

CONNECTION PARAMETERS configures the credentials and establishes a database connection to the database server. Only the [[FETCH .. USING]] parameter and the [[INCREMENT .. DEPENDING ON .. IN TABLE]] parameter need a connection to the target database.

If not all credentials are mentioned ( do not forget the commas ), then mk-sql-data will prompt the user for the missing data.

Use the command before you are applying other commands in the script.

## Syntax:
```
  connection parameters are <localhost>,<schema_name>,<user_name>,<user_password>
```

## Example:
```
  CONNECTION PARAMETERS ARE "localhost,db2phpsite,db2phpsite,db2phpsite";
  CONNECTION PARAMETERS ARE "localhost,db2phpsite,,";

  # connecting to IBM DB2 native interface

  database provider is IBM;
  CONNECTION PARAMETERS ARE "192.168.1.67,phpsite,db2phpsite,db2phpsite";

  # connecting to ORACLE native interface

  database  provider is "ORACLE";
  CONNECTION PARAMETERS ARE "192.168.1.65/XE,db2phpsite,db2phpsite,db2phpsite";

  # connecting to IBM DB2 database via PDO

  PDO interface is active;
  CONNECTION PARAMETERS ARE "ibm:database=phpsite;protocol=tcpip;hostname=192.168.1.67;servicename=50000,phpsite,db2phpsite,db2phpsite";

  # connecting to INFORMIX DB2 database via PDO

  PDO interface is active;
  CONNECTION PARAMETERS ARE "informix:host=192.168.1.62;service=9088;database=db2phpsite;server=ol_informix1210;protocol=onsoctcp,db2phpsite,db2phpsite,db2phpsite";

  # connecting to MySQL database via PDO

  PDO interface is active;
  CONNECTION PARAMETERS ARE "mysql:host=localhost;dbname=db2phpsite,db2phpsite,db2phpsite,db2phpsite";

  # connecting to ORACLE database via PDO

  PDO interface is active;
  CONNECTION PARAMETERS ARE "oci:dbname=192.168.1.65/XE,db2phpsite,db2phpsite,db2phpsite";

  # connecting to POSTGRESQL database via PDO

  PDO interface is active;
  CONNECTION PARAMETERS ARE "pgsql:host=192.168.1.66 dbname=db2phpsite,db2phpsite,db2phpsite,db2phpsite";

  # connecting to MySQL database via the native interface
  # you do not need to configure anything - if you want to, then

  database provider is MYSQL;
  CONNECTION PARAMETERS ARE "localhost,phpsite,db2phpsite,db2phpsite";


  # connecting to POSTGRESQL database via the native interface

  database provider is "PGSQL";
  CONNECTION PARAMETERS ARE "host=192.168.1.66 dbname=db2phpsite,db2phpsite,db2phpsite,db2phpsite";

  # connecting to MS SQL Server database via the PDO Interface

  schema is "db2phpsite";
  pdo interface is active;
  connection parameters are "dblib:host=MSSQLSERVER;dbname=db2phpsite;charset=UTF-8,db2phpsite,db2phpsite,sql@2017";

  # connecting with MS SQL Server database via the native interface

  schema is "db2phpsite";
  database provider is "MICROSOFT";

```