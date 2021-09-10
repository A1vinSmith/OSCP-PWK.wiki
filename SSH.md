### Bypass strict
`ssh mindy@10.10.10.51 -t bash`

### SCP
```
scp LinEnum.sh user@$ip:/tmp
scp file.txt remote_username@10.10.0.2:/remote/directory
```

### Config
`ls -lh /etc/ssh/sshd_config`

### DenyUsers
Try `su denyUser` instead

### Step back to ssl interactive from shell
`~C`

### Chisel and upx
https://www.youtube.com/watch?v=Yp4oxoQIBAM&t=1469s
```
git clone git@github.com:jpillora/chisel.git
go build -ldflags="-s -w"
upx brute chisel
du -hs chisel # See the size
```