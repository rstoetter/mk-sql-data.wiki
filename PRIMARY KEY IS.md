## Explanation

The command PRIMARY KEY IS tells mk-sql-data, which fields are in the primary key of the actual table.

Use the command, when you are declaring fields with long texts, which can only be uploaded into the database using chunks (ie: ORACLE).

Do use PRIMARY KEY IS before defining columns via [[SET-..-TO]] oder [[USE-..-AS]]

## Syntax:

```
  primary key is {field list};
```

## Example:

```
   primary key is "ID_MANDANT";

   #

   DATABASE PROVIDER IS ORACLE;
   PRIMARY KEY IS " ID_MANDANT, ID_BUCHUNGSKREIS, ID_ADRESSE ";
   ..
   set "MEDIUM_TEXT_1" to randomized Char between 0 and 32768;
```

