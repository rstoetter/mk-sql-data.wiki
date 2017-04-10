## Beschreibung

Der Befehl PRIMARY KEY IS gibt mk-sql-data Bescheid darüber, wie der PRIMARY KEY der aktuell bearbeiteten Tabelle aufgebaut ist.

PRIMARY KEY IS wird nur benötigt, wenn lange Textfelder zum Einsatz kommen und - wie etwa in ORACLE chunkweise hochgeladen werden müssen.

Benutzen Sie PRIMARY KEY IS vor der Definition von Spaltenvorschriften mittels [[SET-..-TO---(de)]] oder [[USE-..-AS---(de)]]

## Syntax:

```
  primary key is {PRIMARY KEY LIST};
```

## Beispiel:

```
   primary key is "ID_MANDANT";
   primary key is "ID_MANDANT, ID_BUCHUNGSKREIS";

   #

   DATABASE PROVIDER IS ORACLE;
   PRIMARY KEY IS " ID_MANDANT, ID_BUCHUNGSKREIS, ID_ADRESSE ";
   ..
   set "MEDIUM_TEXT_1" to randomized Char between 0 and 32768;
```

