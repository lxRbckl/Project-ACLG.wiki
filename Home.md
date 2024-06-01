### `Docker Compose`
```yaml
version: '3.8'

services:
  aclg:
    image: lxrbckl/project-aclg:latest
    environment:
      - port=
    ports:
      - "<hostPort>:<containerPort>"

```
*`REQUIRED`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-aclg/general)