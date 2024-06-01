### `Docker Compose`
```yaml
version: '3.8'

services:
  pascam:
    image: lxrbckl/project-pascam:latest
    environment:
      - discordToken=

      - guildId=
      - channelId=
      - applicationId=

      - maxMembers=15
      - dataFilePath=/data/

    volumes:
      - /path/on/host:/app/data
```
*`REQUIRED`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-pascam/general)