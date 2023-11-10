https://book.hacktricks.xyz/pentesting/pentesting-ldap#hacktricks-automatic-commands

# ldapsearch
### Get Users
* https://github.com/A1vinSmith/OSCP-PWK/tree/master/HackTheBox/Windows/Active%20Directory/Cascade

```bash
ldapsearch -H ldap://hope.windcorp.htb -b "DC=WINDCORP,DC=HTB" sAMAccountName "CN=Users,DC=windcorp,DC=HTB" | grep sAMAccountName | awk '{print $2}' > domainusers
```

# windapsearch
### Get Users
```bash
proxychains /home/alvin/Tools/windapsearch/windapsearch.py -d hope.windcorp.htb --dc-ip 192.168.0.2 -m users --full -u scriptrunner -p '!@p%i&J#iNNo1T2'
```