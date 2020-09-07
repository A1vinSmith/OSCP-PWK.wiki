# Cheat Sheet
https://s3-us-west-2.amazonaws.com/stationx-public-download/nmap_cheet_sheet_0.6.pdf


## Fast scan
`nmap -p- -v --min-parallelism 100 <machine IP>`


## Full scan
### Do a port scan first
`nmap -T4 -p- <target IP>`
### Then check the specific port
`nmap -A -p <open ports> <IP>`
