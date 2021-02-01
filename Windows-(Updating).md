### Linux equivalents
https://www.lemoda.net/windows/windows2unix/windows2unix.html

### Check for system version
`systeminfo` which coincidently with Metasploit `sysinfo`

### RDP
##### xfreerdp
```
xfreerdp /dynamic-resolution +clipboard /cert:ignore /v:IP /u:USER /p:'Password'
```

### Using kerbrute userenum to enumerate valid domain usernames via Kerberos
`kerbrute userenum -d spookysec.local --dc spookysec.local userlist.txt -t 100`