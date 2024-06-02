### `Docker Compose`
```yaml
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
*`REQUIRED`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-aclg/general)