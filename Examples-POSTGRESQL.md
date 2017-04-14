# check the prerequisites
Before you can use the examples you have to have installed the fitting PHP libraries ([[Install PostgreSQL]] )


# The script file mk-sql-data-02-pdo-pgsql.cmd

This script file runs against a POSTGRESQL database with the PDO interface and creates relational test data.

Use the program "psql" in order to execute the SQL commands.

## Run the example script and create the test data
```
./mk-sql-data.php --config examples/mk-sql-data-02-pdo-pgsql.cmd
```

## Import the test data into our database
```
psql  -h 192.168.1.66 -U db2phpsite -W db2phpsite -f output/random-fk-pdo-pgsql.sql
```

# The script file mk-sql-data-02-pgsql.cmd

This script file runs against an POSTGRESQL database with the native interface and creates relational test data.

Use the program "psql" in order to execute the SQL commands.

## Run the example script and create the test data
```
./mk-sql-data.php --config examples/mk-sql-data-02-pgsql.cmd
```

## Import the test data into our database
```
psql  -h 192.168.1.66 -U db2phpsite -W db2phpsite -f output/random-fk-pgsql.sql
```
