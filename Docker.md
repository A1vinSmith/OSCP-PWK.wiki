```
exec -i -u root

sudo /snap/bin/docker exec -i -u root e6ff5b1cbc85

### Find container ID
ps aux | grep containerd-shim
ps aux | grep -E "docker|container"
```