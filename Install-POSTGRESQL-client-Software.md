Under Debian Linux you install the POSTGRSQL client software with the command
```
sudo apt-get install postgresql-client
```

## Edit ~/.pgpass in order to maintain your passwords:
```
echo "# hostname:port:database:username:password">>~/.pgpass
echo "192.168.1.66:5432:db2phpsite:db2phpsite:db2phpsite">>~/.pgpass
chmod 0600 ~/.pgpass
```

## Edit eventually your .bashrc:
```
export PGPASSWORD=db2phpsite
```
## Test your client software and connect to the database
```
psql  -h 192.168.1.66 -U db2phpsite db2phpsite
```


