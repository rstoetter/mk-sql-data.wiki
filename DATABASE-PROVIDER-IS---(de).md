## Explanation

Das Kommando DATABASE PROVIDER unterrichtet mk-sql-data davon, welches die Zieldatanbank sein soll. Voreingestellt ist der Wert "MYSQL".

Wenn Sie eine PDO-Schnittstelle benutzen, dann ist der DATABASE Provider optional.

## Syntax:
```
  database provider is [ "MYSQL" | "ORACLE" ];
```

## Beispiel:
```
  database provider is "MYSQL";
  database provider is "ORACLE";
```