podman exec rhel-10-3-instance-01 which bash


If you see something like this, then that means that bash is installed
```
/usr/bin/bash
```

podman exec -it rhel-10-3-instance-01 bash


Your prompt will look like this:
```
[root@e6d5534314b2 /]# 
```

To confirm that you are using the corect OS
```
cat /etc/os-release
```

Press `exit` to exit the terminal
