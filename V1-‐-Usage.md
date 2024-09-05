## Docker Compose

*`docker-compose.yml`*

> `variable` **`required?`** `variable purpose`
```yml
version: '3.8'

services:
  aclg:
    image: lxrbckl/project-aclg:latest
    environment:
      - port=
      - host=
    ports:
      - "8060:8060"
```
`note: change *ports* to value set in environmental variable.`

---

## Docker Swarm

*`init-aclg.sh`*
```sh

sudo docker stack deploy -c init-aclg.sh aclg

```

---

## Resources
[`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-aclg/general)

---