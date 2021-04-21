* ```smbclient //10.10.210.209/milesdyson -U=milesdyson%')s{A&2Z=F^n_E.B`'```

* ```smbget -R smb://10.10.210.209/milesdyson/notes/important.txt -U=milesdyson%')s{A&2Z=F^n_E.B`' ```

### Get Sharenames
```smbclient -L 10.10.1.X -U=svc-admin%'password'```
### Connect to a share
```smbclient \\\\10.10.1.228\\Sharename -U=svc-admin%'pw'```

### Brute force via CrackmapexecPermalink
`crackmapexec smb target -u user/file -p rockyou.txt`

https://github.com/byt3bl33d3r/CrackMapExec/wiki/Using-Credentials,-NULL-Sessions,-PtH-Attacks

### Alternative
https://github.com/CiscoCXSecurity/enum4linux
