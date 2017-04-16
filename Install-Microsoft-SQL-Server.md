
## Install Windows Server (GUI not needed)

[[Install Windows Server]]

## get the MS SQL Server 2014 CD from the Microsoft website
## get the Microsoft® ODBC driver for SQL Server® from the Microsoft website
## get the Microsoft® Command Line Utilities for SQL Server® from the Microsoft website

- I used an USB Stick with the necessary files and this manual, which I converted with unix2dos and opened with notepad, in order to paste the commands via Ctl-V into the command line

## enable older dot net
- we need dot net 3.5
- use for the following command the windows server cdrom
dism /online /enable-feature /FeatureName:NetFX3 /all /Source:D:\sources\sxs /LimitAccess

## create some users
```
net user sqldba sql@2017 /ADD
net user SQL_SVC sqlsvc@2017 /ADD
net user AGT_SVC agtsvc@2017 /ADD

net localgroup "Administratoren" "sqldba" /add
```

## insert the MS SQL Server CDROM and install the MS SQL server
```
D:

setup.exe /Q /ACTION=Install /IAcceptSqlServerLicenseTerms /FEATURES=SQL
  /INSTANCENAME=MSSQLINST
  /SQLSYSADMINACCOUNTS=sqldba
  /SQLSVCACCOUNT=SQL_SVC /SQLSVCPASSWORD=sqlsvc@2017
  /AGTSVCACCOUNT=AGT_SVC /AGTSVCPASSWORD=agtsvc@2017  
```

## install the ODBC driver
```
msi msodbcsql.msi
```
## install Microsoft® Command Line Utilities 13.1 for SQL Server®
```
C:
msi MsSqlCmdLnUtils.msi
```

## get the ip address of the machine

```
ipconfig /all
```

## only windows authentification (1) is allowed -> change to mixed authentication (2)

- regedit aufrufen
- set the following key to 2
```
Computer\HKEY_LOCAL_MACHINE\Software\Microsoft\Microsoft SQL Server\MSSQL12.MSSQL\MSSQLSERVER\LoginMode
```
## restart SQL Server
```
net stop "SQL SERVER (MSSQLINST)"
net start "SQL SERVER (MSSQLINST)"
```

- now you can login with SQL authentication, too (needed for Administrator etc)

## enable tcp/ip and named pipes

- enable remote connections

### create a temporary directory
```
c:
mkdir \tmp
cd c:\tmp
```

## install sql powershell in PowerShell
```
ImportModule "sqlps"
```

### create file 'enable-network.psl' with the following content:

```
$smo = 'Microsoft.SqlServer.Management.Smo.'
$wmi = new-object ($smo + 'Wmi.ManagedComputer').

# List the object properties, including the instance names.
$Wmi

# Enable the TCP protocol on the default instance.
$uri = "ManagedComputer[@Name='MSSQLSERVER']/ ServerInstance[@Name='MSSQLINST']/ServerProtocol[@Name='Tcp']"
$Tcp = $wmi.GetSmoObject($uri)
$Tcp.IsEnabled = $true
$Tcp.Alter()
$Tcp

# Enable the named pipes protocol for the default instance.
$uri = "ManagedComputer[@Name='MSSQLSERVER']/ ServerInstance[@Name='MSSQLINST']/ServerProtocol[@Name='Np']"
$Np = $wmi.GetSmoObject($uri)
$Np.IsEnabled = $true
$Np.Alter()
$Np

```

### use the SQL Server Power Shell to execute 'enable.psl'


```
sqlps -noprofile -nologo -file enable.psl
```

- use regedit
- unset tcpdynamicports
- set tcpport to the desired port (1433)
```
Computer\HKEY_LOCAL_MACHINE\Software\Microsoft\Microsoft SQL Server\MSSQL12.MSSQL\MSSQLSERVER\SuperSocketNetLib\Tcp\IPAll
```


## restart SQL Server
```
net stop "SQL SERVER (MSSQLINST)"
net start "SQL SERVER (MSSQLINST)"
```


### check the connections
```
netstat -ano |find /i "1433"
```

### if there are problems:

- Make sure SQL Server Service is running
- If a named instance, make sure SQL Server browser service is running
- Make sure SQL Server is configured to allow remote connections
- Examine the SQL Server error log for messages confirming that SQL is listening on the expected network interfaces and ports
- Test server connectivity with PING from the client machine
- Test port connectivity using TELNET or PowerShell to the server and port (from step 4) from the client machine.  For example

```
    telnet <server-name> 1433
    PowerShell: 1433 | % { echo ((new-object Net.Sockets.TcpClient).Connect("YourServerName",$_)) "server listening on TCP port $_" }
```

- Check firewall settings if step 5 or 6 connectivity test fails


## deactivate the firewall in the Power Shell
```
Set-NetFirewallProfile * -Enabled False
```

## change password if it was misspelled
```
net user sqldba sql@2017
```

## check the connection as sqldba
```
runas /profile /user:sqldba "sqlcmd -S 192.168.1.83\MSSQLINST"
runas /noprofile /user:sqldba "sqlcmd -S 192.168.1.83\MSSQLINST"
```

- login as sqldba
```
sqlcmd -S 192.168.1.83\MSSQLINST
```

##  create database and users

### do NOT create system use db2phpsites

```
net user db2phpsite sql@2017 /ADD
net user db2phpsite /del
```

### configure and create database using sqlcmd

```
ALTER LOGIN sa ENABLE
GO
ALTER LOGIN sa WITH PASSWORD = 'win@2017'
GO

CREATE LOGIN Administrator WITH PASSWORD = 'win@2017'
GO
CREATE USER Administrator FOR LOGIN Administrator
GO
GRANT ALL TO Administrator WITH GRANT OPTION
GRANT CREATE DATABASE TO Administrator
```

```
Use master
GO
/* 0 = Allow Local Connection, 1 = Allow Remote Connections*/
sp_configure 'remote admin connections', 1
GO
RECONFIGURE
GO
CREATE DATABASE db2phpsite
GO

USE db2phpsite
GO

/* MSS SQL server supports 16 different user types
# "sql users with password" can only connect to a special databse
# -> Anmeldung mit SQL Server ( Nicht Windows) Authentifizierung
*/

/* create new LOGIN */
CREATE LOGIN db2phpsite WITH PASSWORD = 'sql@2017';
GO

USE db2phpsite
GO


/* Autorisierung eines Anmeldenamens für die Verwendung einer Datenbank
  DROP DATABASE will drop the associated users, too
 Creates a database user for the login created above. */

CREATE USER db2phpsite FOR LOGIN db2phpsite with default_schema=db2phpsite;
GO

GRANT ALL TO db2phpsite
GO

CREATE SCHEMA db2phpsite AUTHORIZATION db2phpsite
go

```

## check the connection


- examples

```
nmblookup -A 192.168.1.83
telnet 192.168.1.83 1433
nmap -sV -p 1433  192.168.1.83

sqlcmd -S .\MSSQLINST
sqlcmd -S localhost\MSSQLINST -U db2phpsite -P sql@2017
sqlcmd -S 192.168.1.83\MSSQLINST -U sqldba -P sql@2017

sqlcmd -U sqldba -P dba@2017 -S 192.168.1.83\MSSQLINST
sqlcmd -U sqldba -P dba@2017 -S 192.168.1.83\MSSQLINST -i <SQL-filename>
```

