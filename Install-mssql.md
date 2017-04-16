
## Install Windows Server

[[Install Windows Server]]

## Install Microsoft SQL Server

[[Install Microsoft SQL Server]]

## Install the mssql-driver for PHP on the client

- for pdo und native connections
```
apt-get install php5-sybase
```
## install client software

- command line SQL processor sqsh for Microsoft SQL Server and Sybase Server and tsql
```
apt-get install sqsh freetds-bin
```
- tsql tests connections
- isql executes SQL comamnds
- sqsh is an interactive database shell for Microsoft SQL Server and Sybase Servers


## using the client software

### tsql works not with -S, but with -H
```
tsql -H 192.168.1.83:1433 -U db2phpsite -P sql@2017

tsql -H 192.168.1.83 -U db2phpsite -P sql@2017 -p 1433
locale is "de_DE.utf8"
locale charset is "UTF-8"
using default charset "UTF-8"
Error 20009 (severity 9):
        Unable to connect: Adaptive Server is unavailable or does not exist
        OS error 111, "Verbindungsaufbau abgelehnt"
There was a problem connecting to the server

```

### Find out the port MSSQL is listening on and use it
```
tsql -LH 192.168.1.83
     ServerName MSSQLSERVER
   InstanceName MSSQLINST
    IsClustered No
        Version 12.0.5000.0
            tcp 1433
             np \\MSSQLSERVER\pipe\MSSQL$MSSQLINST\sql\query
```
- ->use port 49751

### edit freetds.conf

```
joe /etc/freetds/freetds.conf
```
- add the following entry:

```
[MSSQLSERVER]
        host = 192.168.1.83
        port = 1433
```

### try out the connection

```
sqsh -U db2phpsite -P sql@2017 -S MSSQLSERVER
```

###install the sample data
```
sqsh -U db2phpsite -P sql@2017 -S MSSQLSERVER  -D db2phpsite -a 1 -e -p < examples/mk-sql-data-init-mssql.sql
```
### try out the example

```
./mk-sql-data.php --config examples/mk-sql-data-02-mssql.cmd
echo "\\go" >> output/random-fk-mssql.sql
sqsh -U db2phpsite -P sql@2017 -S MSSQLSERVER  -D db2phpsite -a 1 -e -p < output/random-fk-mssql.sql
```

