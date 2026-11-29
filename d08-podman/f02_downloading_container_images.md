The syntax is:

podman pull registry/namespace/image:tag

```
podman pull docker.io/library/nginx:latest
```

Run this command:
```
podman images
```

You should get this back:
```
REPOSITORY               TAG         IMAGE ID      CREATED     SIZE
docker.io/library/nginx  latest      f603a61590af  5 days ago  167 
```

Another example:

podman pull docker.io/redhat/ubi10:10.3
