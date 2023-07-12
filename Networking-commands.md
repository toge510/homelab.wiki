### `ss`

: Utility to investigate sockets. Similar to `netstat`.

ex) `sudo ss -ltunp`: Inspect what programs are currently running and waiting for incoming network connections

```
$ sudo ss -ltunp
Netid State  Recv-Q Send-Q                     Local Address:Port  Peer Address:PortProcess   
.                                                                                                                 
tcp   LISTEN 0      128                              0.0.0.0:22         0.0.0.0:*    users:(("sshd",pid=1343,fd=3))   
.
.                                                  
```

* `-l`: listening
* `-t`: TCP connections
* `-u`: UDP connections
* `-n`: numeric values
* `-p`: processes
*0.0.0.0 means that this will accept connections from any external IP address

### `lsof`

: Lists open files and the corresponding processes.

ex) `lsof -i :port`: Find the process that opened a local internet port

```
goto@homelab:~$ sudo lsof -i :22
COMMAND    PID USER   FD   TYPE  DEVICE SIZE/OFF NODE NAME
.
sshd      1343 root    3u  IPv4   26246      0t0  TCP *:ssh (LISTEN)
.
.
```
