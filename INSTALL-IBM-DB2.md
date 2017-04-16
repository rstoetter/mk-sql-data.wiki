
# Installation of IBM DB2 and our database


# download the IBM DB2 software from the IBM website

- needs 1024 MB memory - shm on disc und swap on disc are useless

## install additional software packages

```
apt-get install openssh-server pdksh rsh-server nfs-kernel-server
apt-get install rlwrap
apt-get install libaio-dev libnuma-dev

```

## optional: install some swap space

```
dd if=/dev/zero of=/swapfile bs=1024 count=1048576
mkswap /swapfile
swapon /swapfile
cp /etc/fstab /etc/fstab.orig
echo '/swapfile swap swap defaults 0 0' >> /etc/fstab
```


## optional: install some shared memory

### contents of /etc/init.d/db2-shm

```
#! /bin/sh
# /etc/init.d/db2-shm
#
#
case "$1" in
  start)
    echo "Starting script /etc/init.d/db2-shm"
    # Run only once at system startup
    if [ -e /dev/shm/.db2-shm ]; then
      echo "/dev/shm is already mounted, nothing to do"
    else
      rm -rf /dev/shm
      mkdir /dev/shm
#      mount -B /run/shm /dev/shm
        mount -t tmpfs shmfs -o size=1024m /dev/shm
      touch /dev/shm/.db2-shm
    fi
    ;;
  stop)
    echo "Stopping script /etc/init.d/db2-shm"
    echo "Nothing to do"
    ;;
  *)
    echo "Usage: /etc/init.d/db2-shm {start|stop}"
    exit 1
    ;;
esac
```

### install the shared memory

```
chmod 755 db2-shm
update-rc.d db2-shm defaults
```

## install IBM DB2
```
tar xvf v11.1_linuxx64_expc.tar.gz
tar xvf v11.1_linuxx64_nlpack.tar.gz

# installation

cd expc/
./db2_install -f sysreq -l ../nlpack

# validate installation

cd ..
/opt/ibm/db2/V11.1/bin/db2val
```

## create groups and users
```
groupadd db2iadm1
groupadd db2fadm1
groupadd dasadm1

useradd  -g db2iadm1 -m -d /home/db2inst1 --password db2 db2inst1
useradd  -g db2fadm1 -m -d /home/db2fenc1 --password db2 db2fenc1
useradd  -g dasadm1 -m -d /home/dasusr1 --password db2 dasusr1

```


## enlarge the environmental settings of db2inst1
```
vi /home/db2inst1/.bashrc
```
- insert the following line
```
export PATH=$PATH:/opt/ibm/db2/V11.1/bin:/opt/ibm/db2/V11.1/adm
```

## initialize db2 and create the instance db2inst1

```
# DAS create

cd /opt/ibm/db2/V11.1/instance
./dascrt -u dasusr1

# create instance db2inst1 for user db2inst1 for fenced user db2fenc1 with server authentification

./db2icrt -a server -u db2fenc1 db2inst1

chmod a+x /opt/ibm/db2/V11.1/adm/*

# start db2
/opt/ibm/db2/V11.1/adm/db2start
```
## optional: create db2 sample database
```
# create sample database
su - db2inst1
/opt/ibm/db2/V11.1/bin/db2sampl

# issue some commmands with "db2" command interpreter

/opt/ibm/db2/V11.1/bin/db2

```

## create the init script


```
vi /etc/init.d/db2
```

- the script should have the following content:

```
#!/bin/bash
#
# description: DB2 Start/Stop Script
# processname: db2

### please change ###
DB2HOME=/home/db2inst1/sqllib
DB2ROOT=/opt/ibm/db2/V11.1
DB2USER=db2inst1
### please change ###

RETVAL=0

start() {
echo "Starting DB2..."
su $DB2USER -c "$DB2HOME/adm/db2start >/dev/null 2>&1"
RETVAL=$?
if [ $RETVAL -eq 0 ]
then
echo "DB2 - OK"
else
echo "DB2 - ERROR!"
echo "... DB2 not started!"
exit 1
fi
su $DB2USER -c "$DB2HOME/bin/db2fm -U -u -i $DB2USER -m
$DB2ROOT/das/lib/libdb2dasgcf.so.1 >/dev/null 2>&1"
RETVAL=$?
if [ $RETVAL -eq 0 ]
then
echo "DB2FM - OK"
echo "... DB2 started success!"
touch /var/lock/subsys/db2
else
echo "DB2FM - ERROR!"
echo "... DB2 not started!"
exit 1
fi
echo
}

stop() {
echo "Shutting down DB2..."
su $DB2USER -c "$DB2HOME/db2profile && $DB2HOME/bin/db2 FORCE APPLICATION
ALL >/dev/null 2>&1"
RETVAL=$?
if [ $RETVAL -eq 0 ]
then
echo "DB2 force application - OK"
else
echo "DB2 force application - ERROR"
echo "... DB2 not started!"
exit 1
fi
sleep 10
su $DB2USER -c "$DB2HOME/adm/db2stop >/dev/null 2>&1"
RETVAL=$?
if [ $RETVAL -eq 0 ]
then
echo "DB2 - OK"
else
echo "DB2 - ERROR"
echo "... DB2 not started!"
exit 1
fi
su $DB2USER -c "$DB2HOME/bin/db2fm -d -i $DB2USER -m
$DB2ROOT/das/lib/libdb2dasgcf.so.1 >/dev/null 2>&1"
RETVAL=$?
if [ $RETVAL -eq 0 ]
then
echo "DB2FM - OK"
echo "... DB2 stopped success!"
rm -f /var/lock/subsys/db2
else
echo "DB2FM - ERROR!"
echo "... DB2 not stopped!"
exit 1
fi
echo
}

restart() {
stop
echo "... Waiting ..."
echo ""
sleep 5
start
}

case "$1" in
start)
start
;;
stop)
stop
;;
restart)
restart
;;
*)

echo "Usage: DB2 {start|stop|restart}"
exit 1
;;
esac
exit $?

```

## make the init script executable and update rc
```
chmod 755 /etc/init.d/db2
update-rc.d db2 defaults
```

## some additional commands
```
#  list active databases
/opt/ibm/db2/V11.1/instance/db2ilist

# will list all the databases under the instance
/opt/ibm/db2/V11.1/bin/db2 list database directory

# is db2 running?
ps -eaf|grep -i db2sysc


/opt/ibm/db2/V11.1/bin/db2 get dbm cfg show detail
SQL1427N  An instance attachment does not exist
```

## create our database

### IBM DB2 needs 768 MB memory in order to create our database successfully

```
/opt/ibm/db2/V11.1/bin/db2sampl
GET DATABASE MANAGER CONFIGURATION
update dbm cfg using INSTANCE_MEMORY automatic immediate

connect to sample
list active databases
list tables
```

### create the databse
- db2phpsite is no valid database name!

#### create the user

```
useradd  -g db2iadm1 -m -d /home/db2phpsite --password db2phpsite db2phpsite
```

#### create the databse

- use the interpreter

```
rlwrap db2
```

- and create the databse

```
CREATE DB phpsite using codeset UTF-8 territory de PAGESIZE 32768
connect to phpsite
CREATE BUFFERPOOL phpsite_BP IMMEDIATE SIZE 250 PAGESIZE 32K
CREATE USER TEMPORARY TABLESPACE LARGE_USERTEMP PAGESIZE 32k MANAGED BY AUTOMATIC STORAGE EXTENTSIZE 16 PREFETCHSIZE 16 BUFFERPOOL phpsite_BP
GRANT DBADM, CREATETAB, BINDADD, CONNECT, CREATE_NOT_FENCED, IMPLICIT_SCHEMA, LOAD ON DATABASE TO USER db2phpsite
CONNECT TO phpsite USER db2phpsite USING db2phpsite
```

## some settings good to know:
```
export IBM_DB_HOME=/opt/ibm/db2/V11.1
export PATH=$PATH:$IBM_DB_HOME/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$IBM_DB_HOME/lib64
alias db2="rlwrap db2"
```