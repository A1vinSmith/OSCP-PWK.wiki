### Magic Zero
`/data/0`

### Curl
```
-X, --request <command> Specify request command to use
-i, --include           Include protocol response headers in the output

curl -i url -X OPTIONS
```

### Apache Tomcat
`manager`, `host-manager`, `ROOT` or `examples` as first entry

Then try recursive-depth fuzz for something like `status`, `jmxproxy`

##### Path Traversal
https://www.acunetix.com/vulnerabilities/web/tomcat-path-traversal-via-reverse-proxy-mapping/

https://book.hacktricks.xyz/pentesting/pentesting-web/tomcat#double-url-encode

##### AJP
https://github.com/hypn0s/AJPy

##### RCE
```
http://Apache.Tomcat/manager/jmxproxy/..;/html
https://Apache.Tomcat/manager/status/..;/html
```
```
POST /manager/status/..;/html/upload...
POST /manager/jmxproxy/..;/html/upload...
```
https://book.hacktricks.xyz/pentesting/pentesting-web/tomcat#rce
