## Docker Compose

*`docker-compose.yml`*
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

x-global:
  pull: always
```

---

## Docker Swarm

*`swarm-init.sh`*
```bash

sudo docker stack deploy -c swarm-init.sh aclg

```

---

## Resources
[`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-aclg/general)

---