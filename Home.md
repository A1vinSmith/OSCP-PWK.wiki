### Welcome to the OSCP-PWK wiki

* https://oscp.infosecsanyam.in/
* https://oscpnotes.infosecsanyam.in/My_OSCP_Preparation_Notes.html
* https://backdoorshell.gitbooks.io/oscp-useful-links/content/

### ReverseShell, Alternative to swissPayload everything
* https://highon.coffee/blog/reverse-shell-cheat-sheet/
* https://www.revshells.com/

### HTB writeups
https://0xdf.gitlab.io/

### THM writeups
https://shishirsubedi.com.np/categories/#thm

### Holy war on Fuzzing tools
* feroxbuster can do wildcard auto-filtering.
* gobuster only returns on 200,204,301,302,307,403 by default.

###### update at Aug 2022.
* feroxbuster for content or direcory finding https://epi052.github.io/feroxbuster-docs/docs/examples/core-features/
* ffuf for vhost or subdoamin looking, or general fuzzing
* gobuster for verbose fuzz bad requests or bad response
e.g
```bash
gobuster fuzz -u http://ip:portFUZZ -w /usr/swagger.txt -t 50 -v > go2.txt
cat go2.txt | grep --invert-match "Lenght=XX"
```

##### update at Jan 2023.
* fuff stay for vhost or subdoamin
* wfuzz do the general fuzzing

More on that: https://github.com/A1vinSmith/OSCP-PWK/wiki/Web-Enumeration

### Holy war on Scanning tools
* Nmap not suitable for the full scan especially for CTF, HTB or THM. Run others to find opening ports first
* Rustscan is fast but sometimes missing ports. https://github.com/RustScan/RustScan/issues/494
* Use masscan as a backup runner.
i.e.
```bash
masscan -p1-65535,U:1-65535 $IP --rate=2000 -e tun0
```

### Tools
* HackTools https://addons.mozilla.org/en-US/firefox/addon/hacktools/
* Foxyproxy https://addons.mozilla.org/en-US/firefox/addon/foxyproxy-standard/

### Report
* https://github.com/noraj/OSCP-Exam-Report-Template-Markdown
* https://github.com/pwndoc/pwndoc
* https://github.com/GhostManager/Ghostwriter