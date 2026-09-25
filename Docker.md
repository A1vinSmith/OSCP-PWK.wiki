```
exec -i -u root

sudo /snap/bin/docker exec -i -u root e6ff5b1cbc85

### Find container ID
ps aux | grep containerd-shim
ps aux | grep -E "docker|container"
```

Escape by using CAP
 
* https://hacktricks.wiki/en/linux-hardening/interesting-files-permissions/linux-capabilities.html
* https://blog.1nf1n1ty.team/hacktricks/linux-hardening/privilege-escalation/docker-security/docker-breakout-privilege-escalation#mounting-disk-poc1
* https://securelayer7.net/learn/containers/what-is-a-privileged-container

### Not docker,
But HTB data Grafana - https://hackviser.com/tactics/pentesting/services/grafana#ssrf-via-datasources