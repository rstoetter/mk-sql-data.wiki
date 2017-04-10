## Explanation

The DATABASE PROVIDER command tells mk-sql-data which database is the target one. Default is "MYSQL".

The comand is optional, when you are using a PDO interface.


## Syntax:
```
  database provider is [ "MYSQL" | "ORACLE" ];
```

## Example:
```
  database provider is "MYSQL";
  database provider is "ORACLE";
```