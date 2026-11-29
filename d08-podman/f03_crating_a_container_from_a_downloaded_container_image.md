
```bash
podman run \
  --detach \
  --publish 8080:80 \
  --name nginx-container-01 \
  docker.io/library/nginx:latest 
```

You'll get an ID number after creating the container:

820f841c959aef96447a79396806bdcf29a99f067e497b6d191ae1e4e0ec4620

You don't need to save this, you can just use the name you specified after
the `--name` flag

Run `podman ps` (only running container)

podman ps -a (all running containers)

To stop the container:
```
podman stop nginx-container-01
```

To start
```
podman start nginx-container-01
```

Only the names:
```
podman ps -a --format "{{.Names}}"
```

Names and status:
```
podman ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

Go to this link:
```
http//localhost:8080
```

______________

```bash
podman run \
  --detach \
  --publish 8080:80 \
  --name rhel-10-3-instance-01 \
  docker.io/redhat/ubi10:10.3 \
  sleep infinity
```

remove a container

```bash
podman rm rhel-10-3-instance-01
```
